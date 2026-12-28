---
name: maestro-web-testing
description: |
  Maestro 2.0 web browser (desktop) testing using the same declarative YAML syntax as Maestro
  mobile flows. Use when a team already uses Maestro for mobile and wants to add web E2E tests
  without adopting a second framework, or when writing cross-platform flows that span mobile and
  web. Triggers on: "maestro web", "maestro browser", "maestro desktop", "web flow maestro",
  "maestro url", "maestro chromium", "maestro headless", "--screen-size", "single framework mobile and web", "maestro web testing".
---

# Maestro Web Browser Testing (Beta)

Maestro 2.0 extends its declarative YAML syntax from mobile to desktop web browsers.
The core commands (`tapOn`, `inputText`, `assertVisible`) also run in Chromium, but some mobile
commands do nothing or fail on web (see the table). Behaviour below was checked on CLI 2.14.0.

> **Status**: Beta — Chromium only; locale fixed to English; window size configurable only in headless mode.

---

## False Passes to Guard Against

All of these exit 0 on 2.14.0:

| Situation | What happens |
|---|---|
| `url:` without a scheme (`example.com`) | `launchApp` opens nothing and reports COMPLETED |
| The URL returns 404 | `launchApp` reports COMPLETED (a refused connection does fail) |
| A mobile flow (`appId: com.example.app`) runs in the browser session | `launchApp` is a no-op, so a launch-only flow is reported as **Passed**, also in JUnit |

- **Follow every `launchApp` with an `assertVisible`** for something only the right page shows.
- **Keep web and mobile flows in separate folders** and run them as separate commands. With no mobile device
  connected, `maestro test --headless flows/` ran a mixed folder entirely in Chromium: `2/2 Flows Passed`,
  the mobile flow in 67 ms.

---

## Flow Anatomy

Replace `appId:` with `url:`, including the `https://` scheme.

```yaml
# flows/web-search.yaml
url: https://example.com        # launches Chromium and navigates here
---
- launchApp                     # opens the browser (downloads Chromium on first run)
- tapOn:
    text: "Search"
- inputText: "Maestro web testing"
- pressKey: Enter
- assertVisible: ".*results.*"  # full-match regex: "results" alone does not match "12 results"
- tapOn:
    text: "First Result"
- assertVisible: "Welcome"
```

`url:` and `appId:` are synonyms internally — `url:` is preferred for readability in web flows.

---

## Commands Available on Web

| Command | On web (2.14.0) |
|---|---|
| `tapOn` | By text, `id`, `css` or coordinates. `id` also matches `data-testid`; iframe content is visible |
| `tapOn: {css: "button.cta"}` | Web-only selector; use when text and id are not stable |
| `inputText` | **Appends** to the focused field. Use `eraseText` first to replace a value |
| `pressKey` | **Only `Enter` and `Backspace`.** `Tab` and others fail the flow |
| `assertVisible` / `assertNotVisible` | Full-match regex, so use `".*partial.*"` |
| `scroll`, `back`, `takeScreenshot` | Work |
| `openLink` | Navigate to a URL mid-flow |
| `setDarkMode: enabled` | Emulates `prefers-color-scheme` |
| `clearState` | Clears storage for the flow's origin |
| `setOrientation`, `setPermissions`, `setAirplaneMode` | Accepted but do nothing, so they prove nothing |
| `runFlow`, `evalScript` | Same as mobile |

Links that open a new tab are followed: the next command runs in the new tab.

---

## Session & State Management

```yaml
# Clear browser state before sensitive tests
- clearState                    # no argument: `clearState: true` is a syntax error
- launchApp

# Or clear state on launchApp
- launchApp:
    clearState: true
```

State is cleared by **origin** (scheme + hostname + port), matching web storage semantics.

---

## Mobile + Web Journeys

One `maestro test` run drives one platform per flow. `runFlow` with a `url:` sub-flow does **not** switch a mobile
flow to a desktop browser. Split the journey and pass data between the runs:

```bash
maestro test -p android flows/mobile/checkout.yaml
maestro test --headless -e ORDER_ID="$ORDER_ID" flows/web/confirm.yaml   # get ORDER_ID from your API or test data
```

Within web flows, a sub-flow's `url:` is not opened by itself either. Start the sub-flow with `launchApp`:

```yaml
# flows/web/confirm.yaml
url: https://checkout.example.com
---
- launchApp                       # without this, the previous page stays open
- assertVisible: "Order Confirmed"
```

---

## Running Web Tests

```bash
maestro test flows/web/search.yaml                       # visible browser
maestro test --headless flows/web/                       # CI; default window is 1024x768
maestro test --headless --screen-size 1920x1080 flows/web/
maestro test --headless --format junit --output report.xml flows/web/
```

- `--screen-size` applies **only with `--headless`**. Chromium enforces a 500 px minimum width: `390x844` gave a
  500 px page, so it cannot check phone layouts. Use Playwright device emulation for those.
- Each Maestro release supports a range of Chrome versions (2.14.0: 156 to 158). Pin Chrome in CI, and upgrade
  Maestro if web flows break right after a Chrome update.

---

## Decision: Maestro Web vs Playwright

| Scenario | Use |
|---|---|
| Team already uses Maestro for mobile | **Maestro web** — single framework, same YAML |
| Web-only app with complex auth/API mocking | **Playwright** — richer API, multi-browser |
| Cross-platform mobile + web smoke tests | **Maestro web** — minimal overhead |
| Visual regression, HAR recording, WebSocket | **Playwright** — not available in Maestro beta |
| CI on Maestro Cloud | **Maestro web** — supported natively |
| Firefox / Safari required | **Playwright** — Chromium only in Maestro beta |

---

## Known Beta Limitations (2026)

| Limitation | Status |
|---|---|
| Browser engine | Chromium only (Firefox/Safari: not yet supported) |
| Locale | Fixed to English (`navigator.language` is `en-US`) |
| Viewport size | `--screen-size`, headless only, 500 px minimum width |
| First-run setup | Downloads Chromium on first `launchApp` |
| Multi-tab flows | New tabs are followed automatically; no command to switch back was tested |
| WebSocket / HAR inspection | Not available (use Playwright for this) |

---

## Sources

- https://github.com/mobile-dev-inc/maestro/releases/tag/cli-2.14.0 (run locally against a test page)
- https://raw.githubusercontent.com/mobile-dev-inc/maestro/main/maestro-client/src/main/java/maestro/drivers/CdpWebDriver.kt
- https://raw.githubusercontent.com/mobile-dev-inc/maestro/main/CHANGELOG.md
- https://docs.maestro.dev/get-started/supported-platform/web-browser
- https://maestro.dev/insights/automate-web-ui-tests-maestro
- https://maestro.dev/blog/introducing-maestro-2-0-0
- https://dev.to/leading-edje/maestro-a-single-framework-for-mobile-and-web-e2e-testing-b98
