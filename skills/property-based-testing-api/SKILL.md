---
name: property-based-testing-api
description: |
  Property-based testing for APIs using fast-check (JS/TS) or Hypothesis (Python):
  auto-generates hundreds of inputs from invariant rules instead of hand-crafted examples,
  then shrinks failures to the minimal reproducing case. Use when testing API contracts during
  migration/refactor, finding edge cases in data transformations, or validating invariants
  (idempotency, schema compliance, referential integrity). Triggers on: "property-based testing",
  "fast-check", "hypothesis testing", "invariant testing", "fuzz API", "generative testing",
  "shrinking test case", "API contract testing", "fast-check 5", "fast-check v5 migration",
  "asyncProperty deprecated", "fc.assert not awaited", "schemathesis", "OpenAPI fuzzing",
  "function_scoped_fixture health check", "API failure baseline".
---

# Property-Based Testing for APIs

Property-based testing (PBT) defines **invariants** — rules that must always hold — and lets
the framework auto-generate hundreds of random inputs to find violations. When a failure occurs,
the framework **shrinks** the input to the simplest reproducing case automatically.

35–50% higher edge-case defect detection vs. example-based tests alone (IEEE Software).

## Core API Invariants to Catalogue

Before writing tests, enumerate your invariants:

| Category | Example invariant |
|---|---|
| **Idempotency** | `GET /resource/:id` called twice returns identical bodies |
| **Schema compliance** | Every response conforms to the OpenAPI schema |
| **Referential integrity** | `id` in response body can always be looked up via `GET /:id` |
| **Ordering** | `?sort=asc` list items always non-decreasing |
| **Error handling** | Invalid inputs always return 4xx, never 5xx |
| **Round-trip** | Serialize → deserialize → serialize produces the same output |

## fast-check (JavaScript / TypeScript)

```bash
npm install --save-dev fast-check
```

### Schema-Aware Input Generator

```typescript
import * as fc from 'fast-check'; // v5 removed the default import; this form works on v4 and v5
import { createUser, getUser } from './api';

// Arbitraries (generators)
const userArb = fc.record({
  name:  fc.string({ minLength: 1, maxLength: 100 }),
  email: fc.emailAddress(),
  age:   fc.integer({ min: 0, max: 130 }),
});

// Property: create → fetch round-trip
test('created user is always retrievable', async () => {
  await fc.assert(
    fc.asyncProperty(userArb, async (user) => {
      const created = await createUser(user);
      const fetched = await getUser(created.id);
      expect(fetched.email).toBe(user.email);
    }),
    { numRuns: 200 }
  );
});
```

### Idempotency Property

```typescript
test('GET is idempotent', async () => {
  await fc.assert(
    fc.asyncProperty(fc.uuid(), async (id) => {
      const r1 = await getUser(id).catch(() => null);
      const r2 = await getUser(id).catch(() => null);
      expect(r1).toEqual(r2);
    }),
    { numRuns: 100 }
  );
});
```

### Error Handling Property

```typescript
const invalidEmailArb = fc.string().filter(s => !s.includes('@'));

test('invalid email always returns 400', async () => {
  await fc.assert(
    fc.asyncProperty(invalidEmailArb, async (badEmail) => {
      const res = await createUser({ name: 'Test', email: badEmail, age: 25 });
      expect(res.status).toBe(400);
    }),
    { numRuns: 150 }
  );
});
```

### Shrinking (Automatic)

When fast-check finds a failure, it automatically reduces the input to the smallest
example that still fails:

```
Property failed after 45 tests
Counterexample: [{ name: 'a', email: 'b@c', age: 0 }]  ← shrunk from a 97-char name
```

No manual bisection — the minimal case is reported directly.

### fast-check 5 (5.0.0 on 2026-12-16, 5.0.1 on 2026-12-17)

`npm install fast-check` now installs v5. **Biggest risk: `fc.assert` always returns a Promise, even for a
synchronous predicate.** A v4 sync test that never awaited it no longer fails at that line, so a broken
invariant can go unnoticed or show up only as an unhandled rejection.

```typescript
// v4 style: on v5 the test function returns before the result is known
test('sorted', () => { fc.assert(fc.property(arb, (xs) => isSorted(sort(xs)))); });

// v5: always await (also harmless on v4)
test('sorted', async () => { await fc.assert(fc.property(arb, (xs) => isSorted(sort(xs)))); });
```

After upgrading, search for every `fc.assert(` without `await` or `return`, enable
`@typescript-eslint/no-floating-promises`, and break one invariant on purpose to confirm the suite goes red.

| v4 | v5 |
|---|---|
| `import fc from 'fast-check'` | `import * as fc from 'fast-check'` (no default export) |
| CommonJS bundle | ESM only |
| `fc.property` (sync) / `fc.asyncProperty` (async) | `fc.property` for both; `asyncProperty` still works as a deprecated alias |
| `{ timeout: 1000 }` | `{ plugins: [fc.timeout(1000)] }` |
| `{ interruptAfterTimeLimit: 5000 }` | `{ plugins: [fc.interruptAfterTimeLimit(5000)] }` |
| `fc.property(...).beforeEach(fn)` / `.afterEach(fn)` | `{ plugins: [fc.beforeEach(fn), fc.afterEach(fn)] }` |
| `fc.check(...)`, `reporter` / `asyncReporter` params | removed; use a plugin's `onAllRunsComplete` |
| `fc.sample`, `fc.statistics` | asynchronous, so await them |
| `fc.infiniteStream` | `fc.iterator` |

- **Interrupted runs pass by default.** `fc.interruptAfterTimeLimit(ms)` counts a run cut short before any
  failure as a success, even below `numRuns`. Pass `{ failOnInterrupt: true }` when the run count matters.
- `fc.timeout(ms)` fails a slow predicate but cannot stop it, so in-flight API calls keep running.
- Requires Node.js >= 22.12.0; the README lists TypeScript >= 5.8. Not ready? Pin `fast-check@4`. The plugin
  forms of `timeout` and `interruptAfterTimeLimit` exist since 4.10.0, so you can migrate those first.

## Hypothesis (Python)

```bash
pip install hypothesis pytest
```

```python
from hypothesis import given, settings, strategies as st
from fastapi.testclient import TestClient   # or your own HTTP client
import pytest
from app import app

@pytest.fixture(scope="module")   # a default (function-scoped) fixture fails with FailedHealthCheck
def client():
    with TestClient(app) as c:
        yield c

@given(
    name=st.text(min_size=1, max_size=100),
    age=st.integers(min_value=0, max_value=130),
)
@settings(max_examples=200, deadline=None)   # the default 200 ms deadline is flaky over HTTP
def test_create_user_round_trip(client, name, age):
    resp = client.post('/users', json={'name': name, 'age': age})
    assert resp.status_code == 201
    user_id = resp.json()['id']

    fetch = client.get(f'/users/{user_id}')
    assert fetch.status_code == 200
    assert fetch.json()['name'] == name
```

Hypothesis maintains a **database of found failures** between runs — previously discovered
edge cases are always re-run first.

The fixture is created once, not once per generated input, so data piles up across examples. Do not assert on
totals such as "the list has 1 user"; look up the record the example just created.

## Schemathesis — Fuzz an API From Its OpenAPI Schema

Write no generators: Schemathesis reads the schema (OpenAPI, GraphQL or gRPC), sends valid and invalid requests, and
chains calls such as create → delete → get. Checked on 4.36.5.

```bash
pip install schemathesis
schemathesis run http://localhost:8000/openapi.json -H "Authorization: Bearer $TOKEN" -n 50 --seed 1
schemathesis run /openapi.json --app app:app        # ASGI/WSGI app in-process, no server (4.34+)
schemathesis explain ST301                          # what a failure code means
```

**Run it against a disposable environment only.** It really creates, changes and deletes data.

**A missing or expired token can look like a pass.** When every response was 401, the run printed a warning and exited 0
(with the 401 documented in the schema). Make warnings fail, in `schemathesis.toml`:

```toml
[warnings]
fail-on = true
```

**Adopting it on an API that already fails:** record the current failures, then fail only on new ones.

```bash
schemathesis run "$URL" --baseline st-baseline.json --baseline-update   # once; exits 1, commit the file
schemathesis run "$URL" --baseline st-baseline.json                     # CI; known failures no longer fail the run
```

A baseline hides real bugs, including 500s. Review each entry before committing it, and use `--baseline-prune` after fixes.

Common first findings on a FastAPI app:

| Code | Meaning | Usual action |
|---|---|---|
| ST101 | Server error (5xx) | Fix it |
| ST103 | Status code not in the schema (e.g. 400 for a malformed body) | Document it |
| ST201 | Invalid data accepted, e.g. `false` for an integer | Use strict types, or disable the check for that operation |
| ST204 | Undeclared method does not return 405 (auth middleware answers 401 first) | Decide, or `--exclude-checks unsupported_method` |
| ST301 | Deleted resource still readable | Fix it, or accept it if the soft delete is intended |

Inside pytest:

```python
import schemathesis
from app import app

schema = schemathesis.openapi.from_asgi("/openapi.json", app)   # or from_url("http://...")

@schema.parametrize()
def test_api(case):
    case.call_and_validate()

TestStateful = schema.as_state_machine().TestCase               # the create → delete → get chains
```

It checks the API against its schema, not your business rules. Keep the hand-written properties above for those.

## Migration Playbook (adding PBT to existing API tests)

1. **Identify the 3–5 highest-value invariants** — idempotency and schema compliance are
   usually the first wins.
2. **Start with 50 runs** (`numRuns: 50`) to confirm the setup works, then raise to 200+.
3. **Use `fc.oneof` for realistic mixed inputs** — don't generate purely random garbage;
   blend valid and near-invalid inputs.
4. **Seed for reproducibility**: `fc.assert(..., { seed: 42 })` — useful in CI to replay
   the same suite.
5. **Integrate gradually** — one property test per endpoint; don't replace example tests.

## Integration with Vitest / Jest

fast-check works with both:

```typescript
// vitest.config.ts — no special config needed; fast-check is plain async
import { defineConfig } from 'vitest/config';
export default defineConfig({ test: { globals: true } });
```

```bash
npx vitest run                  # runs PBT alongside regular tests
npx vitest run --reporter=verbose  # see shrunk counterexamples in output
```

## When to Prefer PBT Over Example Tests

| Situation | Prefer |
|---|---|
| Well-known input/output pair | Example test |
| "Should work for ALL valid inputs" | Property test |
| API migration / schema change | Property test (regression invariants) |
| Edge cases are hard to enumerate | Property test |
| Debugging a specific bug | Example test (document the fix) |

## Sources

- https://www.sachith.co.uk/property%E2%80%91based-testing-for-apis-migration-playbook-practical-guide-jun-4-2026/
- https://fast-check.dev/docs/introduction/what-is-property-based-testing/
- https://github.com/dubzzz/fast-check
- https://raw.githubusercontent.com/dubzzz/fast-check/main/packages/fast-check/CHANGELOG.md (5.0.0, 5.0.1)
- https://raw.githubusercontent.com/dubzzz/fast-check/v5.0.1/packages/fast-check/src/check/runner/assert.ts
- https://fast-check.dev/docs/migration-guide/from-4.x-to-5.x/ (official guide, linked from the changelog)
- https://hypothesis.readthedocs.io/en/latest/
- https://raw.githubusercontent.com/schemathesis/schemathesis/v4.36.5/CHANGELOG.md
- https://pypi.org/project/schemathesis/4.36.5/ (CLI, baseline, warnings and pytest examples executed on this version against local FastAPI apps)
- https://pypi.org/project/hypothesis/6.179.0/ (the Hypothesis example was executed on this version)
