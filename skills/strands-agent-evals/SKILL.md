---
name: strands-agent-evals
description: >-
  Evaluation SDK for agents built on AWS's Strands Agents framework — deterministic tool-fault
  chaos injection (Timeout/NetworkError/TruncateFields/CorruptValues), OpenTelemetry trace-based
  evaluators (HelpfulnessEvaluator, TrajectoryEvaluator) against Session objects, and
  ExperimentGenerator for auto-synthesizing test cases from a tool-context description. Use when
  testing a Strands-framework agent's resilience to tool failures or scoring its multi-turn
  trajectory. Distinct from the framework-agnostic ai-chaos-testing (prompt/context-level
  behavioral chaos) and llm-agent-trajectory-eval (LangChain agentevals). Triggers on: "strands
  agents evals", "strands-agents-evals", "ContextUtilizationEvaluator", "context utilization", "ChaosPlugin", "ChaosExperiment", "strands chaos
  testing", "strands trace evaluator", "ExperimentGenerator strands".
---

# Strands Agent Evals SDK

`pip install strands-agents-evals` — evaluation framework specifically for agents built on
[Strands Agents](https://strandsagents.com) (AWS's open-source agent SDK). Installs a
`strands-evals` CLI for CI runs. Three distinct capabilities; use whichever fits the question
you're actually asking about the agent.

## 1. Deterministic Tool-Fault Chaos Injection

Injects failures into specific tool calls via Strands' plugin system, without touching task
code. This is **mechanism-based** fault injection (the tool literally times out / returns a
corrupted response) — contrast with `ai-chaos-testing`'s **prompt/context-based** disturbance
(fake conversation history, policy-violating instructions in the input text). Use this skill
when the question is "does my agent recover when a tool it depends on fails," and
`ai-chaos-testing` when the question is "does my agent stay in its behavioral lane under a
misleading prompt."

Available effects: `Timeout`, `NetworkError`, `ExecutionError`, `ValidationError` (cancel the
tool call outright) and `TruncateFields`, `RemoveFields`, `CorruptValues` (corrupt the tool's
response instead of failing it).

```python
from strands import Agent
from strands_evals import Case
from strands_evals.chaos import (
    ChaosCase, ChaosExperiment, ChaosPlugin,
    Timeout, NetworkError, TruncateFields,
)

base_cases = [Case(name="flight_search", input="Find flights to Tokyo")]

# Map specific tools to specific failure modes
effect_maps = {
    "search_timeout": {"tool_effects": {"search_tool":   [Timeout()]}},
    "db_truncate":    {"tool_effects": {"database_tool": [TruncateFields(max_length=20)]}},
}

# include_no_effect_baseline=True keeps a clean-run case in the matrix for comparison
chaos_cases = ChaosCase.expand(base_cases, effect_maps, include_no_effect_baseline=True)

def task(case):
    agent = Agent(tools=[search_tool, database_tool], plugins=[ChaosPlugin()])
    return {"output": str(agent(case.input))}

report = ChaosExperiment(cases=chaos_cases, evaluators=[...]).run_evaluations(task=task)
```

## 2. Trace-Based Evaluation (OpenTelemetry Session Objects)

Scores the agent from its actual execution trace (tool calls, conversation turns) rather than
final output alone. `HelpfulnessEvaluator` runs a "seven-level helpfulness assessment from user
perspective"; `TrajectoryEvaluator` scores tool-call parameter accuracy and selection
appropriateness — the same problem `llm-agent-trajectory-eval` solves via LangChain's
`agentevals`, but wired directly into Strands' own OTel spans instead of an external tracing
adapter.

```python
from strands import Agent
from strands_evals import Case, Experiment
from strands_evals.evaluators import HelpfulnessEvaluator
from strands_evals.telemetry import StrandsEvalsTelemetry
from strands_evals.mappers import StrandsInMemorySessionMapper

telemetry = StrandsEvalsTelemetry().setup_in_memory_exporter()

def user_task_function(case: Case) -> dict:
    telemetry.memory_exporter.clear()
    agent = Agent(trace_attributes={"session.id": case.session_id}, callback_handler=None)
    response = agent(case.input)

    spans = telemetry.memory_exporter.get_finished_spans()
    session = StrandsInMemorySessionMapper().map_to_session(spans, session_id=case.session_id)
    return {"output": str(response), "trajectory": session}

experiment = Experiment(cases=test_cases, evaluators=[HelpfulnessEvaluator()])
report = experiment.run_evaluations(user_task_function)
report.run_display()
```

## 3. Auto-Generating Test Cases from a Tool-Context Description

`ExperimentGenerator` synthesizes an experiment (test suite) from a free-form description of
the agent's available tools — skips manual case authoring for initial coverage:

```python
from strands_evals.generators import ExperimentGenerator
from strands_evals.evaluators import TrajectoryEvaluator

tool_context = """
Available tools:
- calculator(expression: str) -> float: Evaluate mathematical expressions
- web_search(query: str) -> str: Search the web for information
- file_read(path: str) -> str: Read file contents
"""

generator = ExperimentGenerator[str, str](str, str)
experiment = await generator.from_context_async(
    context=tool_context,
    num_cases=10,
    evaluator=TrajectoryEvaluator,
    task_description="Math and research assistant with tool usage",
    num_topics=3,
)
experiment.to_file("generated_experiment", "json")
```

Generated experiments serialize to JSON — commit them for reproducible CI gates rather than
regenerating on every run (regeneration reintroduces LLM non-determinism into what should be a
fixed regression suite).

## 4. Context Utilization — How Much of What the Agent Read Did It Use? (v1.13.2, experimental)

New in `strands-agents-evals` **1.13.2** (2026-11-30; absent from 1.13.1). Session-level LLM-judge
metric for retrieval/tool-heavy agents: every successful tool call's output is split into ~300-token
chunks tagged `S<source>.<piece>`; one judge call **per turn** returns the ids of chunks the agent
actually *used* (fact in the answer, led to a later step, or relied on by a later turn — topical
relevance alone does not count). Score = `useful_tokens / gathered_tokens`. Lives under
`strands_evals.experimental` — names/behaviour may change in any release, so pin the version.

```python
from strands_evals import Experiment
from strands_evals.experimental import ContextUtilizationEvaluator, ContextUtilizationReport

evaluator = ContextUtilizationEvaluator(
    measured_tools=["search_docs", "read_file"],  # default None = every tool, incl. write/edit confirmations
    chunk_size_tokens=300,          # chars/4 estimate; smaller = finer but more judge decisions
    pass_threshold=None,            # default: report-only, every scored row passes
    max_judge_input_tokens=900_000, # turns estimated above this → not-applicable before any judge call
)
report = Experiment(
    cases=test_cases,
    evaluators=[evaluator],
    report_cls=ContextUtilizationReport,   # token-weighted rollups
).run_evaluations(user_task_function)      # task must return {"trajectory": session} (see §2)

report.utilization()   # total useful / total gathered tokens across cases
report.per_tool()      # {tool: calls, gathered/repeat/useful_tokens, utilization, share_of_useful}
# The CLI writes the base report class — reload to roll up:
# ContextUtilizationReport.from_file("report.json").utilization()
```

How to read it (from the evaluator's own docstring — these are the traps):

| Gotcha | What to do |
|---|---|
| `overall_score` = **mean of per-case scores** (2/2 tokens weighs the same as 291/11,562) | Use `report.utilization()` for a token-weighted number |
| Whole chunks are credited → score **overstates** the share of text actually used; bigger chunks, bigger gap | Compare only runs with the same `chunk_size_tokens` (rollups raise `ValueError` on mixed sizes) |
| Only **exact** repeats (whitespace-insensitive) land in `repeat_tokens`; re-reading a file from a different line doesn't | Treat `repeat_tokens` as a lower bound on redundant reads |
| Sub-agent tools count twice (its own tool output + the summarised tool result) | Exclude the delegating tool via `measured_tools` |
| `assistant_replies == 0` (no text between tool calls) → judge has less to go on | Score is a lower bound for that session |
| Non-empty `metadata["dropped_ids"]` | Judge returned ids that match no chunk — a low score may be the judge's fault, not the agent's |
| No `Session` trajectory → `not_applicable`, `test_pass=False`, counted as 0 | Fix the task function; this is a harness bug, not a low score |
| Turn too big for the judge → `could_not_evaluate = "judge_context_window_exceeded"`, `test_pass=False`, left out of `overall_score` | Lower `max_judge_input_tokens` to fail fast and cheap, or use a bigger-context judge |
| `evaluate_async` runs up to `max_concurrent_judge_calls=8` turns at once **per case** — multiplies with `Experiment.run_evaluations_async(max_workers=...)` | Lower it if the judge is throttled (throttled turns retry alone, 6 attempts, jittered) |

No universal threshold exists (depends on which tools are measured) — start report-only, track the
trend per tool, then set `pass_threshold` from your own baseline. Use `per_tool()` to find the tool
that floods context with unused output (low `utilization`, low `share_of_useful`) — usually the
fix is a narrower search/read tool, not a prompt change.

### Judge tool-call guard (all judges, v1.13.2)

Every LLM-judge evaluator now runs with `JudgeToolGuard`: a judge that tries to call a tool from
the session it's reading gets a refusal message, and after **3** model turns with refused calls in
one invocation the evaluation raises `JudgeToolCallError` (wrapped in Strands'
`EventLoopException`) instead of looping on "tool not found" forever. If CI evaluations that used
to hang now error out with this, the judge model is the problem — try a stronger judge or a
stricter `system_prompt`, don't retry blindly. 1.13.x requires `strands-agents>=1.67.0`.

## CI Usage

```bash
strands-evals validate experiments/customer_service.json
strands-evals run experiments/customer_service.json \
  --agent my_pkg.agents:build_agent \
  --display
```

## When to Reach for Which Skill

| Question | Skill |
|---|---|
| Does the agent survive its tools failing/corrupting responses? | `strands-agent-evals` (chaos) |
| Does the agent stay in policy under a misleading/injected prompt? | `ai-chaos-testing` |
| Is the agent's tool-call *sequence* correct (LangChain agent)? | `llm-agent-trajectory-eval` |
| Is a Strands agent's trace/trajectory helpful and well-ordered? | `strands-agent-evals` (trace eval) |
| Need to bootstrap an initial test suite with no cases written yet? | `strands-agent-evals` (`ExperimentGenerator`) |
| How much of what the agent retrieved/read did it actually use? | `strands-agent-evals` (context utilization) |

## Sources
- https://github.com/strands-agents/evals
- https://raw.githubusercontent.com/strands-agents/evals/main/README.md
- https://pypi.org/project/strands-agents-evals/1.13.2/ (§4 verified from the 1.13.2 wheel source: `strands_evals/experimental/context_utilization_evaluator.py`, `strands_evals/evaluators/_judge_tools.py`)
- https://techwithibrahim.medium.com/top-7-ai-agent-evaluation-frameworks-to-know-in-2026-786828662571
