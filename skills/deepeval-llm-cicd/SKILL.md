---
name: deepeval-llm-cicd
description: |
  Pytest-native LLM quality evaluation framework for CI/CD regression gating using DeepEval.
  Use when setting up automated LLM quality gates in CI, measuring answer relevancy /
  faithfulness / hallucination, or running LLM evals as unit tests in a pull-request pipeline.
  Triggers on: "deepeval", "LLM evaluation CI", "LLM quality gate", "pytest LLM eval",
  "answer relevancy metric", "faithfulness metric", "hallucination detection CI",
  "regression test LLM", "assert_test deepeval", "agent loop detection", "tool permission metric",
  "flaky metric deepeval", "deepeval flaky test case", "deepeval typescript", "deepeval npm",
  "deepeval-ts", "deepeval vitest", "toPass matcher", "MCPUseMetric", "MCPTaskCompletionMetric",
  "MultiTurnMCPUseMetric", "deepeval mcp evaluation", "test agent mcp tool use",
  "ToolCallType", "tool type mismatch deepeval", "ToolCorrectnessMetric mcp vs function",
  "deepeval voice metrics", "VoiceNaturalnessMetric", "SpeechIntelligibilityMetric",
  "VoiceConsistencyMetric", "TurnTakingNaturalnessMetric", "AgentResponsivenessMetric",
  "AudioIntegrityMetric", "VoiceReliabilityMetric", "test voice agent CI deepeval",
  "deepeval score direction flip", "BiasMetric threshold", "ToxicityMetric threshold",
  "HallucinationMetric threshold", "MisuseMetric threshold", "warn_score_direction_flipped",
  "deepeval 4.2.0", "ToolUseMetric", "GoalAccuracyMetric", "TopicAdherenceMetric",
  "PlanQualityMetric", "PlanAdherenceMetric", "StepEfficiencyMetric", "plan quality deepeval",
  "plan adherence agent trace", "step efficiency metric",
  "tool selection metric deepeval", "goal accuracy conversational", "topic adherence metric",
  "VoiceConfig ConversationSimulator", "VapiConnector", "PipecatConnector deepeval",
  "deepeval voice connector", "live voice agent simulation deepeval", "WebRTCConnector",
  "deepeval webrtc voice testing", "aiortc voice agent test", "deepeval Jev", "TypeSafe AI",
  "System One model", "deepeval set-typesafe", "TypeSafeModel", "Jev judge model",
  "deepeval Classifiers", "TopicClassifier", "UseCaseClassifier", "IssueClassifier", "multi_label classifier", "label discovery", "categorical LLM-as-judge", "deepeval eval_mode", "DEEPEVAL_EVAL_MODE",
  "deepeval set-eval-mode", "hybrid eval mode deepeval", "system_one eval mode",
  "deepeval 4.3.7", "ResponseLatencyMetric", "TimeToFirstResponseMetric", "AudioLoopMetric", "EchoMetric",
  "BackgroundNoiseMetric", "UnexpectedCallEndMetric", "RepromptMetric", "DEEPEVAL_VOICE_EVAL_MODE",
  "call_recording_path deprecated", "agent_channel", "AgentJudge", "agent-as-a-judge deepeval".
---

# DeepEval — LLM Quality CI/CD Regression Testing

DeepEval (by Confident AI) turns LLM evaluations into pytest-style unit tests.
Each quality metric produces a pass/fail that can block a PR like any other test failure.

Distinct from:
- `llm-red-teaming` — adversarial security/prompt-injection testing
- `llm-production-observability` — runtime monitoring & drift detection
- `chatbot-tester` — end-to-end functional pipeline testing

## Install

```bash
pip install deepeval
deepeval login   # optional: connects to Confident AI dashboard for trend tracking
```

## Core Concepts

| Term | Meaning |
|---|---|
| `LLMTestCase` | One input → actual_output (+ optional expected_output, context) |
| `Metric` | Scorer that evaluates the test case (0–1, pass/fail threshold) |
| `EvaluationDataset` | Collection of test cases (loaded from CSV, JSON, or Confident AI) |
| `assert_test()` | pytest-compatible assertion — fails the test if any metric fails |

## Key Metrics

```python
from deepeval.metrics import (
    AnswerRelevancyMetric,   # Is output on-topic for the input?
    FaithfulnessMetric,      # Is output grounded in the provided context?
    HallucinationMetric,     # Does output contain facts not in context?
    ContextualRecallMetric,  # Did retrieval surface the right chunks?
    GEval,                   # Custom rubric-based metric (any criterion)
)
```

All metrics use an LLM-as-a-Judge internally (configurable model).

## Minimal Example

```python
# tests/test_llm_quality.py
import pytest
from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric, FaithfulnessMetric

@pytest.mark.parametrize("test_case", [
    LLMTestCase(
        input="What is the refund policy?",
        actual_output=my_llm("What is the refund policy?"),
        retrieval_context=["Refunds are processed within 5–7 business days."],
    ),
])
def test_rag_quality(test_case):
    assert_test(test_case, [
        AnswerRelevancyMetric(threshold=0.7),
        FaithfulnessMetric(threshold=0.8),
    ])
```

```bash
deepeval test run tests/test_llm_quality.py        # run serially
deepeval test run tests/test_llm_quality.py -n 4   # 4 parallel eval workers
```

## Loading Goldens (Dataset)

```python
from deepeval.dataset import EvaluationDataset

# From JSON file
dataset = EvaluationDataset()
dataset.add_test_cases_from_json_file(
    file_path="goldens.json",
    input_key_name="input",
    actual_output_key_name="actual_output",
    expected_output_key_name="expected_output",
    context_key_name="context",
)

# From Confident AI dashboard (enables trend tracking across runs)
dataset = EvaluationDataset()
dataset.pull(alias="production-goldens")
```

## GitHub Actions Integration

```yaml
# .github/workflows/llm-quality.yml
name: LLM Quality Gate

on: [pull_request]

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install deepeval pytest

      - name: Run LLM evals
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}   # judge model
          CONFIDENT_API_KEY: ${{ secrets.CONFIDENT_API_KEY }}  # optional dashboard
        run: deepeval test run tests/test_llm_quality.py -n 4

      - name: Upload junit results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: llm-eval-results
          path: "**/.deepeval-cache/**"
```

## Custom Rubric Metric (GEval)

When no built-in metric fits, define a natural-language rubric:

```python
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCaseParams

tone_metric = GEval(
    name="Professional Tone",
    criteria="The response is professional, concise, and does not use slang.",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.7,
)
```

## RAG Pipeline Evaluation

```python
from deepeval.metrics import (
    ContextualPrecisionMetric,
    ContextualRecallMetric,
    ContextualRelevancyMetric,
)

rag_case = LLMTestCase(
    input="What are the return window deadlines?",
    actual_output=rag_pipeline.query("What are the return window deadlines?"),
    expected_output="Items must be returned within 30 days of purchase.",
    retrieval_context=rag_pipeline.get_retrieved_chunks("What are the return window deadlines?"),
)

assert_test(rag_case, [
    ContextualPrecisionMetric(threshold=0.7),   # retrieved chunks relevant?
    ContextualRecallMetric(threshold=0.8),      # expected answer in chunks?
    FaithfulnessMetric(threshold=0.85),         # output grounded in chunks?
])
```

## Recommended Thresholds (Starting Points)

| Metric | Development | Release gate |
|---|---|---|
| AnswerRelevancy | ≥ 0.6 | ≥ 0.75 |
| Faithfulness (RAG) | ≥ 0.7 | ≥ 0.85 |
| Hallucination (deepeval ≥ 4.2.0) | ≥ 0.8 (higher = better) | ≥ 0.9 |
| Hallucination (deepeval < 4.2.0) | ≤ 0.2 (lower = better) | ≤ 0.1 |
| ContextualRecall | ≥ 0.65 | ≥ 0.80 |

Tighten after baseline runs; never set thresholds before collecting data on your system. The
Hallucination row's direction depends on your installed version — see the score-direction flip
below before picking a threshold for Hallucination/Bias/Toxicity/Misuse.

## Safety Metric Score-Direction Flip: Bias/Toxicity/Hallucination/Misuse (v4.2.0, August 2026)

DeepEval 4.2.0 flipped the scoring direction of four metrics — `BiasMetric`, `ToxicityMetric`,
`HallucinationMetric`, `MisuseMetric` — to match every other metric in the library. This is a
**silent breaking change for any threshold you already have configured**, not an opt-in migration:

- **Before 4.2.0**: score was the *proportion of violations found* (0 = clean, 1 = fully biased/
  toxic/hallucinated/misused). `threshold` acted as a *maximum* — `is_successful()` passed when
  `score <= threshold`. `strict_mode` set the effective threshold to `0`.
- **From 4.2.0**: score is now *1 minus that proportion* (1 = clean, 0 = fully bad), consistent
  with `AnswerRelevancyMetric`/`FaithfulnessMetric`/every other metric. `threshold` is now a
  *minimum* — the base class's default `score >= threshold` applies (each metric's own
  `is_successful()` override was deleted). `strict_mode` now sets the effective threshold to `1`.

A `threshold=0.2` that used to mean "pass if at most 20% of statements are biased" now means
"pass only if the bias score is at least 0.2" — i.e. it passes almost everything, the opposite of
the old intent. DeepEval emits a one-time-per-metric-name `DeprecationWarning` (via
`warn_score_direction_flipped`, shown in pytest's warnings summary) the first time each of these
four metrics is instantiated, but it does **not** fail the run or rewrite your threshold — CI keeps
going green on the old, now-inverted, config unless you fix it by hand:

```python
# Before 4.2.0
BiasMetric(threshold=0.2)        # pass if <=20% biased

# From 4.2.0 — same intent, flipped number
BiasMetric(threshold=0.8)        # pass if >=80% unbiased
```

Action when upgrading across 4.2.0: grep your suite for `BiasMetric(`, `ToxicityMetric(`,
`HallucinationMetric(`, `MisuseMetric(` and invert every explicit `threshold=` (`new = 1 - old`);
re-baseline rather than guess, since the underlying judge behavior is unchanged, only the number
reported is inverted. **Not affected**: `PIILeakageMetric`, `RoleViolationMetric`,
`NonAdviceMetric`, and every other metric already scored "higher is better" and did not change.
Verified via a direct diff of the official PyPI sdists for `deepeval` 4.1.10 vs 4.2.0 (`bias.py`,
`toxicity.py`, `hallucination.py`, `misuse.py`, `metrics/utils.py` — the only metric files that
changed in that release; no other new files or metrics shipped in 4.2.0).

## Marking a Metric or Test Case Flaky (v4.1.4, July 2026)

Some checks are flaky for reasons outside your system's control (a judge model's own
inconsistency, an unstable third-party dependency in the test fixture) but you still want the
result tracked, not silently deleted. DeepEval 4.1.4 added a `flaky` boolean on both `Metric` and
`LLMTestCase`, but **only the test-case-level flag changes `assert_test()`'s pass/fail behavior**
— re-verified directly against source (`evaluate/utils.py`'s `_is_metric_successful()` and
`assert_test()`'s own raise/warn branch in `evaluate/evaluate.py`) after an earlier version of
this section overstated the metric-level flag's effect:

```python
from deepeval.metrics import FaithfulnessMetric
from deepeval.test_case import LLMTestCase

# Metric-level flaky: recorded into MetricData (visible in reports / the Confident AI dashboard)
# for your own filtering, but it does NOT stop this metric's failure from failing the test case —
# _is_metric_successful() only checks metric_data.error / metric_data.success, never .flaky.
flaky_metric = FaithfulnessMetric(threshold=0.85, flaky=True)

# Test-case-level flaky is what actually gates CI: any failing metric on this test case makes
# assert_test() emit warnings.warn(...) (shows up in pytest's warnings summary) instead of
# raising AssertionError — so a flaky *test case* can't block CI, but a flaky *metric* alone can.
test_case = LLMTestCase(
    input="...", actual_output="...", retrieval_context=[...],
    flaky=True,
)
```

Set `flaky=True` on the **test case**, not just the metric, if the goal is to stop a known-unstable
eval from blocking CI — the metric-level flag alone won't do it. Prefer this over deleting or
skipping a known-unstable eval outright either way — the run still shows up in `deepeval test run`
output and the Confident AI dashboard (if connected), so you can watch its trend and un-flake it
later instead of losing visibility into it.

## Agent Evaluation Metrics

When testing AI agents (tool use, multi-step reasoning), use agent-specific metrics:

```python
from deepeval.metrics import TaskCompletionMetric, ToolCorrectnessMetric

agent_case = LLMTestCase(
    input="Book a flight from Hanoi to HCMC for next Monday",
    actual_output=agent.run("Book a flight from Hanoi to HCMC for next Monday"),
    # tools_called is populated from your agent's trace
)

assert_test(agent_case, [
    TaskCompletionMetric(threshold=0.8),     # did the agent achieve the user's goal?
    ToolCorrectnessMetric(threshold=0.9),    # were the right tools called in the right order?
])
```

### Multi-Turn Tool Checks — `ConversationToolCorrectnessMetric` (v4.3.6, November 2026)

`ToolCorrectnessMetric` only sees one `LLMTestCase`. For chatbots/agents that call tools across a
conversation, 4.3.6 adds `ConversationToolCorrectnessMetric` on `ConversationalTestCase`, plus a new
`expected_tools` field on the test case and a `turn` index on `ToolCall` (verified by diffing the
4.3.5 vs 4.3.6 wheels). Deterministic — no judge LLM.

```python
from deepeval.metrics import ConversationToolCorrectnessMetric
from deepeval.test_case import ConversationalTestCase, Turn, ToolCall

case = ConversationalTestCase(
    turns=[
        Turn(role="user", content="What's my data balance?"),
        Turn(role="assistant", content="You have 3 GB left.", tools_called=[ToolCall(name="get_balance")]),
        Turn(role="user", content="Top up 5 GB"),
        Turn(role="assistant", content="Done.", tools_called=[ToolCall(name="top_up")]),
    ],
    expected_tools=[
        ToolCall(name="get_balance", turn=1),   # pinned: must happen on turns[1]
        ToolCall(name="top_up", turn=3),        # pinned: must happen on turns[3]
        ToolCall(name="log_interaction"),       # unpinned: any assistant turn is fine
    ],
)
assert_test(case, [ConversationToolCorrectnessMetric(threshold=1.0, should_consider_ordering=True)])
```

- `turn` is a **0-based index into `turns`** and must point at an `assistant` turn — otherwise
  `MissingTestCaseParamsError` (fails loudly; good). Simulated conversations shift indices, so pin
  only on fixed scripted conversations; use unpinned expectations for simulator output.
- Score = **mean of per-check scores** (one check per pinned turn + one "Any turn" check for unpinned
  tools against calls not already matched). One missed tool in a 5-check case still scores 0.8 —
  use `threshold=1.0` or `strict_mode=True` for hard gates.
- Same knobs as `ToolCorrectnessMetric`: `evaluation_params` (`ToolCallParams` for args/output),
  `should_exact_match`, `should_consider_ordering`.

### Tool-Type-Aware Scoring in `ToolCorrectnessMetric` (v4.1.9, August 2026)

`ToolCall` gained a `type: ToolCallType` field back in v4.1.8 (`ToolCallType.FUNCTION` default,
`ToolCallType.MCP` for MCP-classified calls — see the `MCPUseMetric` v4.1.8 section below), but
until 4.1.9 that field was informational only for `ToolCorrectnessMetric`. As of 4.1.9,
`ToolCorrectnessMetric` requires `type` equality alongside `name` as a match precondition in
**all three** scoring modes — exact match (`should_exact_match=True`), the ordering-aware
weighted-LCS mode (`should_consider_ordering=True`), and the default order-independent mode. A
`tools_called` entry with the right `name` but the wrong `type` no longer counts as a match; it's
scored the same as if the wrong tool had been called outright, and `.reason` now names the
mismatch explicitly (`"{name} (expected {expected_type}, called {called_type})"`, appended as
`"Tool type mismatches: [...]"` for exact match or `"tool type mismatches [...]"` for the other
two modes).

Practical gotcha this creates: `type` only gets auto-classified on both `expected_tools` *and*
`tools_called` when tests run through `evaluate(mcp_servers=...)` (`process_mcp_servers()`
classifies both sides consistently). `assert_test()` still has no `mcp_servers` param, so if you
hand-set `expected_tools=[ToolCall(name="get_weather", type=ToolCallType.MCP)]` but assert via
`assert_test()` against an untyped `tools_called` (which defaults to `ToolCallType.FUNCTION`),
`ToolCorrectnessMetric` now fails that pair on type alone even though the name matched — a
regression trap for suites upgrading from pre-4.1.9 where `type` was ignored. Either classify both
sides the same way (both through `mcp_servers=` auto-classification, or both manually set to the
same `ToolCallType`), or route MCP-aware `ToolCorrectnessMetric` runs through `evaluate()` instead
of `assert_test()`. Verified against `deepeval/test_case/llm_test_case.py` (`ToolCallType`,
`ToolCall.type`) and `deepeval/metrics/tool_correctness/tool_correctness.py`
(`_get_type_mismatches`, `_calculate_exact_match_score`, `_calculate_non_exact_match_score`,
`_compute_weighted_lcs`), tag `python-v4.1.9`.

## Loop Detection & Tool Permission Metrics (v4.1.3, July 2026)

Two deterministic (no-LLM-judge) agent metrics shipped in DeepEval 4.1.3 — cheaper and more
reliable than judge-based metrics for the specific failure modes they target.

**`AgentLoopDetectionMetric`** catches infinite/cyclical agent loops directly from the trace,
without needing a judge model to notice the agent is stuck. Combines three independent
sub-signals into a weighted 0.0 (severe looping) – 1.0 (clean execution) score:
- tool-call repetition — identical `(name, args)` pairs; score degrades at `repetition_threshold`
  (default 3) and bottoms out at double that
- reasoning stagnation — bigram Jaccard + `SequenceMatcher` similarity across consecutive LLM
  outputs (`similarity_threshold` default 0.85); short outputs (<20 meaningful words) are skipped
  to avoid boilerplate false positives
- call-graph cycles — DFS over the trace's nested `children` tree for a repeated
  `type:name:input_hash` appearing twice on one root-to-leaf path

```python
from deepeval.metrics import AgentLoopDetectionMetric

loop_metric = AgentLoopDetectionMetric(
    threshold=0.5,
    repetition_threshold=3,
    similarity_threshold=0.85,
)
assert_test(agent_case, [loop_metric])
# loop_metric.score_breakdown exposes the three sub-signal scores individually
```

Needs trace data on `actual_output` (via `@observe`), same as `TaskCompletionMetric`.

**`ToolPermissionMetric`** is a deterministic (no judge model, no LLM cost) least-privilege
check: did the agent call only tools it was authorized to call? Distinct from
`ToolCorrectnessMetric` above, which compares against an *expected* tool sequence and cares
about task success — this only checks the permission boundary, independent of outcome.

```python
from deepeval.metrics import ToolPermissionMetric

permission_metric = ToolPermissionMetric(
    allowed_tools=["search_flights", "get_weather"],   # least-privilege allowlist
    # or: denied_tools=["delete_account", "issue_refund"],  # denylist; denial always wins
)
assert_test(agent_case, [permission_metric])  # score = fraction of calls that stayed in-policy
```

Requires at least one of `allowed_tools`/`denied_tools` (raises `ValueError` if neither is set);
only needs `tools_called` on the test case — cheap enough to run on every agent test, not just
release gates.

## Plan Quality, Plan Adherence & Step Efficiency Metrics

Three more single-turn agentic metrics exist in DeepEval's `metrics/__init__.py` alongside
`TaskCompletionMetric` (confirmed via direct read of the package's export list — none of the three
were previously documented in this skill) that score the agent's *plan*, not just its final
outcome. All three: only need `input`/`actual_output` on the `LLMTestCase`, set
`requires_trace = True` (they extract the task and the agent's plan from the trace, same
mechanism as `TaskCompletionMetric`/`AgentLoopDetectionMetric`), default `threshold=0.5`, and
score against a five-level LLM-judged rubric rather than a deterministic formula:

- **`PlanQualityMetric`** — judges the plan itself, independent of execution: is it "Inadequate",
  "Weak", "Adequate but flawed", "Good", or "Excellent" for the task at hand? Catches an agent that
  stumbles into the right answer via a bad plan — something `TaskCompletionMetric` alone can't see
  since it only looks at whether the goal was reached.
- **`PlanAdherenceMetric`** — compares the plan against what the agent actually executed, rating
  "No" / "Weak" / "Partial" / "Strong" / "Perfect" adherence. Catches an agent that plans well but
  drifts mid-run. If the trace has no extractable plan, it scores 1.0 automatically rather than
  penalizing agents that don't externalize a plan step.
- **`StepEfficiencyMetric`** — rates "Highly inefficient" through "Perfectly efficient": did the
  agent take a reasonable number of steps, or pad the trace with redundant/unnecessary tool calls
  and reasoning turns even though it got the task done? Complements `TaskCompletionMetric` (which
  doesn't penalize wasted steps as long as the goal is met).

```python
from deepeval.metrics import PlanQualityMetric, PlanAdherenceMetric, StepEfficiencyMetric

assert_test(agent_case, [
    PlanQualityMetric(threshold=0.6),
    PlanAdherenceMetric(threshold=0.6),
    StepEfficiencyMetric(threshold=0.6),
])
```

Use these three alongside `TaskCompletionMetric`/`ToolCorrectnessMetric` for a fuller agent-trace
gate: `TaskCompletionMetric` catches "didn't reach the goal", `ToolCorrectnessMetric` catches
"called the wrong tools", and this trio catches "reached the goal, but via a bad, drifting, or
wasteful plan" — a failure mode a task-completion-only gate misses entirely. Verified directly
against `deepeval/metrics/plan_quality/plan_quality.py`,
`deepeval/metrics/plan_adherence/plan_adherence.py`, and
`deepeval/metrics/step_efficiency/step_efficiency.py` on GitHub `main` (the `deepeval.com` docs
site 403'd the fetcher, same recurring pattern noted throughout this log for this domain).

## Multi-Turn (Conversational) Evaluation

Use `ConversationalTestCase` when correctness depends on conversation history — chatbots,
support bots, onboarding wizards, or any system where later turns reference earlier context.
Single-turn `LLMTestCase` metrics cannot detect context loss or persona drift across turns.

```python
from deepeval.test_case import ConversationalTestCase, Turn
from deepeval.metrics.conversation import (
    KnowledgeRetentionMetric,
    RoleAdherenceMetric,
    ConversationCompletenessMetric,
)

def test_support_conversation():
    test_case = ConversationalTestCase(
        turns=[
            Turn(role="user",      content="My order #1234 is late."),
            Turn(role="assistant", content="I'm sorry. Let me check order #1234 for you."),
            Turn(role="user",      content="It was supposed to arrive yesterday."),
            Turn(role="assistant", content="You're right — order #1234 was due yesterday. I've escalated it."),
            Turn(role="user",      content="What was my order number again?"),
            Turn(role="assistant", content="Your order number is #1234."),  # tests retention
        ],
        scenario="Customer support agent helping with a delayed delivery",
    )
    assert_test(test_case, [
        KnowledgeRetentionMetric(threshold=0.8),       # retains facts across turns
        RoleAdherenceMetric(threshold=0.7),             # stays in support-agent persona
        ConversationCompletenessMetric(threshold=0.7),  # user's goal was resolved
    ])
```

Three more conversational metrics (present since at least 4.1.10, undocumented here until now)
cover ground `KnowledgeRetentionMetric`/`RoleAdherenceMetric`/`ConversationCompletenessMetric`
don't:

- **`ToolUseMetric`** — requires `available_tools: List[ToolCall]` at construction. Groups the
  conversation into "unit interactions" (one user request through its resolution) and scores two
  things per interaction where a tool was used — was the *right* tool selected, and were its
  *arguments* correct — then combines both into one score with a two-part reason string. Distinct
  from the trace-level `ToolCorrectnessMetric`/`ArgumentCorrectnessMetric` in
  `llm-agent-trace-eval`: those score one isolated span; this scores tool use *as it plays out
  across a conversation*.
- **`GoalAccuracyMetric`** — no extra constructor args. Extracts `(user_goal, steps_taken)` per
  unit interaction and scores both whether the goal was achieved and whether the steps taken were
  a sound plan for it, combining into one score. Use for task-oriented bots (booking, support
  resolution) where "did the conversation actually get the user what they wanted" matters more
  than any single turn's wording.
- **`TopicAdherenceMetric`** — requires `relevant_topics: List[str]` at construction. Builds a
  TP/TN/FP/FN confusion matrix over the conversation's question/response pairs (did the bot answer
  in-scope questions and correctly refuse/deflect out-of-scope ones) and scores accuracy from that
  matrix. Use to catch scope creep — a support bot that starts giving medical or legal advice, or
  a narrow-domain bot that a user has walked off-topic.

```python
from deepeval.metrics import ToolUseMetric, GoalAccuracyMetric, TopicAdherenceMetric
from deepeval.test_case import ToolCall

assert_test(test_case, [
    ToolUseMetric(available_tools=[ToolCall(name="check_order_status"), ToolCall(name="escalate_to_human")], threshold=0.7),
    GoalAccuracyMetric(threshold=0.7),
    TopicAdherenceMetric(relevant_topics=["order status", "shipping", "returns"], threshold=0.8),
])
```

Multi-turn simulation (auto-generate the user turns using an LLM):
```python
from deepeval.synthesizer import ConversationalSynthesizer

synth = ConversationalSynthesizer()
conversations = synth.simulate(
    scenario="User complains about missing shipment",
    agent_fn=my_chatbot.respond,
    num_turns=6,
    num_conversations=10,
)
# Returns list[ConversationalTestCase] ready for assert_test()
```

## MCP-Aware Agent Evaluation (v4.1.6/4.1.7, August 2026)

If your agent talks to Model Context Protocol servers, `LLMTestCase` and `ConversationalTestCase`
now carry dedicated MCP fields — `mcp_servers` (`MCPServer`: `server_name`, `transport`,
`available_tools`/`available_resources`/`available_prompts`), `mcp_tools_called`
(`MCPToolCall`: `name`, `args`, `result`), `mcp_resources_called` (`MCPResourceCall`: `uri`,
`result`), and `mcp_prompts_called` (`MCPPromptCall`: `name`, `result`) — plus three metrics
that judge MCP usage directly, instead of treating MCP calls as generic `tools_called` and
losing the resource/prompt-primitive distinction:

- **`MCPUseMetric`** (single-turn, `LLMTestCase`) — scores `min(primitive_selection_score,
  argument_correctness_score)`: did the agent pick the right MCP tool/resource/prompt for the
  input, and were the arguments passed to it correct? Distinct from `ToolCorrectnessMetric`,
  which only compares against an expected call sequence and doesn't know about MCP's
  tool/resource/prompt primitive split.
- **`MultiTurnMCPUseMetric`** (conversational) — the same selection/argument scoring, averaged
  per-task across a multi-turn conversation's "unit interactions" instead of one isolated call.
- **`MCPTaskCompletionMetric`** (conversational) — extracts individual tasks from the
  conversation, scores whether each was completed (accounting for the MCP tool calls/results
  used to complete it), and averages the per-task scores.

All three take the same common kwargs as other metrics (`threshold`, `model`, `include_reason`,
`strict_mode`, `flaky`, `async_mode`) and need the relevant `mcp_*` fields actually populated to
have anything to judge — instrument your agent's MCP client to record calls into these fields
rather than reusing `tools_called`.

```python
from deepeval.test_case import LLMTestCase, MCPServer, MCPToolCall
from deepeval.metrics import MCPUseMetric

mcp_case = LLMTestCase(
    input="What's the weather in Hanoi?",
    actual_output=agent.run("What's the weather in Hanoi?"),
    mcp_servers=[MCPServer(server_name="weather-mcp", transport="stdio")],
    mcp_tools_called=[MCPToolCall(name="get_weather", args={"city": "Hanoi"}, result="28C, clear")],
)

assert_test(mcp_case, [MCPUseMetric(threshold=0.7)])
```

Use this instead of (or alongside) `skills/mcp-server-testing` — that skill tests an MCP
*server* itself as the system under test (protocol/contract/security); these metrics evaluate an
*agent's* use of MCP servers as part of its response quality, the same CI-gate pattern as every
other metric in this skill.

**v4.1.8 (August 2026): auto-classification from `evaluate(mcp_servers=...)`.** The manual
`mcp_tools_called`/`MCPToolCall` instrumentation above still works, but `evaluate()` (not
`assert_test()`) now takes a top-level `mcp_servers` param that removes it for the common case:

```python
from deepeval import evaluate
from deepeval.test_case import LLMTestCase, ToolCall

test_case = LLMTestCase(
    input="What's the weather in Hanoi?",
    actual_output=agent.run("What's the weather in Hanoi?"),
    tools_called=[ToolCall(name="get_weather", input_parameters={"city": "Hanoi"})],
)

evaluate(
    test_cases=[test_case],
    metrics=[MCPUseMetric(threshold=0.7)],
    mcp_servers=[my_official_mcp_server],  # a real mcp.server.MCPServer instance works directly
)
```

Passing the **real MCP SDK server object** (not DeepEval's `MCPServer` dataclass) is now
supported directly — `evaluate()` calls the live server's `list_tools()`/`list_resources()`/
`list_prompts()` to build the tool inventory itself. It then walks every test case's plain
`tools_called`/`expected_tools` (ordinary `ToolCall`, not `mcp_tools_called`) and flips
`ToolCall.type` from its new default `ToolCallType.FUNCTION` to `ToolCallType.MCP` for any call
whose `name` matches one of the server's tools — so `MCPUseMetric` can score MCP usage from
tool-call instrumentation you likely already have, without a separate `mcp_tools_called`
recording path. This only fires through `evaluate()`'s `mcp_servers` kwarg or a `mcp_servers`
already set directly on the test case; `assert_test()` still has no `mcp_servers` parameter, so
route MCP-classified runs through `evaluate()`. Verified against `deepeval/test_case/mcp.py`
(`normalize_mcp_servers`, `_from_official_mcp_server`), `deepeval/test_case/utils.py`
(`classify_tool_call_types`, `process_mcp_servers`), and the `evaluate()`/`assert_test()`
signatures in `deepeval/evaluate/evaluate.py`.

## Voice Metrics (v4.1.10, August 2026)

DeepEval 4.1.10 adds seven audio-channel metrics for testing voice agents (IVR bots, phone-call
assistants, TTS/voice-connector pipelines) directly in a pytest CI gate — the same
`assert_test()`/threshold pattern as every other metric here, applied to `ConversationalTestCase`
turns that carry audio. Unlike the judge-based metrics above, all seven are **dependency-free
acoustic analysis** (PCM decoding, RMS/pitch/zero-crossing math) — no LLM call, no judge cost, and
deterministic given the same WAV bytes:

```python
from deepeval.metrics import (
    VoiceNaturalnessMetric,      # clipping, dropouts, pacing, pitch variation → does it sound robotic?
    SpeechIntelligibilityMetric, # SNR, volume, clipping, dropouts → can a listener understand it?
    VoiceConsistencyMetric,      # pitch/loudness/timbre stability across turns → same voice throughout?
    TurnTakingNaturalnessMetric, # gap/overlap timing between speaker turns → natural back-and-forth?
    AgentResponsivenessMetric,   # did every user turn that needed a reply get one, with audio?
    AudioIntegrityMetric,        # missing/undecodable audio, abrupt cutoffs, loops
    VoiceReliabilityMetric,      # composite: 0.5 * responsiveness + 0.5 * audio integrity
)
```

Audio lives on `Turn.audio` (a `deepeval.test_case.Audio`), built from a file/URL or in-memory
bytes — e.g. straight from a TTS or voice-connector call:

```python
from deepeval.test_case import ConversationalTestCase, Turn, Audio

test_case = ConversationalTestCase(
    turns=[
        Turn(role="user", content="What's my account balance?",
             audio=Audio(url="fixtures/user_turn1.wav", start_time=0.0)),
        Turn(role="assistant", content="Your balance is $1,240.",
             audio=Audio.from_bytes(tts_output_bytes, mimeType="audio/wav", start_time=2.1)),
    ],
)

assert_test(test_case, [
    VoiceNaturalnessMetric(threshold=0.7),
    AudioIntegrityMetric(threshold=0.9),
])
```

Gotchas verified directly against source (`deepeval/metrics/voice/`, tag `python-v4.1.10`):
- Audio must be **16-bit PCM WAV**; anything else raises inside `analyze_audio()` and that turn is
  skipped (or, for `AudioIntegrityMetric`/`VoiceReliabilityMetric`, counted as a critical failure)
  rather than silently scored — check `.score_breakdown["turns"]` for per-turn `"error"` entries
  before trusting a suspiciously high score on a run with encoding problems.
- `TurnTakingNaturalnessMetric` needs `start_time` set on **every** audio turn's `Audio` object
  (it's a field on `Audio`, not `Turn`) — the metric derives gaps/overlaps from real timestamps
  and returns `None` rather than guessing sequential timing if any is missing.
- `VoiceConsistencyMetric` needs at least 2 decodable assistant-audio turns; single-turn test
  cases return `None`, not a score.
- All seven return `None` (not 0.0) when there isn't enough eligible audio to evaluate —
  distinguish "nothing to measure" from "measured and failed" when reading results in CI.
- Metric-level `flaky` does *not* stop a bad score from failing the test case (see the corrected
  v4.1.4 section above) — for real (not synthesized) recordings where acoustic noise is expected
  to vary run-to-run, set `flaky=True` on the **test case** wrapping
  `VoiceConsistencyMetric`/`TurnTakingNaturalnessMetric` if you don't want that variance blocking CI.

Complements — not a replacement for — `skills/voice-ai-agent-testing`'s WER/latency/barge-in
methodology: these metrics score the *audio artifact itself* (clarity, naturalness, integrity)
from recorded turns, they don't measure transcription accuracy or wall-clock response latency.
Run both: `voice-ai-agent-testing`'s replay-corpus + synthetic-noise-injection harness to generate
the audio, these metrics as the pytest-native CI gate on top of it.

Sources: https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/base_metric.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/naturalness.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/intelligibility.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/consistency.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/turn_taking.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/reliability.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/integrity.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/responsiveness.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/voice/_analysis.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/metrics/__init__.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/voice/timeline.py,
https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.10/deepeval/test_case/llm_test_case.py (`Audio` class),
https://pypi.org/pypi/deepeval/json (confirmed v4.1.10 latest, Aug 21 2026)

### Automated Live Voice-Agent Simulation via Connectors (v4.2.1–4.2.2, Sep 2026)

The Voice Metrics above score a `ConversationalTestCase` you already built by hand (recorded/TTS
audio dropped onto `Turn.audio`). `ConversationSimulator` can now generate those test cases itself
by driving a **live** voice agent through a `VoiceConfig`, instead of you wiring up TTS/STT and
turn objects manually:

```python
from deepeval.simulator import ConversationSimulator
from deepeval.voice import VoiceConfig
from deepeval.voice.connectors import VapiConnector  # also: ElevenLabsConnector, LiveKitConnector, PipecatConnector

simulator = ConversationSimulator(
    voice_config=VoiceConfig(
        connector=VapiConnector(assistant_id="...", api_key="..."),
        # tts_model / stt_model default to OpenAI via env vars (DEEPEVAL_TTS_MODEL/DEEPEVAL_STT_MODEL)
    ),
    async_mode=True,  # required for voice mode
)

test_cases = simulator.simulate(conversational_goldens=goldens, max_user_simulations=10)
assert_test(test_cases[0], [VoiceNaturalnessMetric(threshold=0.7)])
```

The simulator speaks each simulated user turn (TTS), sends it to the agent over the connector,
transcribes the agent's spoken reply (STT), and assembles the resulting `ConversationalTestCase`
with real `Turn.audio` already attached — ready for the Voice Metrics above with no manual audio
plumbing. `PipecatConnector` and `VapiConnector` are new in 4.2.1/4.2.2; `ElevenLabsConnector` and
`LiveKitConnector` existed earlier and were restructured onto the same connector interface. A
`ConversationSimulator` takes exactly one of `model_callback` (text agents, the existing pattern)
or `voice_config` (voice agents) — passing both or neither raises `TypeError`.

Caveats verified directly against source, not docs (`deepeval.com` is blocked to this session's
fetcher entirely): each provider's own connector module ships a contributor-facing `README.md`
listing exactly which of that vendor's protocol features are/aren't wired up yet (e.g. Vapi's
notes it doesn't yet surface the agent-side ASR transcript of *your* synthesized audio, only the
agent's spoken reply) — read the connector's own README before assuming full parity with driving
that platform's SDK directly.

Sources: https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/voice/connectors/providers/__init__.py,
https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/voice/connectors/providers/vapi/connector.py,
https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/voice/connectors/providers/vapi/README.md,
https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/voice/config.py,
https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/simulator/conversation_simulator.py,
https://pypi.org/pypi/deepeval/4.2.0/json, https://pypi.org/pypi/deepeval/4.2.2/json (wheel diff confirming Pipecat/Vapi are new between these two releases)

### Protocol-Agnostic `WebRTCConnector` (v4.2.3, Sep 2026)

The connectors above are each wired to one vendor's SDK/API. `WebRTCConnector` instead speaks
plain WebRTC, so it works against **any** voice agent that exposes a raw WebRTC signaling
endpoint — a self-hosted agent, or a vendor with no dedicated connector yet — without waiting for
a provider-specific integration:

```python
from deepeval.voice import VoiceConfig
from deepeval.voice.connectors import WebRTCConnector  # requires: pip install aiortc av

connector = WebRTCConnector(
    signaling_url="https://agent.example.com/webrtc/offer",  # http(s):// POSTs the SDP offer, gets an SDP answer back
    # or ws(s):// — exchanges {"type": "offer"/"answer"/"candidate", ...} JSON messages instead
    data_channel="text",       # optional: agent transcripts arrive over this WebRTC data channel
    ice_servers=["stun:stun.l.google.com:19302"],
    turn_detection="balanced", # same turn-detection knob as the other connectors
)
simulator = ConversationSimulator(voice_config=VoiceConfig(connector=connector), async_mode=True)
```

Needs the optional `aiortc`/`av` dependencies (not installed with base `deepeval`). Two signaling
modes only: an `http(s)://` URL is POSTed the SDP offer and must answer with the SDP (raw or
`{"sdp": "..."}` JSON); a `ws(s)://` URL exchanges `offer`/`answer`/`candidate` JSON messages over
the socket for full ICE trickle support. Use this connector, not a vendor-specific one, for a
homegrown or self-hosted voice agent — anything speaking standard WebRTC rather than a supported
platform's proprietary transport.

Sources: https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/voice/connectors/transports/webrtc.py,
https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/voice/connectors/transports/__init__.py,
https://pypi.org/pypi/deepeval/json (raw PyPI JSON confirms 4.2.3 uploaded 2026-09-14, one day after 4.2.2 — cross-checked against a WebFetch summary of the same endpoint that hallucinated "December 2024" upload dates for these same version numbers, discarded per this log's standing practice; wheel diff of 4.2.2 vs 4.2.3 confirms `transports/webrtc.py` and the `WebRTCConnector` export are new in 4.2.3)

### Granular Voice Detectors, Hybrid Voice Mode & Call Recordings (v4.3.7, December 2026)

DeepEval 4.3.7 (PyPI 2026-12-01, no GitHub release notes — verified by diffing the 4.3.6 vs 4.3.7
wheels) splits the seven composite voice metrics above into **25 single-defect detectors** under
`deepeval/metrics/voice/{audio_defects,audio_level,prosody,timing,responsiveness,speech_quality}/`.
The seven composites (and `AudioGlitchMetric`, `TranscriptionAccuracyMetric`) still exist and old
module paths (`deepeval.metrics.voice.naturalness`, `deepeval.metrics.audio_glitch`, …) are aliased —
**nothing breaks on upgrade**. All new detectors import from `deepeval.metrics`:

| Group | Metrics (key knob, default) |
|---|---|
| Audio defects | `AbruptCutoffMetric`, `AudioClippingMetric`, `AudioDropoutMetric`, `AudioLoopMetric`, `DeadStreamMetric`, `HeldToneMetric`, `EchoMetric` (needs stereo call recording) |
| Audio level | `BackgroundNoiseMetric(min_snr_db=18)` (replies <2 s skipped), `LoudnessMetric(min_dbfs=-32, max_dbfs=-10)`, `LoudnessConsistencyMetric(max_shift_db=7)` (≥3 replies), `VolumeVarianceMetric(max_drift_db=15)` (replies <6 s skipped) |
| Prosody | `PitchVariationMetric(min_spread_semitones=1, max_spread_semitones=None)`, `AbruptPitchJumpMetric`, `PitchConsistencyMetric(max_shift_semitones=3)`, `SpeakingRateMetric(3.5–10.0 syllables/s)`, `PausesMetric(max_pause_ms=4000, max_pause_percent=50)` |
| Timing | `ResponseLatencyMetric(max_latency_seconds=4)`, `TimeToFirstResponseMetric(max_wait_seconds=3)` (score is 1 or 0), `ResponseDelayConsistencyMetric(max_shift_seconds=2)`, `AgentInterruptionMetric`, `UserInterruptionMetric` |
| Responsiveness | `FailedResponseMetric`, `SilentReplyMetric`, `RepromptMetric` (hybrid only), `UnexpectedCallEndMetric` (reads `metadata["end_reason"]`; 1 or 0) |

Every score is "share of replies/exchanges **without** the defect" (1 = clean), default
`threshold=0.5` — **raise thresholds for CI gates** (e.g. `ResponseLatencyMetric(threshold=0.9)`),
0.5 lets half the replies fail. Why use the granular ones: a failing composite
(`VoiceNaturalnessMetric` = clipping+dropout+loop+pauses+noise+rate+pitch) doesn't say *which*
defect regressed; gate on the detectors that map to bugs you actually ship (TTS clipping, stuck
buffer loops, slow first response) and keep the composite as a dashboard number.

```python
from deepeval import assert_test
from deepeval.metrics import (ResponseLatencyMetric, TimeToFirstResponseMetric,
                              AudioLoopMetric, EchoMetric, UnexpectedCallEndMetric)
from deepeval.test_case import ConversationalTestCase, Turn, Audio

tc = ConversationalTestCase(
    turns=[...],                                  # Turn(..., audio=...) as before, optional
    audio=Audio(url="calls/run_42.wav"),          # NEW: whole-call stereo WAV
    agent_channel="right",                        # NEW: default "right" (caller = left)
    metadata={"end_reason": "completed"},         # read by UnexpectedCallEndMetric
)
assert_test(tc, [
    ResponseLatencyMetric(max_latency_seconds=2, threshold=0.9),
    TimeToFirstResponseMetric(max_wait_seconds=3),
    AudioLoopMetric(threshold=1.0),               # zero tolerance for stuck-buffer loops
    EchoMetric(threshold=0.9),                    # returns no score without a stereo recording
    UnexpectedCallEndMetric(),
])
```

Gotchas (verified against the 4.3.7 wheel):
- **`call_recording_path` is deprecated** → use `ConversationalTestCase(audio=Audio(url=...))`.
  The old kwarg/property still works but emits `DeprecationWarning` (fails suites run with
  `-W error`). Setting `audio` also sets `voice=True`. `audio`/`agent_channel` are excluded from
  serialization, so the recording is never uploaded to Confident AI.
- **New `DEEPEVAL_VOICE_EVAL_MODE`** (`deterministic` default | `hybrid`), separate from
  `DEEPEVAL_EVAL_MODE`. In `hybrid`, each event the acoustic detector flags is clipped and sent to an
  `audio_decision_model` (new OpenAI-audio / Hume backends) that dismisses false alarms. Precedence:
  metric `eval_mode=` → env var → deterministic. An invalid `eval_mode=` string raises `ValueError`;
  an invalid env value is silently ignored (= deterministic) — assert the env value in CI if you rely
  on hybrid. `RepromptMetric`, `AgentResponsivenessMetric`, `VoiceReliabilityMetric` are
  hybrid-only (need a decision model); the pure-DSP ones (`AudioClippingMetric`, `AudioLoopMetric`,
  `HeldToneMetric`, `Loudness*`, `PitchConsistency`, timing latency metrics) stay deterministic.
  Keep per-PR gates **deterministic** (free, repeatable); use hybrid for nightly runs on real
  recordings where noise causes false flags.
- `AudioIntegrityMetric` now combines five checks (cut-off, loop, dropout, clipping, silent reply) and
  scores **0 outright** when there are no assistant turns or audio can't be decoded.
- Each metric class now carries `evaluator_info` (summary / use_when / avoid_when / score_meaning) —
  `print(ResponseLatencyMetric.evaluator_info.score_meaning)` is the quickest way to read what a
  threshold means.

Sources: https://pypi.org/project/deepeval/4.3.7/ (wheel diff vs 4.3.6:
`deepeval/metrics/voice/__init__.py`, `deepeval/config/voice_eval_mode.py`,
`deepeval/test_case/conversational_test_case.py`), https://deepeval.com/docs/metrics-voice-reliability

## AgentJudge — Agent-as-a-Judge (v4.3.7, December 2026)

`AgentJudge` takes a plain-language prompt ("is retrieval good enough?") and runs a small tool-using
agent loop: it reads the test case, searches DeepEval's evaluator catalog (the new
`deepeval.semantic_layer` built from each metric's `evaluator_info`), runs the evaluators it picks,
then returns a 0–1 verdict. One class handles single-turn `LLMTestCase`, traced agent runs
(`requires_trace=True`) and `ConversationalTestCase`. Not exported from `deepeval.metrics`:

```python
from deepeval.metrics.agent_judge import AgentJudge

judge = AgentJudge(
    name="Retrieval sufficiency",
    prompt="Evaluate whether the retrieved context was enough to answer correctly.",
    model="gpt-4.1",       # each step = one structured-output call; any DeepEvalBaseLLM works
    max_steps=10,          # last step is forced to a verdict
    threshold=0.7,
)
assert_test(test_case, [judge])
print(judge.verbose_logs)  # the judge's thoughts, tool calls and sub-evaluator results
```

When to use / not (from its own `evaluator_info`):
- ✅ Exploratory evals, triaging a new failure mode, or long traces where you can state *what* to
  check but not *which* metric — then read `verbose_logs` and **promote the evaluators it chose to
  explicit metrics** in the suite.
- ❌ Not a CI gate when you already know the metric (faithfulness, task_completion): it's an LLM
  agent choosing its own checks per run, so it costs up to `max_steps` judge calls *plus* the
  sub-evaluators' calls and is **less repeatable** than a fixed metric. For exact criteria use
  `GEval` / `ConversationalGEval`. If you do gate on it, mark the test case `flaky=True` and run
  multi-trial (see `skills/agent-eval-multi-trial`).

Source: https://pypi.org/project/deepeval/4.3.7/ (`deepeval/metrics/agent_judge/agent_judge.py`)

## Arena Evaluation (`ArenaGEval`) — Pairwise Prompt/Model Comparison

Standard metrics score one output in isolation. `ArenaGEval` instead picks a **winner** between
two or more candidate outputs for the same input — use it when regression-testing a prompt
rewrite, a model swap, or a fine-tune against the current production version, not just checking
whether the new version clears a fixed threshold.

```python
from deepeval.test_case import ArenaTestCase, LLMTestCase
from deepeval.metrics import ArenaGEval
from deepeval.test_case import LLMTestCaseParams

arena_case = ArenaTestCase(
    contestants={
        "prompt_v1_prod": LLMTestCase(
            input="How do I reset my password?",
            actual_output=prompt_v1("How do I reset my password?"),
        ),
        "prompt_v2_candidate": LLMTestCase(
            input="How do I reset my password?",
            actual_output=prompt_v2("How do I reset my password?"),
        ),
    },
)

arena_metric = ArenaGEval(
    name="Support Response Quality",
    criteria="The response is accurate, concise, and gives an actionable next step.",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
)

arena_metric.measure(arena_case)
print(arena_metric.winner)  # e.g. "prompt_v2_candidate"
```

`ArenaGEval` first generates evaluation steps via chain-of-thought from `criteria` (same
mechanism as `GEval`), then applies them to each contestant with contestant identity masked
and position randomized — this blinding prevents both self-preference and position bias from
skewing the winner. Run across a batch of `ArenaTestCase`s and tally wins per contestant to
decide whether a prompt/model candidate is a net improvement before rolling it out. Distinct
from `llm-judge-bias` (single-output scoring calibration) and the threshold-based metrics above
(pass/fail against a fixed bar, not head-to-head comparison).

## TypeScript SDK

DeepEval ships a TypeScript package (`npm install deepeval`, published from the `typescript/`
directory of the same monorepo as the Python package). It runs metrics **locally** — you do not
need a Python step, and you do not need a Confident AI account.

> ⚠️ Do not scope this package from its `typescript/README.md`. That file is stale — it still
> says *"Status: Initial version shipping June 5th"* and *"LLM-as-a-judge metrics… remain in the
> Python package"*, which the shipped source contradicts. Check `typescript/src/` directly.

What's actually in the package:

- **~40 metrics**, mirroring the Python names — `AnswerRelevancyMetric`, `FaithfulnessMetric`,
  `GEval`, `ContextualPrecision/Recall/Relevancy`, `HallucinationMetric`, `BiasMetric`,
  `ToxicityMetric`, `ToolCorrectnessMetric`, `TaskCompletionMetric`, `PIILeakageMetric`,
  `SummarizationMetric`, the `Turn*` conversational set, and the agent metrics.
- **Local judge models** — `OpenAIModel`, `AzureOpenAIModel`, `AnthropicModel`, `GeminiModel`,
  `AmazonBedrockModel`, `DeepSeekModel`, `GrokModel`, `KimiModel`, `OllamaModel`, `LocalModel`,
  `AISDKModel`, plus `OpenRouterModel`/`PortkeyModel` gateways and
  `DeepEvalOpenAICompatibleModel` for any OpenAI-compatible endpoint.
- **`evaluate()` / `compare()`**, dataset push/pull, prompts, tracing, and integrations for
  Vitest, LangChain/LangGraph, Mastra, OpenAI Agents, and AI SDK.

The CI quality gate — the TypeScript analogue of pytest's `assert_test()` — is the **Vitest**
integration, which registers a `toPass` matcher:

```typescript
import "deepeval/integrations/vitest";      // registers expect().toPass()
import { LLMTestCase, AnswerRelevancyMetric } from "deepeval";
import { test, expect } from "vitest";

test("answer stays relevant", async () => {
  const testCase = new LLMTestCase({
    input: "What is our refund window?",
    actualOutput: await myApp.ask("What is our refund window?"),
  });
  // Fails the Vitest run when the metric falls under threshold — same gate semantics
  // as assert_test() under pytest.
  await expect(testCase).toPass([new AnswerRelevancyMetric({ threshold: 0.8 })]);
});
```

Dataset sync works the same as Python, with `CONFIDENT_API_KEY` authenticating in place of the
`deepeval login` flow:

```typescript
import { EvaluationDataset } from "deepeval";

const dataset = new EvaluationDataset();
await dataset.pull({ alias: "production-goldens", autoConvertGoldensToTestCases: true });
// ...run the app under test against dataset.testCases...
await dataset.push({ alias: "production-goldens", finalized: true });
```

**Choosing Python vs TypeScript:** default to Python — it's still the more complete
implementation and where new capabilities land first. Two concrete gaps to plan around: the
`flaky` flag documented above is **Python-only** (no `flaky` field on the TypeScript
`BaseMetric` or `LLMTestCase`), and there is no TypeScript equivalent of DeepTeam red-teaming.
Pick TypeScript when keeping evals in the same language and test runner as the app under test is
worth more than those features. The package is still pre-1.0 (`0.1.x`), so pin the version and
re-check the exported surface on upgrade rather than assuming API stability.

## Classifiers — Categorical Judges (v4.3.5, November 2026)

A **classifier** assigns a *label* (not a 0–1 score) to a single- or multi-turn test case: topic,
use case, refusal, resolution, escalation, etc. Use it to slice a test run ("which intents fail
most?") and, when you declare an expected label, to gate on routing/refusal behaviour. Built-ins
include `RefusalClassifier`, `ResolutionClassifier`, `EscalationClassifier`,
`ScopeAdherenceClassifier`, `ToneAdherenceClassifier`, `PromptInjectionClassifier`,
`RequiredDisclosureClassifier`, `ResponseLanguageClassifier`; the generic `Classifier` takes your
own labels. A label the judge invents that you didn't declare is recorded as an error, not mapped
to the nearest label.

```python
from deepeval import evaluate
from deepeval.classifiers import Classifier, Label, TopicClassifier, ReviewConfig, LabelDiscoveryConfig
from deepeval.test_case import LLMTestCase

intent = Classifier(
    name="intent",
    labels=[Label(name="billing", description="Invoices, charges, refunds"),
            Label(name="tech_support", description="Device or connection problems")],
    allow_none=True,
    review_config=ReviewConfig(min_confidence=0.6),   # second judge pass scores each label
)
case = LLMTestCase(input="Why was I charged twice?", actual_output="...",
                   expected_labels={"intent": "billing"})  # only named classifiers produce pass/fail
result = evaluate(test_cases=[case], classifiers=[intent])  # metrics= is optional
for c in result.test_results[0].classifications:
    print(c.name, c.label, c.success, c.confidence, [e.quote for e in c.evidence])
```

**New in 4.3.5** (verified by diffing the 4.3.4 vs 4.3.5 wheels; no GitHub release notes yet):

- **`TopicClassifier`, `UseCaseClassifier`, `IssueClassifier`** — new built-ins. Topic = what the
  interaction is mainly about; UseCase = what the user was trying to get done; Issue = every
  problem the agent caused, each with cited evidence, reviewed for "real, uninstructed harm".
  They default `labels=()`, `EvidenceConfig()` and `ReviewConfig()` on, and run in `llm` mode only.
- **`multi_label=True`** — a classifier may return several labels; `expected_labels` then takes a
  list and passes only on the **exact** label set.
- **`evidence_config=EvidenceConfig(max_items=3, max_quote_chars=300)`** — each `Classification`
  carries `evidence` quotes (field, turn/span index). Labels that rest only on the framework's own
  `[truncated]` marker are caught — raise `max_content_chars` if long transcripts get clipped.
- **`review_config=ReviewConfig(min_confidence=0.6)`** — a review pass scores each label; labels
  below the threshold **or whose review was unreadable are dropped**, and the kept labels are sorted
  by confidence (top one becomes `classifier.label`). A case can therefore come back `label=None`
  even though the first pass picked something — check `confidence` before blaming the app.
- **`label_discovery_config=LabelDiscoveryConfig(candidate_labels=[...], similarity_threshold=0.92,
  top_k=15, max_new_labels=None)`** — with empty `labels`, the judge proposes new labels, which are
  merged into a shared pool by embedding similarity (needs an embedding model + numpy). Use it for
  exploratory taxonomy building on production logs; **cap `max_new_labels`** and freeze the result
  into explicit `labels=` before using the classifier as a CI gate — a discovered taxonomy changes
  run to run.
- **`agent_profile=AgentProfile(description=..., trace_description=...)`** — tells the judge what
  the agent is for, so in-scope steps aren't mislabeled as issues/topics.
- **Gotchas:** `multi_label`, evidence, review and discovery raise `ValueError` under the
  `system_one` eval mode (LLM judge required). `Classification` results are **local-only** — they
  are never uploaded to Confident AI with the test run, so persist them yourself if you trend them.

QA practice: treat a classifier like any judge — build a small hand-labelled set, measure agreement
before gating, and when you change the judge model compare the label *distribution* against a
baseline run (a shift can be a fix, not a regression).

## Controlling the Judge Model (Cost vs Accuracy)

DeepEval defaults to GPT-4o as judge. Swap models to balance cost and accuracy:

```python
from deepeval.models import GPTModel

# Per-PR (fast & cheap): smaller judge model
fast_metric = FaithfulnessMetric(
    threshold=0.8,
    model=GPTModel(model="gpt-4o-mini"),
)

# Release gate (accurate): best available judge
release_metric = FaithfulnessMetric(
    threshold=0.85,
    model=GPTModel(model="gpt-4o"),
)
```

Strategy: use a lightweight judge for per-PR speed checks; use the strongest judge for release-gate evals where accuracy matters most.

### Jev / System One Eval Modes (v4.2.6, September 2026 — opt-in, experimental)

The narrow v4.2.4 "route the decision step to Jev" hook (previous paragraph, now superseded) was
generalized in **v4.2.6** into a three-way **eval mode** wired into nearly every built-in metric
(`FaithfulnessMetric`, `AnswerRelevancyMetric`, all the contextual/turn/conversational metrics,
`ToolCorrectnessMetric`, `ToolUseMetric`, `TaskCompletionMetric`, the MCP metrics, the classifiers,
etc. — grep `_system_one_eval_spec` in a checkout to see the full list; `DAGMetric` and a user's own
`BaseMetric` subclass are the exceptions, see below):

- **`llm`** (default) — the LLM runs the whole chain, unchanged from today.
- **`hybrid`** — the LLM still extracts/writes the reason, but Jev answers the decision points a
  metric wires for it; if a Jev call fails at runtime (rate limit, context limit, network) that one
  decision quietly falls back to the LLM.
- **`system_one`** — Jev decides the *entire* metric in one request over the raw test case (no LLM
  built or called at all), and there is **no fallback**: a Jev error or context overflow surfaces
  directly, telling you to switch back to `llm`. `metric.reason` becomes deterministic text listing
  each question and Jev's answer (not LLM prose), and `metric.confidence` reports how decisive the
  least-certain answer was.

Set it per metric, or globally:

```python
FaithfulnessMetric(threshold=0.8, eval_mode="hybrid")       # per-metric override, wins outright
```

```bash
deepeval set-eval-mode system_one   # or: hybrid | llm — writes DEEPEVAL_EVAL_MODE
deepeval set-typesafe --model=jev   # still required: this only sets TYPESAFE_API_KEY etc.
```

or the `DEEPEVAL_EVAL_MODE` env var directly (`llm` / `hybrid` / `system_one`). Precedence: the
metric's own `eval_mode=` argument, then the setting, then `llm`. A metric with no `system_one`
wiring (DAG, a custom subclass) silently runs as `hybrid` under `system_one` mode, since it still
needs the LLM for its own task nodes.

Practical notes: `system_one` mode now pre-checks the request against Jev's context window
(`SystemOneContextLimitError`) instead of letting an oversized test case surface as an opaque
400/422 — the fix on overflow is to shrink the state or fall back to `hybrid`/`llm` for that case.
Same cost/latency tradeoffs as before (~100ms/query, $0.042/M input tokens, no output charge) and
still marked experimental — pilot `hybrid` on a non-blocking run before trusting `system_one` on a
release gate, since that mode has zero fallback if Jev errors.

## Sources

- https://pypi.org/project/deepeval/4.3.7/ (granular voice detectors, `DEEPEVAL_VOICE_EVAL_MODE`, `ConversationalTestCase.audio`, `AgentJudge` — wheel diff vs 4.3.6)
- https://deepeval.com/docs/evaluation-unit-testing-in-ci-cd
- https://deepeval.com/guides/guides-regression-testing-in-cicd
- https://deepeval.com/docs/metrics-introduction
- https://deepeval.com/docs/evaluation-multiturn-test-cases
- https://deepeval.com/guides/guides-multi-turn-evaluation-metrics
- https://www.confident-ai.com/blog/multi-turn-llm-evaluation-in-2026
- https://deepeval.com/docs/metrics-arena-g-eval
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/package.json (npm package name; version `0.9.10` at time of writing, up from `0.1.32`)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/src/index.ts (exported API surface — exports `metrics` and `evaluate`)
- https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.2.0/deepeval/metrics/tool_use/tool_use.py
- https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.2.0/deepeval/metrics/goal_accuracy/goal_accuracy.py
- https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.2.0/deepeval/metrics/topic_adherence/topic_adherence.py
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/src/metrics/index.ts and the ~40 metric dirs under `typescript/src/metrics/` — local judge metrics DO exist in TypeScript
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/src/metrics/answer-relevancy/answer-relevancy.ts (imports `DeepEvalBaseLLM`/`initializeModel`/`generateWithSchema` — proof of local judge execution)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/src/models/index.ts (13 judge providers + OpenRouter/Portkey gateways)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/src/integrations/vitest/index.mts and `matchers.mts` (`expect().toPass()` — the `assert_test()` analogue)
- https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.9/deepeval/test_case/llm_test_case.py (`ToolCallType` enum, `ToolCall.type` field, v4.1.9)
- https://github.com/confident-ai/deepeval/releases/tag/python-v4.2.4 (Jev/System One release notes, September 22 2026)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/models/system_one/typesafe_model.py (`TypeSafeModel` constructor, env vars)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/__init__.py (confirmed `PlanQualityMetric`/`PlanAdherenceMetric`/`StepEfficiencyMetric` are real exported metrics, not previously documented in this skill)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/plan_quality/plan_quality.py
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/plan_adherence/plan_adherence.py
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/step_efficiency/step_efficiency.py
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/g_eval/g_eval.py (`initialize_system_one_model()`, `_experimental_system_one_spec`)
- https://github.com/confident-ai/deepeval/pull/3340 (`deepeval set-typesafe`/`unset-typesafe` CLI opt-in)
- PyPI `deepeval` 4.2.5→4.2.6 sdist diff (github.com/api.github.com blocked for this repo in this
  session's sandbox, so verified by downloading both sdists from `files.pythonhosted.org` and
  diffing source directly): `deepeval/config/eval_mode.py` (new — `EvalMode` enum, `resolve_eval_mode`
  precedence rules), `deepeval/metrics/utils/system_one.py` (new — `SystemOneEvalSpec`,
  `run_system_one_eval`, deterministic reason formatting), `deepeval/models/system_one/limits.py`
  (new — `check_context_budget`/`SystemOneContextLimitError`), `deepeval/cli/main.py` diff (new
  `set-eval-mode` command), `deepeval/metrics/faithfulness/faithfulness.py` diff (per-metric
  `eval_mode=` constructor argument, `_system_one_eval_spec` method) — all read verbatim from the
  downloaded package contents, version 4.2.6 released 2026-09-24 per `pypi.org/pypi/deepeval/json`.
- https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.9/deepeval/metrics/tool_correctness/tool_correctness.py (`_get_type_mismatches`, type-aware exact/non-exact/ordering scoring, v4.1.9)
- https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.1.9/deepeval/test_case/utils.py (`classify_tool_call_types`, `process_mcp_servers` classifying both `tools_called` and `expected_tools`)
- https://github.com/confident-ai/deepeval/pull/3062 (PR introducing tool-call type distinction, merged into v4.1.9)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/src/dataset/dataset.ts (push/pull/queue method signatures)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/typescript/README.md — ⚠️ STALE, do not scope the package from it: claims local metrics are Python-only, which `typescript/src/metrics/` contradicts
- https://pypi.org/pypi/deepeval/json (release history — confirms 4.2.0 published 2026-08-24, one release after 4.1.10)
- https://raw.githubusercontent.com/confident-ai/deepeval/python-v4.2.0/deepeval/metrics/bias/bias.py, .../toxicity/toxicity.py, .../hallucination/hallucination.py, .../misuse/misuse.py, .../metrics/utils.py (`warn_score_direction_flipped`), .../metrics/base_metric.py (default `is_successful()` now `score >= threshold`) — v4.2.0 score-direction flip, verified by diffing the official PyPI sdists for 4.1.10 vs 4.2.0
- https://deepeval.com/docs/getting-started-llm-arena
- https://github.com/confident-ai/deepeval/issues/2143
- https://github.com/confident-ai/deepeval
- https://github.com/confident-ai/deepeval/releases (v4.1.3, July 12 2026)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/agent_loop_detection/agent_loop_detection.py
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/tool_permission/tool_permission.py
- https://github.com/confident-ai/deepeval/releases/tag/python-v4.1.4 (July 29 2026, PR #2951)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/test_case/llm_test_case.py
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/base_metric.py
- https://github.com/confident-ai/deepeval/tags (python-v4.1.6 and python-v4.1.7, both Aug 9 2026 — MCP evaluation support)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/mcp_use_metric/mcp_use_metric.py (`MCPUseMetric`)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/mcp/multi_turn_mcp_use_metric.py (`MultiTurnMCPUseMetric`)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/metrics/mcp/mcp_task_completion.py (`MCPTaskCompletionMetric`)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/test_case/mcp.py (`MCPServer`/`MCPToolCall`/`MCPResourceCall`/`MCPPromptCall` field definitions; also `normalize_mcp_servers`/`_from_official_mcp_server`/`get_available_mcp_tool_names`, v4.1.8)
- https://pypi.org/pypi/deepeval/json (confirmed v4.1.8 latest, Aug 12 2026)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/_version.py
- https://github.com/confident-ai/deepeval/compare/v4.1.7...v4.1.8.diff
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/test_case/utils.py (`classify_tool_call_types`/`process_mcp_servers`)
- https://raw.githubusercontent.com/confident-ai/deepeval/main/deepeval/evaluate/evaluate.py (`evaluate()`/`assert_test()` signatures — `mcp_servers` param on `evaluate()` only)
- https://github.com/confident-ai/deepeval/compare/python-v4.1.9...python-v4.1.10.diff (voice metrics package introduced, 32 commits)
- https://pypi.org/project/deepeval/4.3.5/ (4.3.5 wheel, published 2026-11-24 — diffed against 4.3.4: `deepeval/classifiers/`, `classifiers/classifier/config.py`, `test_run/api.py` `Classification`/`Evidence`)
- https://deepeval.com/docs/classifiers-introduction
- https://deepeval.com/docs/classifiers-custom
- https://www.microsoft.com/en-us/research/blog/technical-approach-for-classifying-human-ai-interactions-at-scale/ (baseline label-distribution comparison when changing the judge model)
- https://pypi.org/project/deepeval/4.3.6/ (4.3.6 wheel, published 2026-11-25 — diffed against 4.3.5: `metrics/conversation_tool_correctness/`, `test_case/conversational_test_case.py` `expected_tools` + `ToolCall.turn`)
