---
name: rag-evaluation-ragas
description: |
  RAG pipeline evaluation using the 4-core RAGAS metrics: faithfulness, answer relevancy, context precision, context recall. Use when testing a RAG chatbot's retrieval quality, diagnosing retrieval vs generation failures, or adding automated RAG quality gates. Triggers on: "RAG evaluation", "RAGAS", "faithfulness metric", "context precision", "context recall", "retrieval quality", "RAG testing", "groundedness", "RAG pipeline quality".
---

# RAG Evaluation with RAGAS

RAG failures masquerade as each other: bad retrieval produces low faithfulness, bad generation produces low relevancy. The 4-core RAGAS metrics split retrieval from generation so you fix the right layer.

## The 4-Core Metrics

```
Retrieval layer  →  Context Precision + Context Recall
Generation layer →  Faithfulness + Answer Relevancy
```

| Metric | What it measures | Diagnoses |
|--------|-----------------|-----------|
| **Context Precision** | Average precision over the ranked chunks: are the relevant ones at the top? | Retriever ranking noise above answers |
| **Context Recall** | Retrieved info / All info needed to answer | Retriever missing docs |
| **Faithfulness** | Grounded claims / All claims in response | Generator hallucinating |
| **Answer Relevancy** | How well response addresses the query (0–1) | Generator going off-topic |

## Quick Failure Diagnosis

```
Faithfulness ✓, Answer Relevancy ✗  → irrelevant chunks; retrieval problem
Context Recall ✗, Faithfulness ✓    → retriever misses docs; generator honest with what it has
Faithfulness ✗, Context Precision ✓ → generator fabricates beyond context
All metrics ✗                        → chunking strategy broken; debug chunk boundaries first
```

Two traps when reading scores (Ragas 0.4.4):

- **Context Precision depends on rank, not only on noise.** One relevant chunk in first place followed by four
  irrelevant ones still scores 1.0. To catch noise, also track the share of relevant chunks.
- **Answer Relevancy is 0 when the judge calls every sample noncommittal.** A correct "I don't have that
  information" therefore scores 0. Keep should-refuse questions in a separate set with a refusal check.

## Setup

```bash
pip install "ragas==0.4.4"          # pin it: the API is mid-migration, legacy parts go in 1.0
export JUDGE_MODEL=<exact judge model id> OPENAI_API_KEY=...
export RAGAS_DO_NOT_TRACK=true      # optional: turns off usage analytics
```

## Evaluate and Gate in CI

```python
# eval_rag.py: exits 1 if any metric is below its gate OR any score is missing
import asyncio, math, os, sys
from statistics import fmean

from openai import AsyncOpenAI
from ragas.embeddings.base import embedding_factory
from ragas.llms import llm_factory
from ragas.metrics.collections import AnswerRelevancy, ContextPrecision, ContextRecall, Faithfulness

client = AsyncOpenAI(timeout=60)
llm = llm_factory(os.environ["JUDGE_MODEL"], client=client)      # pin an exact model version
emb = embedding_factory("openai", model="text-embedding-3-small", client=client, interface="modern")

# metric, the row fields its ascore() accepts, minimum mean score
METRICS = [
    (Faithfulness(llm=llm), ("user_input", "response", "retrieved_contexts"), 0.75),
    (AnswerRelevancy(llm=llm, embeddings=emb), ("user_input", "response"), 0.75),
    (ContextPrecision(llm=llm), ("user_input", "reference", "retrieved_contexts"), 0.65),
    (ContextRecall(llm=llm), ("user_input", "reference", "retrieved_contexts"), 0.70),
]

ROWS = [  # response and retrieved_contexts must come from your real pipeline, not be hand-written
    {
        "user_input": "What is the refund window?",
        "response": "You can return items within 30 days of purchase.",
        "retrieved_contexts": ["Our policy allows refunds within 30 days of purchase."],
        "reference": "30 days from the purchase date.",
    },
]


async def score(metric, fields, row, sem):
    async with sem:
        try:
            value = (await metric.ascore(**{f: row[f] for f in fields})).value
        except Exception as e:  # judge down, empty contexts, invalid judge output
            return None, f"{type(e).__name__}: {e}"
    return (None, "NaN") if math.isnan(value) else (value, None)


async def main() -> int:
    if not ROWS:
        print("FAIL no rows to evaluate")
        return 1
    sem, failed = asyncio.Semaphore(8), False
    for metric, fields, gate in METRICS:
        results = await asyncio.gather(*(score(metric, fields, r, sem) for r in ROWS))
        for row, (value, err) in zip(ROWS, results):
            if err:
                failed = True
                print(f"UNSCORED {metric.name} | {row['user_input']} | {err[:200]}")
        values = [v for v, _ in results if v is not None]
        if not values:
            continue
        mean = fmean(values)
        failed |= mean < gate
        print(f"{'ok  ' if mean >= gate else 'FAIL'} {metric.name}: mean {mean:.2f} (gate {gate}), "
              f"min {min(values):.2f}, scored {len(values)}/{len(ROWS)}")
    return int(failed)


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

The gate checks three things that a plain mean hides:

- **Unscored rows fail the run.** Metrics raise on empty `retrieved_contexts` and return NaN when the judge
  extracts no claims. Dropping those rows would hide the retriever's worst failures.
- **`min` and `scored n/N` are printed** so one very bad row is visible behind a good mean.
- **An empty dataset fails** instead of passing with nothing checked.

Thresholds here are starting points. Calibrate them against human-labelled rows, and re-baseline after changing
the judge model or the Ragas version. `llm_factory` defaults to `max_tokens=1024`; raise it
(`llm_factory(..., max_tokens=4096)`) if long answers or reasoning models give truncated judge output.

### Migrating from `evaluate()`

`evaluate()` and the lowercase metrics from `ragas.metrics` still work in 0.4.4 but are deprecated.

| Old code | On 0.4.4 |
|---|---|
| `result["faithfulness"] < 0.75` | `TypeError`: indexing returns a **list** with one score per row, not the mean |
| `evaluate(...)` while the judge is down | Logs the errors and returns `nan` without raising. `nan < 0.75` is `False`, so a naive gate passes. If you must keep it, set `raise_exceptions=True` |
| `answer_relevancy` with the default embeddings | `nan`: `'OpenAIEmbeddings' object has no attribute 'embed_query'` |
| `from ragas.metrics import faithfulness` | Use `from ragas.metrics.collections import Faithfulness`, pass `llm=`, call `await m.ascore(...)`, read `.value` |
| `question` / `answer` / `contexts` / `ground_truth` | `user_input` / `response` / `retrieved_contexts` / `reference` |

## Production Confusion Matrix

Track retrieval outcomes over live traffic to prioritize where to improve:

```python
def rag_confusion_matrix(evals: list[dict]) -> dict:
    """
    evals: list of {"retrieved_relevant": bool, "answer_correct": bool}
    """
    tp = sum(1 for e in evals if     e["retrieved_relevant"] and     e["answer_correct"])
    fp = sum(1 for e in evals if     e["retrieved_relevant"] and not e["answer_correct"])
    fn = sum(1 for e in evals if not e["retrieved_relevant"] and     e["answer_correct"])
    tn = sum(1 for e in evals if not e["retrieved_relevant"] and not e["answer_correct"])
    precision = tp / (tp + fp) if (tp + fp) else 0
    recall    = tp / (tp + fn) if (tp + fn) else 0
    return {"tp": tp, "fp": fp, "fn": fn, "tn": tn,
            "precision": precision, "recall": recall}
```

High FP (retrieved relevant but answer wrong) → generator not using context well.
High FN (retrieved irrelevant but answer correct) → retriever misses; generator guesses.

## Fixing Low Context Recall — Chunking Fixes

Context Recall drops when answer text is split across chunk boundaries:

```python
# ❌ Fixed-size chunks cut answers at wrong boundaries
chunks = [text[i:i+512] for i in range(0, len(text), 512)]

# ✓ Token-aware chunks that fit the embedding model (pip install langchain-text-splitters sentence-transformers)
from langchain_text_splitters import SentenceTransformersTokenTextSplitter
splitter = SentenceTransformersTokenTextSplitter(chunk_overlap=50, tokens_per_chunk=256)
chunks = splitter.split_text(text)

# ✓ Or increase overlap (quick fix for modest docs)
from langchain_text_splitters import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(chunk_size=512, chunk_overlap=150)
```

## DeepEval Integration (pytest runner)

DeepEval has its own implementations of these metrics and runs them in pytest. Scores are not interchangeable with
Ragas, so calibrate thresholds separately. The two contextual metrics need `expected_output`; without it they raise
`MissingTestCaseParamsError`.

```python
from deepeval.metrics import ContextualPrecisionMetric, ContextualRecallMetric, \
    FaithfulnessMetric, AnswerRelevancyMetric
from deepeval import assert_test
from deepeval.test_case import LLMTestCase

def test_rag_quality():
    assert_test(
        LLMTestCase(
            input="What is the refund window?",
            actual_output="You can return items within 30 days.",
            expected_output="30 days from the purchase date.",
            retrieval_context=["Our policy allows refunds within 30 days of purchase."],
        ),
        [
            ContextualPrecisionMetric(threshold=0.70),
            ContextualRecallMetric(threshold=0.80),
            FaithfulnessMetric(threshold=0.80),
            AnswerRelevancyMetric(threshold=0.70),
        ]
    )
```

## Sources

- [Ragas 0.4.4 on PyPI](https://pypi.org/project/ragas/0.4.4/) (behaviour above checked by running it against a local mock judge)
- [Ragas v0.3 to v0.4 migration guide](https://raw.githubusercontent.com/vibrantlabsai/ragas/main/docs/howtos/migrations/migrate_from_v03_to_v04.md)
- [DeepEval 4.3.7 on PyPI](https://pypi.org/project/deepeval/4.3.7/)
- [RAG Evaluation 2026 — DataVLab](https://datavlab.ai/post/rag-evaluation-methods-metrics-2026-guide)
- [How to Evaluate RAG Pipelines with RAGAS — INVRA](https://www.invra.co/en/rag-evaluation-with-ragas-measuring-faithfulness-context-precision-and-recall-in-production/)
- [RAG Evaluation Metrics & Frameworks 2026 — blog.premai.io](https://blog.premai.io/rag-evaluation-metrics-frameworks-testing-2026/)
- [Chatbot Testing 2026 — Cekura](https://www.cekura.ai/blogs/complete-chatbot-testing-guide-ai-agents)
- [Best RAG Evaluation Tools 2026 — Braintrust](https://www.braintrust.dev/articles/best-rag-evaluation-tools)
