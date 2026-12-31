---
name: pairwise-combinatorial-testing
description: Pairwise (all-pairs) combinatorial test design — generate a minimal test set that covers every 2-way interaction between input parameters instead of testing every combination. Use when a feature has 4+ independent input parameters/config flags/dropdowns and exhaustive combination testing would explode the suite size (e.g. browser × OS × role × plan × locale). Triggers on "pairwise testing", "all-pairs testing", "combinatorial test design", "too many test combinations", "config matrix explosion", "PICT", "allpairspy".
---

# Pairwise / Combinatorial Test Design

Most multi-parameter defects are triggered by the interaction of just **two** parameters at a time — empirically 60–95% of interaction bugs. Exhaustive testing of every combination grows multiplicatively (5 params × 5 values each = 3,125 combinations); pairwise testing guarantees every **pair** of values appears in at least one test case, typically cutting the suite by 90%+ while still catching almost all interaction defects.

Not a replacement for full coverage on critical paths — use it as a **coverage optimization strategy** for the combinatorial config space around a flow, then add explicit test cases for payment, auth, and destructive actions regardless of what pairwise selects.

## When to reach for this vs. `behavioral-coverage-matrix`

| Technique | Answers | Skill |
|---|---|---|
| Equivalence Partitioning / BVA | What values to test for **one** field | `behavioral-coverage-matrix` |
| State Transition | What sequences of **actions** to test | `behavioral-coverage-matrix` |
| **Pairwise / combinatorial** | What **combinations** of 3+ independent parameters to test | this skill |

Use pairwise once you've identified the independent parameters (from EP/BVA) and need to combine them efficiently — the two techniques compose, they don't compete.

## Step 1 — Model the parameters

List every independent parameter and its representative values (already partitioned via EP/BVA — 2-5 values per parameter, not every raw value):

```
Browser:      Chrome, Firefox, Safari, Edge
OS:           Windows, macOS, Linux
User role:    Admin, Editor, Viewer
Plan:         Free, Pro, Enterprise
Locale:       en-US, vi-VN, ja-JP
```

Exhaustive = 4×3×3×3×3 = 324 combinations. PICT covers every pair in 15-16 rows.

## Step 2 — Generate pairs with a tool (don't hand-craft)

Manual pairwise generation is error-prone past 3-4 parameters. Use a dedicated tool.

### PICT (Microsoft, cross-platform CLI, free)

```
# model.txt
Browser:   Chrome, Firefox, Safari, Edge
OS:        Windows, macOS, Linux
Role:      Admin, Editor, Viewer
Plan:      Free, Pro, Enterprise
Locale:    en-US, vi-VN, ja-JP
```

```bash
pict model.txt                  # order:2 (pairwise) by default
pict model.txt /o:3              # 3-way coverage instead of pairwise
pict model.txt /r:42             # deterministic random seed for reproducible output
pict model.txt /e:seedrows.txt   # start from specific rows (tab-separated, same header as PICT output)
```

Save the output as a tab-separated file and commit it: `pict model.txt > pairwise.tsv`. (`/f:json` and
`/b:N` exist on PICT's `main` branch but not in v3.7.4, which exits 3 with `Unknown option`.)

Constraints — exclude combinations that can't occur in the real system:

```
IF [OS] = "Linux" THEN [Browser] <> "Safari";
IF [Plan] = "Free" THEN [Role] <> "Admin";
```

Sub-models for a subset of parameters that need higher-order coverage than the rest:

```
{ Browser, OS, Role } @ 3
```

- The order cannot exceed the number of parameters listed: `{ Browser, OS } @ 3` exits 4.
- A sub-model can cost a lot: this one takes the example from 15 rows to 108, because its 36 triples are
  each paired with every value of the other parameters. Compare the size with a plain `/o:3` (about 50 rows).

**PICT exits 0 on these mistakes, so check for them in CI:**

| Mistake | What PICT does |
|---|---|
| Seed row breaks a constraint | Drops the whole row with **no warning** |
| Seed row has a value not in the model (`Opera`) | Warns on stderr, fills in a different value |
| Typo in a constraint value (`"Linx"`) | Warns on stderr; impossible rows are generated |
| Typo in a constraint parameter (`[Brwser]`) | Warns on stderr, skips the constraint |

```bash
pict model.txt /e:seedrows.txt > pairwise.tsv 2> pict.err || { cat pict.err; exit 1; }
if grep -q Warning pict.err; then cat pict.err; exit 1; fi
# then check that every must-have seed row is really in pairwise.tsv: a dropped row gives no warning
```

### Negative values

Prefix invalid values with `~`. PICT never puts two invalid values in one row, so one rejected input
cannot hide another:

```
Quantity: 1, 2, ~-1
Coupon:   valid, none, ~expired
```

The `~` stays in the output. Strip it before use, and expect an error for that row.

### allpairspy (Python, when you want pairs generated in-process)

```python
from allpairspy import AllPairs

parameters = [
    ["Chrome", "Firefox", "Safari", "Edge"],   # Browser
    ["Windows", "macOS", "Linux"],              # OS
    ["Admin", "Editor", "Viewer"],              # Role
    ["Free", "Pro", "Enterprise"],              # Plan
]

def is_valid(row):
    # row is a partial combination in parameter order; reject impossible states
    if len(row) >= 2 and row[1] == "Linux" and row[0] == "Safari":
        return False
    return True

for i, combo in enumerate(AllPairs(parameters, filter_func=is_valid)):
    print(f"{i:2d}: {combo}")
```

`filter_func` is checked incrementally as each parameter is added — encode the same "impossible in production" rules here that you'd put in PICT's `IF/THEN` constraints.

> ⚠️ **allpairspy + `filter_func` can silently drop *unrelated* pairs.** The greedy generator rejects
> partial rows that fail the filter and does **not** backfill, so a pair with nothing to do with your
> constraint can end up uncovered. Verified example: the model above with the Safari+Linux filter drops
> the `Chrome`+`Pro` pair — 2-way coverage is no longer guaranteed. **After generating with a filter,
> always assert full coverage (snippet below), or use PICT instead** — PICT applies `IF/THEN` constraints
> without losing all-pairs coverage. Unconstrained allpairspy *does* give full 2-way coverage.

```python
# Coverage guard: run after any generation, PICT included
from itertools import combinations, product


def assert_pairwise_coverage(rows, params, is_valid):
    """rows: list of value lists; params: list of value lists, same column order."""
    bad = [r for r in rows if not is_valid(r)]
    assert not bad, f"rows that break a constraint: {bad}"
    valid = [r for r in product(*params) if is_valid(r)]
    missing = []
    for a, b in combinations(range(len(params)), 2):
        needed = {(r[a], r[b]) for r in valid}
        missing += sorted(needed - {(r[a], r[b]) for r in rows})
    assert not missing, f"pairs never tested: {missing}"

# is_valid gets a COMPLETE row here. Write it separately from the PICT constraints, so a typo there is caught.
```

The guard works out which pairs are possible from `is_valid`, so there is no list of excluded pairs to
maintain. It enumerates the full product: fine for thousands of combinations, slow for millions.

## Step 3 — Turn generated rows into test cases

Each output row = one test case. Read the committed file instead of copying rows by hand.

⚠️ **A `browser` column does nothing by itself.** The browser comes from the Playwright project, so a loop
that only puts `row.browser` in the test title runs the "webkit" row in Chromium and passes.
`test.use({ browserName })` inside a `describe` is an error. Bind each row to its project instead:

```typescript
// model values must be Playwright names: Browser: chromium, firefox, webkit
import { test } from '@playwright/test';
import { readFileSync } from 'node:fs';
import { join } from 'node:path';

const [header, ...lines] = readFileSync(join(__dirname, 'pairwise.tsv'), 'utf8').trim().split(/\r?\n/);
const keys = header.split('\t');
const rows = lines.map(l => Object.fromEntries(l.split('\t').map((v, i) => [keys[i], v])));
if (rows.length === 0) throw new Error('pairwise.tsv has no rows');

for (const row of rows) {
  test.describe(`${row.Browser}/${row.OS}/${row.Role}/${row.Plan}/${row.Locale}`, () => {
    test.skip(({ browserName }) => browserName !== row.Browser, 'row belongs to another browser project');
    test.use({ locale: row.Locale });
    test('checkout renders', async ({ page }) => {
      // seed row.Role + row.Plan via API, then assert the checkout flow for this combination
    });
  });
}
```

- A row whose browser has no project is **skipped everywhere and the run stays green**. Check that every
  value in the `Browser` column has a project in `playwright.config.ts`.
- The same applies to every column: apply it (`locale` via `test.use`, role and plan via seeding) or remove
  it from the model. `OS` is a CI runner choice; Playwright cannot switch it. Use a separate job per OS that
  runs only its own rows.

## Step 4 — Layer critical-path cases back in

Pairwise selection can skip a specific combination that matters for business or security reasons (e.g. Enterprise+Admin+Safari might not be selected). After generating pairs, explicitly re-add:

- The exact combination(s) support tickets are filed against
- Payment / auth / destructive-action flows on their own dedicated matrix, not left to chance pairwise selection
- If you force rows with PICT's `/e:`, confirm they are in the output (a row that breaks a constraint vanishes silently)
- Any combination excluded by a constraint you're not 100% sure is correct — verify the constraint against the real system before trusting the reduced set

## Anti-patterns

```
❌ Hand-picking "representative" combinations by eye — misses non-obvious pairs, not reproducible.
❌ Treating pairwise output as exhaustive — it guarantees 2-way coverage only, not 3-way+ interaction bugs.
❌ Feeding un-partitioned raw values (every possible string) into the tool — partition with EP/BVA first,
   pairwise multiplies whatever parameter/value counts you give it.
❌ Skipping constraints — an unconstrained model generates "impossible in production" test cases
   (e.g. Free plan + Admin role, if that combination can't exist) and wastes CI time asserting on unreachable states.
❌ Trusting allpairspy's all-pairs guarantee when filter_func is set — the greedy filter can drop
   unrelated pairs. Assert coverage with the guard snippet after filtered runs, or switch to PICT.
```

## Sources
- [Pairwise Testing: Complete Guide to Combinatorial Test Case Design](https://mastersoftwaretesting.com/testing-fundamentals/types-of-testing/specialized-testing/pairwise-testing)
- [PICT model/constraint/sub-model documentation](https://raw.githubusercontent.com/microsoft/pict/main/doc/pict.md)
- [allpairspy README (parameters, OrderedDict, filter_func)](https://github.com/thombashi/allpairspy)
- [Understanding Pairwise and Combinatorial Testing](https://insightsbyricktechblog.wordpress.com/2025/03/13/understanding-pairwise-and-combinatorial-testing-a-simple-guide/)
- [PICT v3.7.4 source](https://github.com/microsoft/pict/tree/v3.7.4) — built and run, along with `main`; allpairspy 2.5.1 and Playwright 1.66.1 (Chromium only) also run
