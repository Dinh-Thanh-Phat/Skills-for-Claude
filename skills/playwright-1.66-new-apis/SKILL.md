---
name: playwright-1.66-new-apis
description: >-
  Use Playwright 1.66 (December 2026) new features and breaking changes: conditional retries
  (`retries: [{ count, condition }]`), `retryStrategy: 'deferred'`, project-scoped `webServer`,
  `locateOnlyVisible`, `connectOverCDP('extension://chrome')` / `remote-debugging://`, MP4 (AV1)
  screencast in Chromium, `newPage({ background })`, JUnit `addFileAttribute`/`fileRoot`, HTML-report
  Blink diff mode, plus breaking changes (async `waitForFunction` predicates, `[required]` in aria
  snapshots, `<option>` label names, cookie default path). Use when upgrading to 1.66 or triaging CI
  failures right after the upgrade. Triggers on: "playwright 1.66", "conditional retries",
  "retries condition", "retryStrategy deferred", "project webServer", "locateOnlyVisible",
  "extension://chrome", "remote-debugging://", "screencast mp4", "addFileAttribute", "Blink mode",
  "aria snapshot required", "Chromium 160", "playwright 1.66.1", "Chromium 161",
  "PLAYWRIGHT_FIREFOX_LEGACY_DOWNLOADS".
---

# Playwright 1.66 New APIs

Released 2026-12-10 (Chromium 160.0.8195.19, Firefox 162.0, WebKit 27.2; also tested on Chrome 159 /
Edge 159). Read the breaking changes first — two of them silently change test outcomes.

## Breaking changes — check before upgrading

| Change | What breaks | Fix |
|---|---|---|
| `locator.waitForFunction()` now awaits a promise returned by the predicate | An `async` predicate used to "pass" immediately (a Promise is truthy); now it keeps polling until it resolves truthy, and a rejection fails the call | Expect previously-instant waits to take real time or time out — that was a hidden false pass. Audit every `async` predicate |
| Aria snapshots include `[required]` (native `required` or `aria-required="true"`) | `toMatchAriaSnapshot` expectations on forms fail | Re-baseline with `--update-snapshots`, review the diff — a missing `[required]` is now an a11y signal worth asserting |
| `<option>`/`<optgroup>` accessible name uses `label` attribute when present | Aria snapshots and `getByRole('option', { name })` change for labelled options | Update names to the `label` value |
| AI-mode aria snapshots shorten links relative to `document.baseURI`, add `/baseURI` on iframes | Agent/MCP pipelines that treat snapshot links as absolute URLs | Resolve against the owning document's `baseURI` |
| Cookies added with `url` use RFC 6265 default path (no final slash): `https://x/api/login` → path `/api` (was `/api/`) | Auth cookies injected via `context.addCookies({ url })` reach more/fewer routes than before | Set `path` and `domain` explicitly in test-auth helpers |

## Conditional retries (the headline for flaky-suite triage)

`retries` (config, project, `test.describe.configure`) accepts a rule list. Largest matching `count`
wins; **the latest failed attempt** decides which rules match.

```ts
export default defineConfig({
  retries: [
    { count: 0 },                                                        // assertion failures: no retry
    { count: 2, condition: /Target crashed|worker process exited unexpectedly/ }, // infra: retry
    { count: 1, condition: /net::ERR_|ECONNRESET/ },
  ],
});
```

- Use this to stop retries from hiding real regressions: retry infra noise, not assertion failures
  (fits `test-rerun-discipline` / `flaky-test-prevention`).
- An entry without `condition` always applies — `{ count: 1 }` plus a crash rule = "1 for anything, 3 for crashes".
- Timeouts and worker crashes match by their error message like any failure.
- A test that crashed, then failed an assertion on the retry gets only the assertion rule's budget.

## `retryStrategy: 'deferred'`

| Strategy | Retry runs | Parallel? | Use when |
|---|---|---|---|
| `'immediate'` (default) | before not-yet-run tests | yes | fast flaky signal |
| `'deferred'` (new) | end of queue, after untried tests | yes, any free worker | CI time limit — every test gets its first attempt early |
| `'isolated'` (1.62) | after everything, one at a time | no | failures caused by load/concurrency |

Each test gets its first retry before any test gets its second. Serial-mode groups retry as a group.

## Project-scoped `webServer`

```ts
projects: [
  { name: 'local', webServer: { command: 'npm run start', url: 'http://localhost:3000',
      reuseExistingServer: !process.env.CI }, use: { baseURL: 'http://localhost:3000' } },
  { name: 'production', use: { baseURL: 'https://production.example' } },
]
```
`--project=production` no longer boots the local server. Starts **after `globalSetup`**, stops
**before `globalTeardown`** — global hooks can't call it (move seeding into a setup project).
Top-level `webServer` still starts for every run. `FullProject.webServer` exposes the resolved array.

## `locateOnlyVisible`

`test.use({ locateOnlyVisible: true })` (also `newContext`/`launchPersistentContext` option; default
`false`) — locators match only visible elements and `first()/last()/nth()` pick among visible ones.
Fixes "strict mode violation" / wrong-`nth` on responsive layouts that render hidden duplicates
(mobile + desktop nav). Explicit `.filter({ visible })` still wins. Caveat: it can mask a bug where
the wrong duplicate is shown — keep a visibility assertion on critical elements.

## Connect to a real browser profile

```ts
const browser = await chromium.connectOverCDP('extension://chrome', { timeout: 120_000 });
// 'extension://chrome/Profile 1' for another profile; 'remote-debugging://msedge' for a
// browser started with remote debugging; ?userDataDir=<url-encoded> for non-default dirs
```
Goes through the Playwright Extension: a human picks which tabs to share (hence the long timeout).
Good for exploratory/agent sessions against logged-in profiles — not for CI.

## Other additions

- **MP4 screencast (Chromium only):** `page.screencast.start({ path: 'video.mp4' })` → AV1 via built-in encoder, no FFmpeg; `quality` ignored. Use `.webm` (VP9) cross-browser.
- `context.newPage({ background: true })` — opens without focusing (popup/multi-tab tests that must not steal focus).
- `getByLabel` supports labels on form-associated custom elements.
- HTML report + Trace Viewer **Blink** mode alternates expected/actual for screenshot mismatches.
- JUnit reporter `addFileAttribute` / `fileRoot` — adds test file paths (GitLab/Jenkins file-level grouping).
- `FullProject.workers` (percentages resolved), `TestInfo.locks` (declared, incl. inherited — not "held").
- `BrowserType.connect({ launchOptions })`; `launchServer({ allowedHosts })` for reverse proxies.
- `npx playwright install chrome` now works on Linux arm64.

## 1.66.1 patch (2026-12-17) — browser roll, read before pinning

Published 2026-12-17 as npm `latest`. Verified by diffing the 1.66.0 vs 1.66.1 `playwright-core` and
`playwright` tarballs: the test runner is unchanged, so the differences are browser builds and Firefox
env handling.

| Change | QA impact |
|---|---|
| Chromium **160.0.8195.19 → 161.0.8219.4** (rev 1259 → 1260; headless shell too); built-in device UA strings now say `Chrome/161…` | A browser-major bump inside a patch release. Visual baselines, UA-sniffing assertions and `toHaveScreenshot` diffs can move. Treat a 1.66.0 → 1.66.1 bump as a browser upgrade and re-run visual suites before re-baselining |
| Firefox **162.0 → 162.0.1** (rev 1586 → 1589); Playwright now launches Firefox with `MOZ_REMOTE_SETTINGS_DISABLED=1` (no Remote Settings polling/sync/startup bundle) | Fewer background network requests during Firefox runs, so tests that count requests or assert on "no unexpected traffic" get cleaner. Don't "fix" a newly passing request-count test by loosening it |
| **Removed** env escape hatches `PLAYWRIGHT_FIREFOX_LEGACY_DOWNLOADS` (old download interceptor) and `PLAYWRIGHT_FIREFOX_UTILITY_PRINCIPAL` | If CI sets either, it is now silently ignored. Grep CI config/`.env` and remove them. Re-check Firefox download tests on the new default path |
| WebKit 27.2 rebuilt (rev 2405 → 2413; mac14 still 2251) | Same version and a new build. Expect only minor rendering drift |

Pin exactly (`@playwright/test@1.66.1`, not `^1.66.0`) if your visual baselines are tied to a browser
build. Otherwise a caret range pulls in Chromium 161 without anyone noticing.

## Upgrade checklist

1. `npm i -D @playwright/test@1.66.1 && npx playwright install` (new browser revisions; 1.66.1 rolls Chromium 161).
2. `grep -rn "waitForFunction(async" tests/` — review each.
3. Run with `--update-snapshots=none`; re-baseline aria snapshots only after reviewing `[required]` diffs.
4. Grep `addCookies` with `url:` — add explicit `path`.
5. Optionally replace blanket `retries: 2` with condition rules.

## Sources
- https://github.com/microsoft/playwright/blob/main/docs/src/release-notes-js.md (Version 1.66)
- https://github.com/microsoft/playwright/blob/main/docs/src/test-retries-js.md (Conditional retries, Retry strategy)
- https://registry.npmjs.org/@playwright/test (1.66.0 published 2026-12-10; 1.66.1 `latest`, published 2026-12-17)
- https://registry.npmjs.org/playwright-core/-/playwright-core-1.66.1.tgz (diffed vs 1.66.0: `browsers.json`, `lib/coreBundle.js`)
