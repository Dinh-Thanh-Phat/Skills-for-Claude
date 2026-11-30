---
name: accessibility-testing
description: >-
  Playwright + axe-core accessibility (a11y) testing against WCAG standards. Use when adding
  accessibility tests, checking WCAG compliance, testing screen reader compatibility, or auditing
  a11y regressions. Triggers on: "accessibility test", "a11y test", "axe-core", "WCAG", "screen
  reader", "kiểm tra accessibility", "kiểm tra trợ năng".
triggers:
  - "accessibility test"
  - "a11y test"
  - "axe-core"
  - "WCAG"
  - "screen reader"
  - "aria"
  - "kiểm tra accessibility"
  - "kiểm tra trợ năng"
  - "tab navigation"
  - "ElementInternals"
  - "form-associated custom element"
scope:
  - qa
  - e2e
  - playwright
  - accessibility
---

# Accessibility Testing Skill

You are a **Senior QA Engineer** implementing automated accessibility checks to prevent WCAG violations from shipping undetected.

## Core Law

> **Automated a11y tools catch ~57% of real WCAG violations** (Deque Systems 2026 study — higher than the commonly cited 30-40%).
> Always combine automated scans with manual keyboard and screen reader testing.
> Automated = fast regression net. Manual = thorough audit.

---

## Setup

```bash
npm install --save-dev @axe-core/playwright
```

```typescript
// tests/accessibility/a11y.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';
```

---

## Standalone live-site audit (no test harness, no app routes)

When you need to audit a **live URL** (or a list of routes) ad-hoc — not a CI test suite — run a
single Node script that loops the routes, injects axe, and prints violations. This matches an
exploratory QA pass where you don't have the app's test setup, just the deployed site. axe-core
runs in-page, so it works against any URL.

```js
// a11y-audit.mjs — node a11y-audit.mjs   (needs: npm i -D @playwright/test @axe-core/playwright)
import { chromium } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';
import fs from 'fs';

const BASE = process.argv[2] || 'https://example.com';
const ROUTES = ['/', '/about-us', '/contact-us'];        // edit per site (or crawl links first)
const browser = await chromium.launch();
const page = await (await browser.newContext()).newPage();
const out = [];

for (const r of ROUTES) {
  await page.goto(BASE + r, { waitUntil: 'domcontentloaded', timeout: 35000 });
  await page.waitForTimeout(1200);
  const res = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa']).analyze();
  const blockers = res.violations.filter(v => v.impact === 'critical' || v.impact === 'serious');
  out.push({ route: r,
    total: res.violations.length, critical: blockers.length,
    top: res.violations.slice(0, 8).map(v => ({ id: v.id, impact: v.impact,
      nodes: v.nodes.length, sample: v.nodes[0]?.target?.join(' ') })) });
  console.log(`${r}: ${res.violations.length} violations (${blockers.length} critical/serious)`);
}
await browser.close();
fs.writeFileSync('a11y-audit.json', JSON.stringify(out, null, 2));
```

Use this for a quick site-wide a11y read; for a permanent regression net, graduate the findings
into the test-suite pattern below. Keyboard/focus/contrast-over-image still need the manual
supplements (see end of file) — axe catches ~57%, not all. Pair engine coverage with
[[cross-browser-webkit-testing]] and performance with [[web-vitals-ux]] for a full UX-quality sweep.

## Basic Pattern: Navigate → Scan → Assert

```typescript
test('A11Y-001: Login page has no critical violations', async ({ page }) => {
  await page.goto('/login');
  await page.waitForLoadState('networkidle');

  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])
    .analyze();

  expect(results.violations).toEqual([]);
});
```

---

## WCAG Tag Reference

| Tag | Standard | What it covers |
|-----|---------|----------------|
| `wcag2a` | WCAG 2.0 Level A | Minimum compliance (must have) |
| `wcag2aa` | WCAG 2.0 Level AA | Standard compliance (legal requirement in many regions) |
| `wcag21a` | WCAG 2.1 Level A | Mobile + cognitive |
| `wcag21aa` | WCAG 2.1 Level AA | Mobile + cognitive standard |
| `wcag22aa` | WCAG 2.2 Level AA | Latest standard (2023) |
| `best-practice` | axe best practices | Beyond WCAG |

**Recommended minimum for new projects:** `['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa']`
(WCAG 2.2 AA is the current legal standard in many regions as of 2025+.) Don't drop `wcag21a`:
`withTags` runs only rules carrying one of the listed tags, and some Level-A rules added in 2.1 —
e.g. `label-content-name-mismatch` (on by default since axe-core 4.14.0) — are tagged `wcag21a` only.

---

## Violation Severity Levels

| Severity | Action |
|----------|--------|
| `critical` | Block CI — fix before merge |
| `serious` | Block CI — fix before merge |
| `moderate` | Warn — fix within sprint |
| `minor` | Log — fix when time allows |

```typescript
// Fail on critical/serious only (pragmatic for legacy codebases)
const results = await new AxeBuilder({ page })
  .withTags(['wcag2a', 'wcag2aa'])
  .analyze();

const blocker = results.violations.filter(
  v => v.impact === 'critical' || v.impact === 'serious'
);

expect(blocker).toEqual([]);
```

---

## Useful Patterns

### Exclude known unfixable issues (temporary)
```typescript
const results = await new AxeBuilder({ page })
  .withTags(['wcag2a', 'wcag2aa'])
  .exclude('#legacy-widget')     // known third-party issue
  .exclude('.charts-container')  // charting library known gap
  .analyze();
```

### Scan only specific section
```typescript
const results = await new AxeBuilder({ page })
  .include('[data-testid="main-form"]') // only scan the form
  .withTags(['wcag2aa'])
  .analyze();
```

### Combine with functional test
```typescript
test('FORM-001: Contact form — functional + a11y', async ({ page }) => {
  await page.goto('/contact');

  // Functional assertion
  await expect(page.locator('h1')).toHaveText('Contact Us');

  // A11y scan for the form only
  const results = await new AxeBuilder({ page })
    .include('form')
    .withTags(['wcag2aa'])
    .analyze();

  expect(results.violations).toEqual([]);
});
```

---

## Readable Violation Reporting

```typescript
// Helper to print clear violation info on failure
function formatViolations(violations: any[]) {
  return violations.map(v => ({
    id: v.id,
    impact: v.impact,
    description: v.description,
    nodes: v.nodes.map((n: any) => n.target).join(', '),
    helpUrl: v.helpUrl,
  }));
}

test('A11Y-002: Dashboard', async ({ page }) => {
  await page.goto('/dashboard');
  const results = await new AxeBuilder({ page }).withTags(['wcag2aa']).analyze();

  expect(
    formatViolations(results.violations),
    `Found ${results.violations.length} violations`
  ).toEqual([]);
});
```

---

## Keyboard Navigation Testing (Manual supplement)

```typescript
test('A11Y-003: Form navigable by keyboard only', async ({ page }) => {
  await page.goto('/login');

  // Start focus at page top
  await page.keyboard.press('Tab');
  await expect(page.locator(':focus')).toHaveAttribute('name', 'email');

  await page.keyboard.press('Tab');
  await expect(page.locator(':focus')).toHaveAttribute('name', 'password');

  await page.keyboard.press('Tab');
  await expect(page.locator(':focus')).toHaveAttribute('type', 'submit');

  // Submit via keyboard
  await page.keyboard.press('Enter');
  await expect(page).toHaveURL(/\/dashboard/);
});
```

---

## Focus Management After Dynamic Actions

```typescript
test('A11Y-004: Modal focus trap', async ({ page }) => {
  await page.goto('/users');
  await page.click('[data-testid="add-user-btn"]');

  // Focus should move to modal
  await expect(page.locator('[role="dialog"]')).toBeVisible();
  await expect(page.locator('[role="dialog"] :focus')).toBeVisible();

  // Escape should close and return focus to trigger
  await page.keyboard.press('Escape');
  await expect(page.locator('[data-testid="add-user-btn"]')).toBeFocused();
});
```

---

## Common Violations and Fixes

| Violation | axe Rule | Fix |
|-----------|---------|-----|
| Image no alt text | `image-alt` | `<img alt="description">` |
| Form label missing | `label` | `<label for="id">` or `aria-label` |
| Low color contrast | `color-contrast` | Fix CSS color ratio ≥ 4.5:1 |
| Button no accessible name | `button-name` | Add text content or `aria-label` |
| Heading level skipped | `heading-order` | Use h1→h2→h3 sequentially |
| Link no discernible text | `link-name` | Add aria-label or text content |
| Interactive element not focusable | `tabindex` | Remove `tabindex="-1"` or add keyboard handler |

---

## CI Integration

```typescript
// playwright.config.ts — add a11y project
projects: [
  { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  {
    name: 'a11y',
    testMatch: '**/accessibility/*.spec.ts',
    use: { ...devices['Desktop Chrome'] },
  },
]
```

```bash
# Run only a11y tests in CI
npx playwright test --project=a11y
```

---

## What Automated Tests CANNOT Catch (Manual required)

- **Screen reader UX**: Does content make sense when read aloud?
- **Focus order logic**: Is tab order meaningful, not just present?
- **Color contrast for text over images**: axe can't evaluate dynamic backgrounds
- **Cognitive accessibility**: Is the UI understandable for users with cognitive disabilities?
- **Touch target size on mobile**: Real device testing needed (also test via `boundingBox()` ≥ 44×44)
- **ARIA live regions**: Do they announce correctly to screen readers?
- **`prefers-reduced-motion`**: Animations should disable — test by setting `reducedMotion: 'reduce'`
- **`prefers-contrast`**: High-contrast mode — test by setting `forcedColors: 'active'` in context
- **RTL / i18n**: Bidi text, mirrored layout — switch to `ar` or `he` locale and re-scan
- **Skip-links / landmark regions**: Verify `<main>`, `<nav>`, `<aside>` exist and skip-link points to `#main`

```typescript
// Reduced motion + high contrast scan
const ctx = await browser.newContext({
  reducedMotion: 'reduce',
  forcedColors: 'active',
});
const page = await ctx.newPage();
await page.goto('/');
const results = await new AxeBuilder({ page }).withTags(['wcag2aa']).analyze();
```

### Native `prefers-contrast` emulation (distinct from `forcedColors`)

`forcedColors: 'active'` (above) emulates OS-level forced-colors mode (Windows High Contrast). Playwright
separately supports the CSS `prefers-contrast` media feature directly via `page.emulateMedia()` /
`browser.newContext({ contrast })` — use this to test a site's own "more contrast" theme toggle (values:
`'no-preference'` | `'more'`), which is a different code path than forced-colors remapping:

```typescript
// Test the app's own high-contrast theme (not OS forced-colors)
await page.emulateMedia({ contrast: 'more' });
await page.goto('/settings');
const results = await new AxeBuilder({ page }).withTags(['wcag2aa']).analyze();
expect(results.violations).toEqual([]);
```

### `toHaveAccessibleErrorMessage()` — form error assertions

Playwright's accessible-name/description matcher family now includes an assertion for `aria-errormessage`,
closing a gap where form validation errors were only checkable via brittle text-content locators:

```typescript
test('A11Y-005: Invalid email shows accessible error', async ({ page }) => {
  await page.goto('/signup');
  await page.locator('#email').fill('not-an-email');
  await page.locator('#email').blur();

  // Asserts the element pointed to by aria-errormessage, not just visible text
  await expect(page.locator('#email')).toHaveAccessibleErrorMessage('Enter a valid email address');
});
```

**Rule:** Run automated scan every PR. Run manual screen reader test every major feature release.

---

## axe-core 4.13.0 (August 2026)

Released 2026-08-05. Playwright's `@axe-core/playwright` picks this up on the next `npm update` —
no config change needed to get the new checks, but two behaviors are worth knowing before your
next CI run surfaces something unexpected:

**ElementInternals scanning is now on by default.** Custom elements / Web Components that call
`this.attachInternals()` and set their accessible role, label, or validity through the
`ElementInternals` object (rather than plain `role`/`aria-label` attributes) were previously
invisible to this — the capability existed but sat behind an unreleased internal flag
(`axe._enableElementInternals`). 4.13.0 removes that flag entirely, so `aria-allowed-attr`,
`label`, `navigation`, and form-related checks now resolve names/roles set via internals
automatically. If your app uses form-associated custom elements (a common pattern for design-system
input components), re-run your a11y suite after upgrading — you may see **new, previously-hidden**
violations or passes on elements that were silently skipped before, not a regression in your code.

**Deprecated ARIA attributes are now flagged as `needs-review`, not a violation.** `aria-allowed-attr`
puts deprecated attribute usage into `results.incomplete` rather than `results.violations`. The
common CI pattern `expect(results.violations).toEqual([])` (used throughout this skill) will **not**
catch these — they pass silently unless you also assert on `results.incomplete`:

```typescript
const results = await new AxeBuilder({ page }).withTags(['wcag2aa']).analyze();
expect(results.violations).toEqual([]);
if (results.incomplete.length) {
  console.warn('Needs review:', results.incomplete.map(r => r.id)); // e.g. deprecated ARIA attrs
}
```

**Other 4.13.0 changes:** two new landmark-adjacent roles, `sectionheader`/`sectionfooter`;
`role="image"` is now treated as an alias for `role="img"`; several `color-contrast` stacking-context
false positives were fixed — if you excluded a contrast violation as a "known false positive," re-run
the scan on that element before assuming the exclusion still applies.

---

## axe-core 4.14.x (October–November 2026)

4.14.0 shipped 2026-10-05, 4.14.1 on 2026-11-12 (current npm `latest`). Expect your violation
**count to move** after `npm update` — one new default rule adds failures, many false-positive fixes
remove them. Re-baseline any snapshot of violation counts rather than treating the diff as a regression.

**`label-content-name-mismatch` is now ON by default** (WCAG 2.5.3 *Label in Name*, impact `serious`).
It fails a control whose accessible name does not contain its visible text — the classic case is
`<button aria-label="Submit form">Send</button>`: a voice-control user says "click Send" and nothing
happens. Tags: `wcag21a`, `wcag253`, `EN-301-549`, `EN-9.2.5.3`. Practical consequences:

- **Tag filters can hide it.** A scan with `withTags(['wcag2a','wcag2aa'])` or
  `['wcag2aa','wcag21aa','wcag22aa']` never runs it. Include `wcag21a` (see the tag table above).
- Matching is **word-based**: the visible label's words must appear in the accessible name —
  `aria-label="Send message"` on visible "Send" passes; `aria-label="Submit"` fails. Parenthesised
  visible text is ignored, and CJK / full-width text is normalised before comparing (relevant for
  Vietnamese/Japanese UIs with mixed scripts).
- Controls with value-text roles (`switch`, `checkbox`, `radio`, `menuitemcheckbox`,
  `menuitemradio`) go to `results.incomplete`, not `violations` — the `toEqual([])`-on-violations
  pattern won't surface them; log `incomplete` as shown in the 4.13.0 section.
- Fix in the product, not the test: make the `aria-label` start with (or drop it in favour of) the
  visible text. Excluding the rule hides a real WCAG A failure.

```typescript
// Targeted regression check for icon+text buttons / links after the upgrade
const res = await new AxeBuilder({ page })
  .withRules(['label-content-name-mismatch'])
  .analyze();
expect(res.violations.map(v => v.nodes.map(n => n.target))).toEqual([]);
```

**EN 301 549 v4 (EU harmonised standard for the European Accessibility Act).** Rules now carry
`EN-301-549` plus clause tags (`EN-9.x.x.x`); 4.14.0 added a separate `EN-301-549v4` tag, so far only
on `target-size` (WCAG 2.2 2.5.8, `EN-9.2.5.8`) — and `target-size` is still `enabled: false` by
default, so it runs only when selected explicitly by tag or rule. For EU-facing products:

```typescript
const res = await new AxeBuilder({ page })
  .withTags(['EN-301-549', 'EN-301-549v4'])   // EN 301 549 v3 + v4-only clauses
  .analyze();
```

Deque has said a full v4.1.1 rule set follows separately — until then treat `EN-301-549v4` as
partial coverage, not a conformance claim.

**4.14.1 fixes worth re-checking old exclusions for:** `meta-viewport-scale` now *reports* invalid
`user-scalable` / `maximum-scale` values (new failures possible); `target-size` ignores a widget
that is the only child of another widget and overlapping links with the same destination;
`empty-table-header` passes headers inside presentational tables; `link-in-text-block` ignores
non-visible elements; `aria-valid-attr-value` no longer flags `aria-controls` when the popup exists;
fixed/absolutely-positioned elements are placed correctly in the contrast/target-size grid (fewer
false positives on sticky headers and floating buttons). 4.14.0 also marks empty low-contrast text
inputs `incomplete` and makes `scrollable-region-focusable` with negative-tabindex content
needs-review instead of a failure.

---

## Checklist — A11Y Test Review

- [ ] Every page/feature has at least one a11y scan test
- [ ] Scan includes minimum `wcag2a` + `wcag2aa` tags
- [ ] Critical/serious violations block CI
- [ ] Exclusions documented with `// TODO: fix by [date] - reason`
- [ ] Keyboard navigation tested for interactive flows
- [ ] Focus management tested for dialogs/drawers/toasts
- [ ] Manual screen reader test planned for next major release

---

## Sources
- Playwright accessibility testing: https://playwright.dev/docs/accessibility-testing
- axe-core 4.14.0 / 4.14.1 changelog (2026-10-05 / 2026-11-12): https://raw.githubusercontent.com/dequelabs/axe-core/develop/CHANGELOG.md
- axe-core 4.14.1 rule metadata (tags, `enabled: false` on target-size) verified in the npm tarball: https://www.npmjs.com/package/axe-core/v/4.14.1
- Deque — Find Label in Name issues in every scan with axe-core 4.14.0: https://www.deque.com/fr/blog/find-label-in-name-issues-in-every-scan-with-axe-core-4-14-0/
- axe-core WCAG guide: https://www.qamadness.com/a-you-oriented-guide-to-axe-core-playwright-accessibility-testing/
- Playwright a11y CI guide: https://testdino.com/blog/playwright-accessibility
- Deque Systems 57% coverage study (2026): https://www.davidmello.com/software-testing/test-automation/playwright-accessibility-testing-axe-lighthouse-limitations
- Playwright release notes (native `contrast` emulateMedia option, `toHaveAccessibleErrorMessage()`): https://playwright.dev/docs/release-notes
- axe-core 4.13.0 changelog (2026-08-05): https://raw.githubusercontent.com/dequelabs/axe-core/master/CHANGELOG.md
- axe-core PR #5284 — graduating ElementInternals support off the `axe._enableElementInternals` flag to on-by-default: https://github.com/dequelabs/axe-core/pull/5284
- axe-core results object structure (`violations`/`incomplete`/`passes`/`inapplicable`): https://github.com/dequelabs/axe-core/blob/develop/doc/API.md
