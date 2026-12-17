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
  agents evals", "strands-agents-evals", "ContextUtilizationEvaluator", "strands evals disclosure", "judge context overflow", "TraceOverview", "case_summaries", "context utilization", "SkillSelectionAccuracyEvaluator", "SkillInstructionFollowingEvaluator", "SkillInvoked", "evaluate agent skill", "skill routing eval", "ChaosPlugin", "ChaosExperiment", "strands chaos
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

### Long trajectories: `disclosure=` on every LLM judge (v1.14.0, 2026-12-16)

Before 1.14.0 every judge **inlined the whole Session** into its prompt, so a long agent run
overflowed the judge's window and surfaced as a context-length error. 1.14.0 adds a
`disclosure` kwarg to all trajectory-reading judges (Helpfulness, Trajectory, GoalSuccessRate,
Faithfulness, Correctness, Coherence, Conciseness, InstructionFollowing, ResponseRelevance,
Harmfulness, Refusal, Stereotyping, ToolSelection/ToolParameterAccuracy, the three chaos
evaluators, and both §5 skill evaluators):

| Mode | Behavior |
|---|---|
| `"never"` (**default**) | Inline as before — upgrading changes nothing unless you opt in |
| `"auto"` | Pre-flight token estimate vs `0.65 ×` the judge model's `context_window_limit` (fallback 200k); only on overflow, replace the trajectory with a paged `<TraceOverview>` (one line per span) and give the judge `list_spans` / `get_span` / `search_spans` tools to read spans on demand. Fitting cases get a byte-identical prompt |
| `"always"` | Always use overview + tools when `actual_trajectory` is a `Session` (logs a warning and inlines for a raw message list) |

```python
from strands_evals.evaluators import HelpfulnessEvaluator, TrajectoryEvaluator

evaluators = [
    HelpfulnessEvaluator(disclosure="auto"),   # recommended for long multi-tool sessions
    TrajectoryEvaluator(disclosure="auto"),
]
```

QA guidance:
- Use `"auto"` as the CI default for agents with long traces; keep `"never"` where you need scores
  comparable to a pre-1.14 baseline. Don't mix modes inside one A/B comparison — a judge reading
  spans selectively can score differently from one reading the full dump.
- Only `actual_trajectory` is disclosed. An oversized `expected_trajectory` or other inline section
  still overflows.
- On the disclosure path the judge makes tool calls, so expect more judge turns and higher cost.
  A judge that keeps calling tools that don't exist still hits the `JudgeToolGuard` 3-turn limit.
- Larger judge window → discloses less often (window read from the model config, cached per evaluator).

**Also in 1.14.0:** `EvaluationReport.case_summaries` — one record per case from the evaluator's
`case_summary()` hook (`None` for most evaluators). `Cascade` stores its routing there
(`path`, `band`, `p_gate`, `escalation_reason`), so a saved report shows which path resolved each
case without walking row metadata. Still requires `strands-agents>=1.67.0`.

## 5. Evaluating Agent Skills (SKILL.md) — Did It Load the Right Skill, and Follow It?

Three evaluators (in `strands_evals.evaluators`, verified in 1.13.2) score *skill-equipped* agents —
including agents that load `SKILL.md` files like this repo's. They split the question in two:
**selection** (was loading that skill the right call?) and **adherence** (did the agent then do
what the skill prescribes?). Keep them separate — a low end-to-end score with a skill attached
usually means the skill never loaded, not that its body is bad.

| Evaluator | Kind | Rows | Pass rule |
|---|---|---|---|
| `SkillInvoked("name")` | deterministic | 1 per case | skill loaded successfully at least once |
| `SkillSelectionAccuracyEvaluator()` | LLM judge, binary Yes/No | 1 per invoked skill | Yes |
| `SkillInstructionFollowingEvaluator()` | LLM judge, 5-point | 1 per invoked skill | ≥ "Mostly Followed" (0.75) — stricter than the 0.5 bar of open-ended judges |

```python
from strands_evals import Case, Experiment
from strands_evals.evaluators import (
    SkillInvoked, SkillSelectionAccuracyEvaluator, SkillInstructionFollowingEvaluator,
)

cases = [
    # positive: must route to the skill
    Case(name="pdf-extract", input="Pull the tables out of invoice.pdf"),
    # negative: a skill is on offer but none should load (see gotcha 2)
    Case(name="smalltalk", input="What's the capital of France?"),
]
experiment = Experiment(cases=cases, evaluators=[
    SkillInvoked("pdf-processing"),            # cheap routing gate for positive cases
    SkillSelectionAccuracyEvaluator(),          # judge: was each load appropriate?
    SkillInstructionFollowingEvaluator(),       # judge: per-step covered/partial/skipped
])
report = experiment.run_evaluations(user_task_function)  # task returns {"output", "trajectory": Session}
```

**How loads are detected** (trajectory must be a `Session`, see §2): a call to the harness's
reserved skill tool — `skills` (Strands AgentSkills plugin), `Skill` (Claude Code / Claude Agent
SDK), `load_skill` (OpenAI Agents SDK, Google ADK), `activate_skill` (Gemini CLI), `invoke_skill`
(OpenHands) — **or** a file-read / shell read (`cat`, `sed`, `head`, …) of a `*SKILL.md` path
(Codex style). Writes and in-place edits of a `SKILL.md` (`> SKILL.md`, `sed -i`) are deliberately
*not* counted as loads. For Claude Code the body is recovered from the injected
"Base directory for this skill:" user message, not the tool result.

### Gotchas

1. **Refused loads.** `SkillInvoked` counts only *successful* loads — a misspelled name or an
   unmounted skill fails it, and the `reason` quotes the harness error so you can tell which. The
   selection judge still grades a refused load on the *choice*; the adherence judge marks it
   not-applicable ("no instructions were received").
2. **"Correctly declined" is NOT scored.** A run that loads nothing gets a single not-applicable
   row (dropped from the mean, `test_pass=True`) from both judges. For negative cases, assert
   absence yourself — e.g. invert `SkillInvoked` in your own check — otherwise false-trigger-free
   behaviour is invisible in the report.
3. **Catalog often missing.** The selection judge reads the offered skills from an
   `<available_skills>` block or an `### Available skills` markdown list in the system prompt.
   Claude Code and the Claude Agent SDK never emit one, so the judge sees
   "(not recorded by this harness)" and judges the pick with less context — expect noisier
   verdicts there; include the alternatives in the case `input`/metadata if selection between
   near-duplicate skills matters.
4. **Reference-only skills.** If the judge finds no prescriptive steps in the body (pure reference
   material), adherence is not-applicable, not a pass. Frontmatter and the harness-appended
   `Location:/Allowed tools:/Available resources:` block are stripped before judging.
5. **Fix order when selection fails:** the router only sees the frontmatter `name` +
   `description`, so overlapping/vague descriptions are the usual cause — sharpen "Use when… /
   Triggers on:" before touching the body.
6. **Missing trajectory** (`trajectory=None`) yields `test_pass=False` not-applicable rows — a
   broken capture shows up as a failure, not a silent pass.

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
| Did the agent load the right SKILL.md, and follow its steps? | `strands-agent-evals` (skill evaluators) |

## Sources
- https://github.com/strands-agents/evals
- https://raw.githubusercontent.com/strands-agents/evals/main/README.md
- https://pypi.org/project/strands-agents-evals/1.13.2/ (§4 verified from the 1.13.2 wheel source: `strands_evals/experimental/context_utilization_evaluator.py`, `strands_evals/evaluators/_judge_tools.py`)
- https://pypi.org/project/strands-agents-evals/1.13.2/ (§5 verified from the 1.13.2 wheel source: `evaluators/deterministic/skill_invoked.py`, `evaluators/skill_selection_accuracy_evaluator.py`, `evaluators/skill_instruction_following_evaluator.py`, `extractors/skills/_patterns.py`)
- https://pypi.org/project/strands-agents-evals/1.14.0/ (disclosure + case_summaries verified by diffing the 1.13.2 vs 1.14.0 wheels: `evaluators/evaluator.py`, `evaluators/_trace_index.py`, `detectors/constants.py`, `evaluators/cascade.py`, `types/evaluation_report.py`)
- https://aws.amazon.com/blogs/machine-learning/evaluate-skill-equipped-agents-with-strands-evals-and-amazon-bedrock-agentcore/ and https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/skill-evaluators.html (search-snippet corroboration only — hosts blocked from sandbox)
- https://langfuse.com/blog/2026-12-01-how-to-evaluate-an-agent-skill (Dec 1 2026; routing-eval dataset design, search snippet only)
- https://techwithibrahim.medium.com/top-7-ai-agent-evaluation-frameworks-to-know-in-2026-786828662571
