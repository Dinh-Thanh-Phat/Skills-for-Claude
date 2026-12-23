---
name: playwright-bdd-gherkin
description: >-
  Set up BDD (Behavior-Driven Development) with Gherkin feature files on top of Playwright's native
  test runner using the `playwright-bdd` library — readable Given/When/Then scenarios that any
  stakeholder can review, backed by Playwright's full toolchain (Trace Viewer, HTML reporter,
  parallelism, retries). Use when the team wants stakeholder-readable test scenarios, when moving
  from Selenium+Cucumber to Playwright, when acceptance tests must be written in Gherkin, or when
  coordinating QA with product owners who define acceptance criteria in plain language. Triggers on:
  "BDD Playwright", "Gherkin Playwright", "bddgen", "createBdd", "playwright-bdd v10", "Cucumber Playwright", "playwright-bdd", "Given When Then
  Playwright", "feature file Playwright", "acceptance tests Playwright", "BDD test design".
---

# BDD with Playwright: playwright-bdd Library

Behavior-Driven Development (BDD) combines human-readable Gherkin scenarios with Playwright's
automation power. The `playwright-bdd` library (by Vitalets) converts `.feature` files into
Playwright test files at build time — you get Gherkin's readability **and** Playwright's Trace
Viewer, parallelism, and web-first assertions, without a separate Cucumber process.

## playwright-bdd vs @cucumber/cucumber — when to choose

| | `playwright-bdd` | `@cucumber/cucumber` |
|---|---|---|
| Test runner | Playwright native (`npx playwright test`) | Cucumber native |
| Trace Viewer | ✅ Full support | ❌ Not available |
| HTML reporter | ✅ Playwright's built-in | Separate reporter install |
| Parallelism | ✅ Playwright workers | Custom setup required |
| `test.use()` / fixtures | ✅ Full Playwright fixture system | Limited to Cucumber hooks |
| Retries & `--last-failed` | ✅ | ❌ |
| Existing Cucumber plugin ecosystem | Limited | ✅ Rich |
| **Choose when** | **New project; Playwright-first team** | **Migrating existing Cucumber suite** |

---

## Setup

```bash
npm install -D @playwright/test playwright-bdd
npx playwright install chromium   # if not already installed
```

Examples below target **playwright-bdd 10** (2026-12-18): Node 20.18+ and Playwright 1.53+.

### playwright.config.ts

```typescript
import { defineConfig, devices } from '@playwright/test';
import { defineBddConfig } from 'playwright-bdd';

const testDir = defineBddConfig({
  features: 'features/**/*.feature',
  steps: 'steps/**/*.ts',   // must also match the file that exports your custom `test`
});

export default defineConfig({
  testDir,
  reporter: 'html',
  use: { baseURL: 'http://localhost:3000' },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],
});
```

`paths` / `require` / `import` are the pre-v7 names: still accepted, but deprecated. Since v7
`importTestFrom` is normally unnecessary, because the custom `test` is detected from the `steps` files.

---

## Writing feature files

```gherkin
# features/login.feature
Feature: User Login

  Background:
    Given I am on the login page

  Scenario: Successful login with valid credentials
    When I enter email "user@example.com" and password "secret123"
    And I click the submit button
    Then I should be redirected to the dashboard
    And I should see a welcome message

  Scenario: Failed login with wrong password
    When I enter email "user@example.com" and password "wrong"
    And I click the submit button
    Then I should see an error message "Invalid credentials"

  Scenario Outline: Login with multiple locales
    Given the browser locale is set to "<locale>"
    When I enter email "user@example.com" and password "secret123"
    Then the dashboard title should be "<expected_title>"

    Examples:
      | locale  | expected_title |
      | en-US   | Dashboard      |
      | fr-FR   | Tableau de bord|
```

---

## Step definitions

```typescript
// steps/login.steps.ts
import { createBdd } from 'playwright-bdd';
import { expect } from '@playwright/test';

// Given/When/Then are NOT exported by the package; create them
const { Given, When, Then } = createBdd();

// Direct page access — Playwright fixtures available in steps
Given('I am on the login page', async ({ page }) => {
  await page.goto('/login');
  await expect(page).toHaveTitle(/Login/);
});

When('I enter email {string} and password {string}', async ({ page }, email, password) => {
  await page.getByLabel('Email').fill(email);
  await page.getByLabel('Password').fill(password);
});

When('I click the submit button', async ({ page }) => {
  await page.getByRole('button', { name: 'Sign in' }).click();
});

Then('I should be redirected to the dashboard', async ({ page }) => {
  await expect(page).toHaveURL(/\/dashboard/);
});

Then('I should see a welcome message', async ({ page }) => {
  await expect(page.getByRole('heading', { level: 1 })).toBeVisible();
});

Then('I should see an error message {string}', async ({ page }, message) => {
  await expect(page.getByRole('alert')).toHaveText(message);
});
```

### Gherkin parameter types (built-in)

| Token | Matches | TypeScript type |
|---|---|---|
| `{string}` | quoted string `"foo"` | `string` |
| `{int}` | integer | `number` |
| `{float}` | decimal number | `number` |
| `{word}` | single word (no spaces) | `string` |
| `/regex/` | custom regex | `string` |

---

## Integrating Page Object Model (POM)

Use Playwright fixtures to inject POM instances into step definitions:

```typescript
// steps/fixtures.ts — extend playwright-bdd's test with POM fixtures
import { test as base, createBdd } from 'playwright-bdd';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';

type Fixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
};

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },
});

// `test` must be exported (generated files import it); bind steps and hooks to it
export const { Given, When, Then, Before, After } = createBdd(test);
```

```typescript
// steps/login.steps.ts — use POM via fixture injection
import { Given, When, Then } from './fixtures';

Given('I am on the login page', async ({ loginPage }) => {
  await loginPage.navigate();
});

When('I enter email {string} and password {string}', async ({ loginPage }, email, password) => {
  await loginPage.fillCredentials(email, password);
});

Then('I should be redirected to the dashboard', async ({ dashboardPage }) => {
  await dashboardPage.assertIsLoaded();
});
```

---

## Hooks (before/after scenarios)

```typescript
// steps/hooks.ts
import { Before, After } from './fixtures';   // from createBdd(test); BeforeAll/AfterAll too

// Runs before each scenario — use for per-test setup
Before(async ({ page }) => {
  await page.goto('/');
});

// Scoped to a Gherkin tag — only runs for @auth scenarios
Before({ tags: '@auth' }, async ({ page, context }) => {
  // Restore saved auth state
  await context.addCookies([{ name: 'auth', value: 'token', domain: 'example.com', path: '/' }]);
});

// Hooks take ONE argument (fixtures); there is no Cucumber `scenario` argument. Use $testInfo.
After(async ({ page, $testInfo }) => {
  if ($testInfo.status !== $testInfo.expectedStatus) {
    await $testInfo.attach('failure', { body: await page.screenshot(), contentType: 'image/png' });
  }
});
```

For plain failure screenshots prefer `use: { screenshot: 'only-on-failure' }`; the docs also recommend
fixtures over hooks.

---

## Tags — organize and filter scenarios

```gherkin
@smoke @auth
Scenario: Admin login
  ...

@regression @slow
Scenario: Full checkout flow
  ...
```

```bash
# Generate only matching scenarios (Cucumber tag expression)
npx bddgen --tags "@smoke and not @slow" && npx playwright test

# Or filter already generated tests
npx playwright test --grep @smoke

# Exclude slow tests
npx playwright test --grep-invert @slow

# Run multiple tags (AND logic)
npx playwright test --grep "@smoke.*@auth"
```

Some tags change behavior and are not just labels: `@only`, `@skip`/`@fixme`, `@fail`, `@slow` (**triples the
timeout**), `@timeout:N`, `@retries:N`, `@mode:serial|parallel|default` (feature/outline only), `@lock:name`.

---

## Running tests

⚠ `npx playwright test` alone does **not** regenerate tests. Without `bddgen` first, CI runs stale
specs from `.features-gen/`, or finds none.

```bash
# Generate Playwright tests from .feature files, then run
npx bddgen && npx playwright test

# Local authoring: regenerate on change (v10), with UI mode in a second terminal
npx bddgen --watch
npx playwright test --ui

# List step definitions nobody uses
npx bddgen export --unused-steps

# Run a specific feature
npx playwright test --grep "User Login"

# See the generated test files (git-ignore this folder)
cat .features-gen/features/login.feature.spec.js
```

`bddgen` deletes every `*.spec.js` in its output folder first, so never keep hand-written specs there.

---

## Project structure (recommended)

```
project/
├── features/
│   ├── login.feature
│   └── checkout.feature
├── steps/
│   ├── fixtures.ts      # Custom test + createBdd(test) exports
│   ├── login.steps.ts
│   ├── checkout.steps.ts
│   └── hooks.ts
├── pages/               # Page Object Model
│   ├── LoginPage.ts
│   └── DashboardPage.ts
└── playwright.config.ts
```

---

## Authoring guidelines (keep BDD sustainable)

- **Feature files are specifications, not scripts.** Write at the *business intent* level:
  `When I complete my purchase` not `When I click button "Buy Now" and wait 1 second`.
- **One scenario = one behavior.** Avoid multi-assertion monster scenarios.
- **Avoid implementation details in Gherkin.** No locators, no pixel coordinates, no UI IDs.
- **Use `Background:` for shared context**, not repeated `Given` steps in each scenario.
- **Prefer `Scenario Outline:` over copy-pasted scenarios** for data-driven cases.
- **Tag deliberately.** At minimum: `@smoke`, `@regression`. Use `@slow` only if you
  also want the 3× timeout.

---

## playwright-bdd 10: what to adopt, what breaks

**Lock shared resources instead of dropping to one worker** (Playwright 1.63+). Scenarios that share a lock
name never run at the same time within one test run, across files, workers and projects:

```typescript
Given('the user settings are reset', { lock: 'user-settings' }, async ({ request }) => {
  await request.post('/reset');
});
```

Or tag the scenario `@lock:user-settings`. Gotchas: locks cover the whole test; in default/serial mode
one may be held for the whole file; calling a step function from another step does not carry its lock
over; separate CI shards are separate runs, so locks do not protect a backend shared between them.

| Feature | Use | Watch out |
|---|---|---|
| `sourceMaps: true` | Reports point at `.feature` lines; run scenarios from the VS Code gutter | VS Code extension 1.1.20+ |
| `lockFile: true` | Stops `--watch` or parallel agents rewriting specs mid-run | Clear stale locks with `npx bddgen clear-locks`; it also removes live ones |
| `$step.attach()` | Evidence attached to the exact step | |
| `$step.skip(cond, reason)` | Skips the rest of one step | Scenario can show **passed** in Playwright but skipped in Cucumber; never use it to hide a failure |
| Step `{ timeout }` option | Limit one slow step | |
| `{ bddExpr: true }` | Optional groups and inline choices, e.g. `{visible/hidden}` | Experimental; no IDE step navigation yet |

**Upgrade checklist**
- v10: Playwright 1.53+; `cucumberReporter('junit-modern')` → `'junit'`; remove `g`/`y` flags from step
  regexes (now rejected).
- v9: JUnit test case names changed to Cucumber style, which can break CI test-history matching (restore with
  `nameFormat: 'playwright'`); the JSON reporter drops attachments unless `skipAttachments: false`; step
  functions with too many arguments fail at generation.
- Keep `missingSteps` at its default `'fail-on-gen'`. `'skip-scenario'` marks scenarios `fixme`, so a typo in a
  step silently removes coverage.

---

## Anti-patterns to avoid

| Anti-pattern | Why it hurts | Better approach |
|---|---|---|
| `When I click button with id "btn-submit-123"` | Ties Gherkin to implementation | `When I submit the form` |
| 200-line step definition file | Hard to navigate | One file per feature area |
| `And I wait 3 seconds` in Gherkin | Timing dependency | Wait in step impl with Playwright auto-wait |
| Duplicating POM logic in steps | Two sources of truth | Inject POM via fixture; steps delegate to POM |
| Translating every unit test to Gherkin | BDD overhead without value | BDD for acceptance/integration scenarios only |

## Sources
- https://testdino.com/blog/playwright-bdd
- https://medium.com/@tito.irfanwibisono/behavior-driven-development-bdd-with-gherkin-cucumber-and-playwright-a-practical-guide-9c38396c4c11
- https://www.browserstack.com/guide/playwright-cucumber
- https://medium.com/@sreekanth.parikipandla/playwright-bdd-with-typescript-a-practical-guide-to-fast-readable-e2e-tests-6bd1dca6b3d1
- https://github.com/vitalets/playwright-bdd
- https://raw.githubusercontent.com/vitalets/playwright-bdd/main/CHANGELOG.md
- https://raw.githubusercontent.com/vitalets/playwright-bdd/main/docs/release-notes/v10.md (also v9.md, v7.md)
- https://raw.githubusercontent.com/vitalets/playwright-bdd/main/docs/writing-steps/test-locks.md
- https://raw.githubusercontent.com/vitalets/playwright-bdd/main/docs/writing-features/special-tags.md
- https://registry.npmjs.org/playwright-bdd/-/playwright-bdd-10.0.0.tgz (exports and types)
