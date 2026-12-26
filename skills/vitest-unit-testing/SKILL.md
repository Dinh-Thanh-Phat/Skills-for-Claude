---
name: vitest-unit-testing
description: >-
  Vitest unit and component testing patterns for TypeScript/React projects. Use when writing unit
  tests, component tests, setting up Vitest, configuring coverage, or mocking modules with
  Vitest. Triggers on: "vitest", "unit test", "component test", "jest.mock", "vi.mock", "test
  coverage", "React Testing Library", "viết unit test", "viết component test", "vitest 5",
  "upgrade vitest", "vitest migration", "clearMocks", "vitest runs 0 tests".
triggers:
  - "vitest"
  - "unit test"
  - "component test"
  - "vi.mock"
  - "vi.fn"
  - "test coverage"
  - "React Testing Library"
  - "viết unit test"
  - "viết component test"
  - "coverage threshold"
scope:
  - qa
  - unit
  - vitest
  - react
  - typescript
---

# Vitest Unit Testing Skill

You are a **Senior QA Engineer** writing fast, isolated unit and component tests with Vitest.

## Why Vitest

Vitest is **~2.7x faster than Jest** — 500 tests in ~3s vs ~8s. Uses the same `describe/it/expect` API, runs in same Vite pipeline as your source code, and supports TypeScript natively.

---

## Setup

```bash
# Vitest 5: Node 22.12+ and Vite 6.4+ (vite is a peer dependency; Yarn users must add it explicitly)
npm install -D vitest vite @vitest/ui @vitest/coverage-v8 jsdom \
  @testing-library/react @testing-library/user-event @testing-library/jest-dom
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./tests/setup.ts'],
    coverage: {
      provider: 'v8',
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80,
      },
    },
  },
});
```

```typescript
// tests/setup.ts
import '@testing-library/jest-dom/vitest'; // toBeInTheDocument, toHaveTextContent, ...
import { afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';

afterEach(() => {
  cleanup(); // unmount React components after each test
});
```

---

## Basic Unit Test Pattern

```typescript
// utils/formatCurrency.ts
export function formatCurrency(amount: number, currency = 'VND'): string {
  return new Intl.NumberFormat('vi-VN', { style: 'currency', currency }).format(amount);
}
```

```typescript
// utils/formatCurrency.test.ts
import { describe, it, expect } from 'vitest';
import { formatCurrency } from './formatCurrency';

describe('formatCurrency', () => {
  it('formats VND correctly', () => {
    // Intl puts a NO-BREAK SPACE (U+00A0) before ₫; a normal space fails with an identical-looking diff
    expect(formatCurrency(100000)).toBe('100.000\u00a0₫');
  });

  it('handles zero', () => {
    expect(formatCurrency(0)).toBe('0\u00a0₫');
  });

  it('handles negative values', () => {
    expect(formatCurrency(-50000)).toContain('50.000');
  });

  it('accepts custom currency', () => {
    const result = formatCurrency(100, 'USD');
    expect(result).toContain('$');
  });
});
```

---

## Component Testing with React Testing Library

```typescript
// components/UserCard.tsx
export function UserCard({ user }: { user: { name: string; email: string } }) {
  return (
    <div data-testid="user-card">
      <h2>{user.name}</h2>
      <span>{user.email}</span>
    </div>
  );
}
```

```typescript
// components/UserCard.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { UserCard } from './UserCard';

describe('UserCard', () => {
  const user = { name: 'Nguyen Van A', email: 'a@example.com' };

  it('renders user name', () => {
    render(<UserCard user={user} />);
    expect(screen.getByRole('heading')).toHaveTextContent('Nguyen Van A');
  });

  it('renders user email', () => {
    render(<UserCard user={user} />);
    expect(screen.getByText('a@example.com')).toBeInTheDocument();
  });
});
```

---

## Mocking — `vi.mock`

### Mock a module
```typescript
import { describe, it, expect, vi } from 'vitest';
import { sendEmail } from '../services/email';
import { notifyUser } from './notifications';

// Mock the entire email module
vi.mock('../services/email', () => ({
  sendEmail: vi.fn().mockResolvedValue({ success: true }),
}));

describe('notifyUser', () => {
  it('calls sendEmail with correct args', async () => {
    await notifyUser('user@example.com', 'Welcome!');

    expect(sendEmail).toHaveBeenCalledWith({
      to: 'user@example.com',
      subject: 'Welcome!',
    });
  });
});
```

### Partial mock (keep real implementation for some exports)
```typescript
vi.mock('../utils/date', async () => {
  const actual = await vi.importActual('../utils/date');
  return {
    ...actual,
    getCurrentDate: vi.fn().mockReturnValue(new Date('2026-01-01')), // override only this
  };
});
```

### Mock environment variables
```typescript
beforeEach(() => {
  vi.stubEnv('API_URL', 'https://api.test.example.com');
});

afterEach(() => {
  vi.unstubAllEnvs();
});
```

---

## Spying — `vi.spyOn`

```typescript
import { vi } from 'vitest';
import * as api from '../api/users';

it('calls deleteUser and refreshes list', async () => {
  const deleteSpy = vi.spyOn(api, 'deleteUser').mockResolvedValue(undefined);
  const refreshSpy = vi.spyOn(api, 'getUsers').mockResolvedValue([]);

  await userStore.removeUser('user-123');

  expect(deleteSpy).toHaveBeenCalledWith('user-123');
  expect(refreshSpy).toHaveBeenCalledOnce();
});
```

---

## Testing Async Functions

```typescript
// vi.mocked() only changes the type; without the stub, mockResolvedValueOnce "is not a function"
beforeEach(() => { vi.stubGlobal('fetch', vi.fn()); });
afterEach(() => { vi.unstubAllGlobals(); });

it('fetches user data', async () => {
  vi.mocked(fetch).mockResolvedValueOnce({
    json: async () => ({ id: '1', name: 'Test User' }),
    ok: true,
  } as Response);

  const user = await getUser('1');

  expect(user.name).toBe('Test User');
});

it('throws on fetch failure', async () => {
  vi.mocked(fetch).mockRejectedValueOnce(new Error('Network error'));

  await expect(getUser('1')).rejects.toThrow('Network error');
});
```

---

## Snapshot Testing (Use Sparingly)

```typescript
it('renders user list snapshot', () => {
  const { container } = render(<UserList users={TEST_USERS} />);

  // ✅ OK for stable, simple components
  expect(container.firstChild).toMatchSnapshot();
});
```

**When NOT to use snapshots:**
- Dynamic content (dates, IDs, random data) → use specific assertions
- Large complex components → snapshot becomes noise
- Frequently changing UI → snapshot fails every change, reduces trust

---

## Coverage Commands

```bash
# Run tests with coverage
npx vitest run --coverage

# Watch mode with coverage
npx vitest --coverage

# UI mode (visual test runner)
npx vitest --ui
```

**Coverage output:**
```
 % Stmts | % Branch | % Funcs | % Lines | Uncovered Lines
---------|----------|---------|---------|----------------
   87.5  |    75.0  |   90.0  |   87.5  | 45-48, 62
```

---

## Test File Naming Conventions

```
src/
  utils/
    formatCurrency.ts
    formatCurrency.test.ts      # ✅ co-located
  components/
    UserCard.tsx
    UserCard.test.tsx           # ✅ co-located
tests/
  unit/
    formatCurrency.test.ts      # ✅ also fine — centralized
```

---

## Anti-Patterns to Avoid

```typescript
// ❌ Testing implementation detail — breaks on refactor
expect(component.state.isLoading).toBe(false);

// ✅ Test observable behavior — what the user sees
expect(screen.queryByTestId('loading-spinner')).not.toBeInTheDocument();

// ❌ Global state mutation — poisons other tests
let users: User[] = [];
test('adds user', () => { users.push(newUser); });

// ✅ Fresh state per test
let users: User[];
beforeEach(() => { users = []; });
test('adds user', () => { users.push(newUser); expect(users).toHaveLength(1); });

// ❌ Expecting restoreAllMocks to clean vi.fn() / vi.mock() — it only undoes vi.spyOn
afterEach(() => { vi.restoreAllMocks(); });
// ✅ resetAllMocks also drops call history and overrides such as mockReturnValue('x')
afterEach(() => { vi.resetAllMocks(); vi.restoreAllMocks(); });
```

---

## Checklist — Before Submitting Unit Tests

- [ ] Tests isolated — no shared mutable state between tests
- [ ] Mocks reset between tests (config: `mockReset: true`, plus `restoreMocks: true` for spies)
- [ ] Async tests use `await` (not `.then()` chains without return)
- [ ] Testing behavior (what user sees) not implementation (internal state)
- [ ] No snapshots for dynamic content
- [ ] Coverage meets 80% threshold (`npx vitest run --coverage`)
- [ ] Test names describe the scenario: `'returns empty array when no users found'`

---

## Upgrading to Vitest 5 (5.0.0 on 2026-09-03; checked on 5.1.2)

**Check these first: they can turn CI green without testing anything, or quietly change what is measured.**

| Change | What to do |
|---|---|
| `-t` matches names joined with `' > '`, not a space. `-t 'math adds'` now matches nothing, **skips every test and exits 0** | Use `-t 'math > adds'`, or `-t 'math.*adds'` (works on both). Check the passed count in CI |
| `clearMocks` defaults to `true`: calls made at module level, in setup files or in `beforeAll` are erased before each test. `not.toHaveBeenCalled()` on such a call now passes wrongly | Trigger the call inside the test or `beforeEach` |
| `toThrow('')` matches any error (v4: only an empty message) | Assert a real message, or `/^$/` for an empty one |
| `coverage.include` / `exclude` match paths relative to the root, no longer "contains" | Compare the list of covered files before and after |
| Glob coverage thresholds no longer inherit the top-level `perFile` | Set `perFile: true` on each glob |

**These fail loudly:**

- Un-awaited `expect(p).resolves` / `.rejects` / `toMatchFileSnapshot` fail the test (v4 only warned).
- `vi.mock`, `vi.unmock` and `vi.hoisted` inside a function, `describe` or `test` throw. Move them to the top level, or use `vi.doMock`.
- `expect.poll` rejects once `timeout` passes, even if a late attempt would succeed.
- `test.sequential` / `describe.sequential` are removed; use `{ concurrent: false }`.
- `bench` is no longer a top-level import; use `test('x', async ({ bench }) => { await bench('x', fn).run() })`.
- Config is not looked up in parent folders: `cd pkg && vitest --config ../vitest.config.ts`.

**CI and config:**

- `json` and `junit` reporters write to `.vitest/json/output.json` and `.vitest/junit/output.xml` instead of stdout.
  Update `| jq` pipes and artifact paths, or set `reporters: [['json', { stdout: true }]]`. An explicit `outputFile` still works.
- Blob reports move to `.vitest/blob/` and the HTML report to `.vitest/index.html`. Add `.vitest` to `.gitignore`.
- `VITEST_POOL_ID` / `VITEST_WORKER_ID` start at 1, not 0; check per-worker database names and ports.
- Inline `test.projects` inherit the root config (`extends: true`), and arrays such as `setupFiles` are merged, so setup can run in projects that did not have it.
- Fake timers also mock `Temporal` when it exists.
- Browser mode: locators match exact text, and Vitest's own `toHaveTextContent` is strict equality (use
  `toMatchTextContent` for partial or regex). The jest-dom matcher used with jsdom is a different one.

Coming from v3 or older, apply the earlier migration guides first.

---

## Hooks Testing (renderHook)

```typescript
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

it('increments counter', () => {
  const { result } = renderHook(() => useCounter(0));
  act(() => result.current.increment());
  expect(result.current.count).toBe(1);
});
```

## Context Provider Wrap

```typescript
const wrapper = ({ children }) => (
  <ThemeProvider value="dark">{children}</ThemeProvider>
);
const { result } = renderHook(() => useTheme(), { wrapper });
expect(result.current).toBe('dark');
```

## Async / Suspense Components

```typescript
import { render, screen, waitFor } from '@testing-library/react';
import { Suspense } from 'react';

it('shows data after suspense resolves', async () => {
  render(
    <Suspense fallback={<div>Loading...</div>}>
      <AsyncComponent />
    </Suspense>
  );
  expect(screen.getByText('Loading...')).toBeInTheDocument();
  await waitFor(() => expect(screen.getByText('Done')).toBeInTheDocument());
});
```

## MSW for Unit / Component Tests

```typescript
// MSW 3 (Node 22.12+). On MSW 2, import http/HttpResponse from 'msw'.
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw/http';

const server = setupServer(
  http.get('/api/users', () => HttpResponse.json([{ id: 1, name: 'Test' }]))
);

// 'error' makes a request with no handler reject instead of reaching the real network
beforeAll(() => server.listen({ onUnhandledFrame: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

**Upgrading MSW**
- v1 → v2: `rest.get(url, (req, res, ctx) => res(ctx.json(x)))` is gone; use `http.get` + `HttpResponse.json(x)`.
- v2 → v3: `onUnhandledRequest` is now `onUnhandledFrame` (it also covers WebSockets). ⚠ The old name is
  **ignored at runtime** and falls back to `'warn'`, so in plain JS, or when tests are not type-checked,
  un-mocked requests stop failing the test. Search for it when upgrading:
  `grep -rn onUnhandledRequest src tests`. Custom callbacks now receive `{ frame, defaults }`.
- v3 no longer has the `msw/native` or `msw/core/*` entry points; use `msw/http`, `msw/graphql`, `msw/ws`.

## Fake Timers (`vi.useFakeTimers`)

```typescript
beforeEach(() => vi.useFakeTimers());
afterEach(() => vi.useRealTimers());

it('debounce fires after 300ms', () => {
  const cb = vi.fn();
  const debounced = debounce(cb, 300);
  debounced(); debounced();
  vi.advanceTimersByTime(300);
  expect(cb).toHaveBeenCalledOnce();
});
```

## Parametrized Tests (`it.each`)

```typescript
it.each([
  [1, 1, 2],
  [2, 3, 5],
  [10, -5, 5],
])('add(%i, %i) → %i', (a, b, expected) => {
  expect(add(a, b)).toBe(expected);
});
```

## Sources
- Vitest docs: vitest.dev
- Vitest 5 migration guide (source at tag v5.1.2): https://raw.githubusercontent.com/vitest-dev/vitest/v5.1.2/docs/guide/migration/index.md
- Vitest vs Jest benchmark: vitest.dev/guide/comparisons
- MSW README (v3 usage): https://raw.githubusercontent.com/mswjs/msw/main/README.md
- MSW 3.0.13 and 2.15.0 package source (option rename, entry points): https://registry.npmjs.org/msw/-/msw-3.0.13.tgz, https://registry.npmjs.org/msw/-/msw-2.15.0.tgz
- React Testing Library: testing-library.com/docs/react-testing-library/intro
- claude-code-handbook vitest example: github.com/ThamJiaHe/claude-code-handbook
