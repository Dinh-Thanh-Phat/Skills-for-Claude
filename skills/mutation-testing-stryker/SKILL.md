---
name: mutation-testing-stryker
description: >-
  Mutation testing for JavaScript/TypeScript with StrykerJS — validates that tests actually catch
  bugs (not just cover lines). Use when you want to measure test suite quality beyond code
  coverage, find tests that pass but never fail, set up incremental mutation CI for PRs, or use
  an AI agent to kill surviving mutants. Triggers on: "mutation testing", "Stryker", "Stryker 10", "mutation
  score", "surviving mutants", "test quality beyond coverage", "kill mutants", "StrykerJS".
---

# Mutation Testing with StrykerJS

Code coverage tells you which lines run during tests — it does not tell you whether tests would catch a bug. Mutation testing answers the real question: **if I break this code, will the tests fail?**

## How It Works

StrykerJS generates "mutants" — copies of your source with small deliberate changes (flipped conditions, swapped operators, removed statements). Each mutant is run against your test suite:

- **Killed** = tests caught the change ✅
- **Survived** = tests passed despite the broken code ❌ (your tests miss this case)
- **Mutation score** = killed / (killed + survived) × 100%

**Target:** ≥ 80% mutation score. 100% is impractical; 60% indicates major gaps.

---

## Setup

```bash
npm install --save-dev @stryker-mutator/core @stryker-mutator/vitest-runner
# or for Jest:
# npm install --save-dev @stryker-mutator/core @stryker-mutator/jest-runner
```

```json
// stryker.config.json
{
  "testRunner": "vitest",
  "coverageAnalysis": "perTest",
  "mutate": ["src/**/*.ts", "!src/**/*.spec.ts", "!src/**/*.test.ts"],
  "thresholds": {
    "high": 80,
    "low": 60,
    "break": 60
  },
  "reporters": ["html", "clear-text", "progress"],
  "htmlReporter": { "fileName": "reports/mutation/index.html" }
}
```

```bash
npx stryker run
```

---

## Incremental Mode — CI-Friendly

Running full mutation testing on every commit is too slow. Use incremental mode to only mutate **changed files**.

```json
// stryker.config.json — add:
{
  "incremental": true,
  "incrementalFile": "reports/stryker-incremental.json"
}
```

```bash
# PR pipeline: only mutates changed files
npx stryker run --incremental

# Nightly / weekly: full run to prevent drift
npx stryker run --force
```

**How it works:** Stryker diffs your files against `stryker-incremental.json` (the last saved result) and re-runs only the mutations that could be affected. Full report is still generated — you see the complete picture without paying the full cost.

**Commit `stryker-incremental.json` to source control** so each CI run builds on the previous.

### CI Example (GitHub Actions)

```yaml
- name: Run mutation tests (incremental)
  run: npx stryker run --incremental
  if: github.event_name == 'pull_request'

- name: Run full mutation tests (nightly)
  run: npx stryker run --force
  if: github.event_name == 'schedule'
```

---

## Reading the HTML Report

Open `reports/mutation/index.html` after a run. Key sections:

| Column | Meaning |
|--------|---------|
| **Killed** | Mutant caught — test is effective |
| **Survived** | Mutant not caught — test gap found here |
| **No coverage** | Mutant in uncovered code — dead code or missing tests |
| **Timeout** | Mutant caused infinite loop — usually a logic issue |

Click any survived mutant to see the exact code change that slipped through. That diff is your test-writing prompt.

---

## Killing Survivors — AI-Assisted Workflow

When Stryker reports surviving mutants, writing the missing tests is mechanical. Hand it to an AI agent:

```
Prompt to Claude Code:
"Stryker found 8 surviving mutants in src/utils/pricing.ts.
Here is the diff for each one: [paste Stryker HTML output or --json report].
Write a Vitest test for each surviving mutant that kills it.
Add the tests to src/utils/pricing.spec.ts."
```

**Why this works well for AI:** Each surviving mutant is a precise, isolated bug-shaped hole. The fix is always "add an assertion that breaks when [exact change] is applied." No ambiguity, no design decisions — exactly the mechanical work AI handles best.

### Export survivors as JSON for automation

```bash
npx stryker run --reporters json
# writes reports/mutation/mutation.json (default jsonReporter.fileName) — parse survivors programmatically
```

```python
import json

report = json.load(open("reports/mutation/mutation.json"))
survivors = [
    {**mutant, "file": path}
    for path, f in report["files"].items()
    for mutant in f["mutants"]
    if mutant["status"] == "Survived"
]
for s in survivors[:10]:
    print(f"{s['file']}:{s['location']['start']['line']}: {s['mutatorName']} — {s['replacement']}")
```

---

## Common Mutator Categories

| Mutator | Example change | What it tests |
|---------|---------------|---------------|
| `ArithmeticOperator` | `+` → `-` | Calculation correctness |
| `EqualityOperator` | `===` → `!==` | Boundary conditions |
| `LogicalOperator` | `&&` → `\|\|` | Condition logic |
| `ConditionalExpression` | `a > b` → `true` | Branch coverage |
| `StringLiteral` | `"active"` → `""` | String comparisons |
| `BlockStatement` | removes `{...}` body | Side-effect assertions |
| `OptionalChaining` | `a?.b` → `a.b` | Null-safety handling |
| `CallExpression` (10.0+) | `save(x);` → `;`, or a call used as a value → `void 0`; also drops `throw new ...` | Side effects and thrown errors are asserted |
| `BitwiseOperator` (10.2+) | `&` ↔ `\|`, `<<` ↔ `>>` | Flag and mask logic |

Focus first on survived `EqualityOperator` and `ConditionalExpression` mutants — these reveal missing boundary and branch tests.

---

## Thresholds in CI

```json
"thresholds": {
  "high": 80,   // green badge
  "low": 60,    // yellow badge — warning
  "break": 55   // CI fails if score drops below this
}
```

Start `break` at 55% and tighten by 5% each sprint. Don't jump straight to 80% break — you'll block CI before the team can catch up.

### Upgrading to Stryker 10: re-baseline before gating

Stryker 10.0.0 (2026-08-14) added the `CallExpression` mutator and 10.2.0 (2026-12-18) added `BitwiseOperator`.
New mutators create new mutants, so **the score can move with no change to your code or tests**.

1. Run `npx stryker run --incremental --force` once on the new version to rebuild the incremental file.
2. Reset `break` from that result. Do not compare scores across the upgrade.
3. Triage survived `CallExpression` mutants: a removed call that no test notices is an unasserted side effect.
   Log-only calls are usually noise. To phase the mutator in, use `"mutator": { "excludedMutations": ["CallExpression"] }`.

Also: Node.js 22+ is required (20 was dropped). An interrupted run now saves its partial results to the incremental
file, so the next `--incremental` run resumes from there. 10.2.0 supports TypeScript 7 tsconfig preprocessing and
standard decorators (`mutator.legacyDecorators` defaults to `true`).

---

## Relationship to Coverage

| Metric | What it measures | Limitation |
|--------|-----------------|-----------|
| Line/branch coverage | Code was *executed* | Doesn't verify assertions |
| Mutation score | Tests actually *detect bugs* | Slower to run |

Use both: high coverage + low mutation score = tests run the code but don't assert anything meaningful.

---

## Oracle Gap — Where to Strengthen Assertions First

**Oracle gap** = code coverage − mutation score for a file or function (Jain, Kalburgi, Le Goues, Groce, ISSRE 2023). It measures how much code tests *execute* without any assertion that depends on it. This makes it a better ranking key than either metric alone:

- Sorting by **coverage** never surfaces weak assertions, because those files already look green.
- Sorting by **mutation score** mostly lists poorly covered, often unimportant code. Those mutants are `NoCoverage`, and adding a test there is a coverage task, not an oracle task.
- A **large positive gap** means the code runs but its results are not checked. Fix it first.
- A **negative gap** (mutation score higher than coverage) is usually trivial, such as logging or glue code. Ignore it.

Gaps are large in practice. A study of 30 Java classes from 6 OSS projects found oracle gaps of **5–39% of covered statements** (Maton, Kapfhammer, McMinn, ESEM 2025). The statements most often left unchecked were **data loading, loops (iteration), and output/state updates**. When writing assertions for a gap, check the loaded data, the per-iteration effects, and the final output or state.

### Ranking files by gap (Stryker + Istanbul/V8 coverage)

```bash
npx vitest run --coverage --coverage.reporter=json-summary   # writes coverage/coverage-summary.json
npx stryker run --reporters json,html                        # writes reports/mutation/mutation.json
```

```python
import json, os
cov = json.load(open("coverage/coverage-summary.json"))
mut = json.load(open("reports/mutation/mutation.json"))
VALID = {"Killed", "Survived", "NoCoverage", "Timeout"}      # exclude CompileError/RuntimeError/Ignored
rows = []
for path, f in mut["files"].items():
    ms = [m for m in f["mutants"] if m["status"] in VALID]
    if not ms: continue
    score = 100 * sum(m["status"] in ("Killed", "Timeout") for m in ms) / len(ms)
    c = cov.get(os.path.abspath(path)) or cov.get(path)
    if not c: continue
    line_cov = c["lines"]["pct"]
    rows.append((line_cov - score, path, line_cov, score))
for gap, path, lc, ms in sorted(rows, reverse=True)[:15]:
    print(f"gap {gap:5.1f}  cov {lc:5.1f}  mut {ms:5.1f}  {path}")
```

Work from the top of the list. In each file, open the **Survived** mutants. Skip **NoCoverage** mutants, which belong to a different, coverage-focused backlog.

### Pseudo-tested code — fastest signal

Among the three gap-detection approaches compared in the ESEM 2025 study, **pseudo-tested statement/method identification** best located weakly tested code (lowest median mutation score inside its gaps: 0.32, vs 0.76 for dynamic-slice checked coverage and 0.50 for observational slicing). The authors recommend it for quickly finding where to improve fault detection.

- **JS/TS (Stryker):** survived `BlockStatement` mutants (whole function body emptied) are the closest equivalent. When a body can be deleted and every test still passes, that function is pseudo-tested. Triage these before other survivors:
  ```python
  pseudo = [(p, m["location"]["start"]["line"]) for p, f in mut["files"].items()
            for m in f["mutants"] if m["status"] == "Survived" and m["mutatorName"] == "BlockStatement"]
  ```
- **Java:** PIT with the Descartes extreme-mutation engine reports pseudo-tested methods directly.

**Gate idea:** do not set a CI threshold on the gap itself, because it is noisy on small files. Use it as a **ranked report** next to the `break` threshold, and review the top 5 gap files each sprint.

## Sources

- [StrykerJS — GitHub](https://github.com/stryker-mutator/stryker-js)
- [StrykerJS core changelog (10.0.0 to 10.2.0)](https://raw.githubusercontent.com/stryker-mutator/stryker-js/master/packages/core/CHANGELOG.md)
- [StrykerJS instrumenter changelog (new mutators)](https://raw.githubusercontent.com/stryker-mutator/stryker-js/v10.2.0/packages/instrumenter/CHANGELOG.md)
- [Incremental Mode Docs — Stryker Mutator](https://stryker-mutator.io/docs/stryker-js/incremental/)
- [Announcing Incremental Mode — Stryker Blog](https://stryker-mutator.io/blog/announcing-incremental-mode/)
- [How to Configure Mutation Testing with Stryker — OneUptime (Jan 2026)](https://oneuptime.com/blog/post/2026-01-25-mutation-testing-with-stryker/view)
- [AI Test Generation and Code Quality Trends 2026 — LaraCopilot](https://laracopilot.com/blog/ai-test-generation-2026/)
- [Mind the Gap: The Difference Between Coverage and Mutation Score Can Guide Testing Efforts — Jain, Kalburgi, Le Goues, Groce (ISSRE 2023)](https://arxiv.org/abs/2309.02395)
- [Where Tests Fall Short: Empirically Analyzing Oracle Gaps in Covered Code — Maton, Kapfhammer, McMinn (ESEM 2025)](https://conf.researchr.org/details/esem-2025/esem-2025-technical-track/10/Where-Tests-Fall-Short-Empirically-Analyzing-Oracle-Gaps-in-Covered-Code)
