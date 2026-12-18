---
name: playwright-mcp-server
description: >-
  Official Microsoft Playwright MCP server (@playwright/mcp) — exposes ~40 browser automation
  tools (browser_navigate, browser_click, browser_snapshot, etc.) that AI agents call via MCP to
  drive a real browser using accessibility snapshots instead of screenshots. Use when wiring
  Claude Desktop/VS Code/Cursor to a live browser for AI-driven test authoring, exploratory
  automation, or agentic QA workflows. Triggers on: "playwright mcp", "@playwright/mcp",
  "playwright mcp server", "AI agent browser", "browser_snapshot", "browser_click mcp",
  "playwright mcp setup", "claude browser automation", "browser_find", "browser_drop mcp",
  "browser_run_code_unsafe", "browser_start_recording", "browser_stop_recording", "--caps=devtools",
  "browser_route abort", "browser_route upstream", "playwright mcp 0.0.87", "--bind", "playwright mcp 0.0.88",
  "browser_network_requests missing requests".
---

# Playwright MCP Server

Microsoft's official MCP server (`@playwright/mcp`) lets any MCP-capable AI agent drive a real browser via structured tool calls — no screenshots, no vision model needed by default.

## How It Works: Accessibility Snapshot Mode (Default)

Instead of capturing pixels, the server reads the browser's **accessibility tree** on every action. Each interactive element gets a unique `ref` (e.g. `ref=e42`) the LLM uses to identify elements across turns.

```
// Snapshot response from browser_snapshot:
- heading "Dashboard" [level=1]
- button "Export CSV" [ref=e42]
- table "Orders" [ref=e55]
  - row "Order #1001 · $49.99 · Pending" [ref=e56]
```

The LLM calls `browser_click { ref: "e42" }` — no CSS selector, no XPath, no coordinate guessing.

---

## Setup

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

### Vision Mode (for visual tasks or non-accessible UIs)

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--caps=vision"]
    }
  }
}
```

Vision mode adds coordinate-based tools backed by screenshots. Use only when the accessibility tree is insufficient (canvas elements, custom widgets with no ARIA labels). Vision mode increases per-message token cost.

### VS Code / Cursor / Windsurf

Add the same JSON block to your editor's MCP settings panel. Works with any MCP-compatible client.

### Bundled Entry Point (Playwright 1.62+)

If the project already depends on `@playwright/test` 1.62+, the server is also runnable without installing `@playwright/mcp` separately:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["playwright", "mcp"]
    }
  }
}
```

The standalone `@playwright/mcp` package still exists and updates independently — use it when you need a version newer than what's bundled with your `@playwright/test` install, or when driving a browser from a project that doesn't depend on Playwright at all.

---

## Core Tool Inventory (~40 tools)

| Category | Tools |
|----------|-------|
| Navigation | `browser_navigate`, `browser_go_back`, `browser_go_forward`, `browser_reload` |
| Snapshot | `browser_snapshot` (accessibility tree), `browser_screenshot` (vision mode) |
| Interaction | `browser_click`, `browser_type`, `browser_fill`, `browser_select_option`, `browser_check`, `browser_uncheck`, `browser_hover` |
| Tabs / Windows | `browser_tab_new`, `browser_tab_switch`, `browser_tab_close` |
| Network | `browser_network_requests` (inspect traffic), `browser_route_add` (mock routes) |
| Storage | `browser_storage_state_save`, `browser_storage_state_load` |
| Tracing | `browser_trace_start`, `browser_trace_stop` |
| File / Download | `browser_file_upload`, `browser_download_wait` |

---

## Session Persistence

Login state, cookies, and localStorage **persist between tool calls within a session**. Log in once with `browser_navigate` + `browser_fill` + `browser_click`, then all subsequent calls share that auth context — no re-login per tool call.

---

## Inline Snapshot Response Mode

By default, action tools write the snapshot to a file and return a link. Switch to inline mode for agents that process the full tree in-context:

```json
"args": ["@playwright/mcp@latest", "--snapshot-response-mode", "inline"]
```

Inline mode is better for multi-step reasoning; file mode reduces prompt size for long flows.

---

## Snapshot Mode vs Vision Mode — Decision Guide

| Situation | Use |
|-----------|-----|
| Standard web UI with semantic HTML | Snapshot (default) |
| ARIA labels present on custom components | Snapshot (default) |
| Canvas / WebGL / pixel-level interaction | Vision (`--caps=vision`) |
| Charts, image CAPTCHAs | Vision (`--caps=vision`) |
| Token cost is a concern | Snapshot (default) |

---

## 2026 Updates (v0.0.71 → v0.0.88)

Verified against the official `microsoft/playwright-mcp` GitHub releases page (v0.0.71–v0.0.80, and v0.0.82) and, for v0.0.81 (whose GitHub release page does not render via automated fetch), a direct diff of `config.d.ts` between the `0.0.80` and `0.0.81` npm tarballs — none of these were previously documented here:

- **WebMCP tools integration (v0.0.82, Sep 18)** — a page that exposes tools via the browser-native WebMCP API now surfaces them directly in the server's own tool list, namespaced as `webmcp_<tool>`, with the page's own input schema attached. An agent calls the page's tools the same way it calls `browser_*` tools, without a separate bridge; disable the bridge with `--no-webmcp` when testing a page's *own* MCP surface would otherwise be confusing to distinguish from Playwright's browser-automation tools.
- **`browser_emulate_media` (v0.0.82)** — toggles light/dark color-scheme emulation at runtime, plus `prefers-reduced-motion`, forced-colors, and contrast settings, and the emulated media type (`screen`/`print`). Useful for testing dark-mode and reduced-motion UI states without restarting the browser context.
- **`browser_start_video` gains `fps` and `cursor` (v0.0.82)** — `fps` raises recording smoothness beyond the previous fixed rate; `cursor: true` overlays an animated mouse cursor on the recording. `browser_video_show_actions` now also accepts CSS to restyle its action markers/highlights.
- **`--file-paths=absolute` (v0.0.82)** — tool results that reference a saved screenshot/snapshot file return an absolute path instead of one relative to the workspace root; use it for clients with no defined workspace root (config/env-var equivalents also added).
- **`browser.idle` config option (v0.0.81, Sep 14)** — closes the browser after this many milliseconds pass with no tool call, then relaunches it on the next one. Defaults to one hour for headless browsers the server launched itself; no timeout for headed or `--cdp-endpoint`-attached browsers. Pass `0` to disable. Running via the `npx @playwright/mcp` CLI (rather than embedded), an idle timeout shuts the whole process down instead of relaunching — set this low in a long-lived agent session to free browser resources between bursts of tool calls, and raise or zero it if idle gaps between calls are expected and reconnect latency matters.
- **`imageResponses: "only"` (v0.0.81)** — third value alongside `allow`/`omit` (the option's default also changed from `"auto"` to `"allow"` in this release): a response carrying an image returns the image part alone, with no accompanying text part. Use it for clients/pipelines that consume the screenshot directly and would otherwise have to discard a redundant text description on every image-returning call.
- **`outputDir` scope narrowed (v0.0.81)** — now governs only *auto-named* output files (e.g. a screenshot taken without an explicit filename); a file saved with an explicit name resolves against the workspace root instead, not `outputDir`. Re-check any config that relied on `outputDir` catching every output file — explicitly-named saves need their own path handling now.
- **`browser_start_recording` / `browser_stop_recording` (v0.0.80, Sep 1, opt-in via `--caps=devtools`)** — records the actions a human performs manually in the launched browser (clicks, fills, navigations) and returns them back as generated Playwright code, the reverse direction of the agent-drives-browser flow: a person drives, the server produces the script. Not enabled by default — add `devtools` to `--caps` (alongside e.g. `vision`) to expose the two tools.
- **`browser_take_screenshot` gains a `type` option (v0.0.79, Aug 6)** — pick `png`, `jpeg`, or `webp` explicitly; when unset, the format is inferred from the filename extension, mirroring the WebP support Playwright 1.62 added to `page.screenshot()`.
- **`--codegen` supports more languages (v0.0.79)** — generated code can now target `python`, `java`, and `csharp` in addition to `typescript`.
- **`--timeout-settle` (v0.0.79)** — configurable settle delay (`timeouts.settle` config option, default 500ms) controlling how long the server waits after each action for triggered navigations/requests to settle before returning a snapshot; raise it for pages with slow post-action network activity to avoid snapshotting mid-transition state.
- **`--snapshot-boxes` (v0.0.79)** — enables bounding boxes in every snapshot globally via CLI/config, not just per-command as before.
- **CDP relay WebSocket security fix (v0.0.79)** — the browser-extension mode now validates `Host`/`Origin` headers on CDP relay WebSocket upgrades; relevant if you run the extension-based connection mode, closes a spoofing gap.
- **`browser_find` (v0.0.78, July 9)** — searches the current accessibility snapshot for a text/regex match and returns just the matching nodes with surrounding context, instead of re-reading the whole tree. Use it on large pages (long tables, big forms) to save tokens versus re-calling `browser_snapshot` and scanning manually.
- **`--mobile` flag (v0.0.78)** — enables mobile viewport/UA emulation for the server's browser session; snapshots are also less verbose by default as of this release to cut token usage further.
- **`browser_drop` (v0.0.71)** — exposes `Locator.drop` as an MCP tool, so an agent can complete a drag-and-drop sequence (e.g. drop a file card onto an upload zone) without falling back to raw mouse-move/mouse-up calls.
- **`browser_network_requests` numbering + `responseBody`/`responseHeaders` (v0.0.71–72)** — the network log is now numbered; fetch full details (including response body, with binary bodies rendered as a mime-type placeholder rather than raw bytes) for a specific entry via `browser_network_request { index }` instead of re-dumping the whole log.
- **`browser_run_code` renamed to `browser_run_code_unsafe` (v0.0.72)** — same sandbox-escaping arbitrary-code-execution tool, renamed so the capability is unmistakable in an agent's tool list before you grant it.
- **`--output-max-size` (v0.0.76)** — caps response payload size for any tool call; pair with `--snapshot-response-mode file` (already documented above) when driving pages with very large accessibility trees.
- **v0.0.85 (npm, published 2026-11-09)** — verified by diffing the `0.0.84` and `0.0.85` npm tarballs (README, `config.d.ts`): (1) extension-mode controls — `--background` / `PLAYWRIGHT_MCP_BACKGROUND` (config `background`, default `false`) stops the server from activating controlled tabs or focusing the browser window, so an agent can drive the user's real Chrome without stealing focus; `--no-tab-group` / `PLAYWRIGHT_MCP_NO_TAB_GROUP` (config `tabGroup`, default `true`) disables grouping controlled tabs. Both apply only with `--extension`. (2) Path-valued config options (output/storage/etc.) now resolve relative to the **config file's directory**, not the CWD — re-check configs launched from a different working directory. (3) `browser_take_screenshot` description changed: with the `vision` capability, screenshot coordinates may drive the coordinate-based mouse tools for elements absent from the accessibility snapshot (snapshot remains the default for actions). Versions 0.0.83–0.0.84 are not itemized here.
- **v0.0.86 (npm, published 2026-11-18)** — verified by diffing the `0.0.85` and `0.0.86` npm tarballs plus the bundled `playwright-core` 1.66.0-alpha code: (1) **Node.js 20+ required** (`engines.node >=20`) — bump CI images still on Node 18 before upgrading. (2) `--session-name` / `PLAYWRIGHT_MCP_SESSION_NAME` and `--session-color` / `PLAYWRIGHT_MCP_SESSION_COLOR` (config `sessionName`, `sessionColor`: blue/red/yellow/green/pink/purple/cyan/orange) — with `--extension` they set the tab-group title (default `Playwright · <client name>`) and color, so parallel agents driving one real Chrome are visually distinguishable. (3) `browser_close` now documents and emits `await browser.close();` (was `page.close()`) — it closes the browser and **all** tabs, so generated scripts and agent plans should not expect other tabs to survive. (4) README env-var corrections: `PLAYWRIGHT_MCP_ENDPOINT`, `_SAVE_SESSION`, `_SHARED_BROWSER_CONTEXT`, `_SNAPSHOT_BOXES`, `_SNAPSHOT_MODE` were never read by the code — use the CLI flag or config key; disable the sandbox with `PLAYWRIGHT_MCP_SANDBOX=false` (there is no `PLAYWRIGHT_MCP_NO_SANDBOX`). Bundles `playwright` 1.66.0-alpha-2026-11-18.
- **v0.0.87 (npm, published 2026-12-10)** — verified by diffing the `0.0.86` and `0.0.87` npm tarballs (README, `config.d.ts`); bundles `playwright` 1.66.0-alpha-2026-12-10 (same day as Playwright 1.66.0 stable). (1) **`browser_route` can now abort and proxy, not just mock** — new `abort` (error code, `"failed"` = generic), `resourceType` filter, `bodyFile` (re-read per request; Content-Type from extension), `upstream` (fetch the response from another absolute URL), `allowOrigin` (sets `Access-Control-Allow-Origin` on mocked, upstream *and* real responses); `headers` now add to the **request** when not mocking. Lets an agent exercise error/offline states (`abort: "failed"` on `**/api/**`) and CORS cases without a mock server. (2) `--cdp-endpoint` accepts `remote-debugging://chrome` and `extension://chrome/Default` (Playwright 1.66 `connectOverCDP` forms). (3) Extension mode: `--close-tabs-on-disconnect` (closes the session's tabs, including user-picked ones), `--resume-session` (with a token, resume the free gray tab group titled `--session-name`); `--profile-dir-name` now **defaults to `"Default"`** instead of the last-used profile with the extension — set it explicitly if you relied on that. (4) `--bind [name]` (config `browser.bind`) exposes the browser to the Playwright dashboard / `playwright-cli attach`. (5) `browser_console_messages` and `browser_network_requests` now include **service-worker** traffic — expect more entries in PWA/offline tests. (6) `browser_evaluate` `format` (`json`/`string`/`default`); `browser_take_screenshot` `omitBackground` (transparent png/webp, not Firefox); `browser_start_video` defaults to **`.mp4` (AV1) in Chromium**, `.webm` elsewhere and in extension mode.
- **v0.0.88 (npm, published 2026-12-17)** — verified by diffing the `0.0.87` and `0.0.88` npm tarballs and the bundled `playwright-core` code (1.66.0-alpha-2026-12-10 vs 1.67.0-alpha-2026-12-17). (1) **Network and console buffers now have limits.** `browser_network_requests` keeps only the **1000 most recent** requests per tab (oldest are dropped). On each navigation it keeps at most **200** requests from earlier pages, so `all: true` now means "the requests still kept from earlier navigations", not "every request in the session". Service-worker console messages are capped at **200**. Request numbers keep counting up, so a gap at the start of the list means requests were dropped. QA impact: an agent check like "no 4xx/5xx during the whole flow" can miss early failures on long or busy sessions. Call `browser_network_requests` with `filename` (and a `filter` regex for `/api/`) after **each** step or navigation, or use a Playwright test with tracing/HAR when you need a complete record. (2) `--cdp-endpoint` / `browser.cdpEndpoint` is now documented as working with **any browser that supports CDP**, not only Chromium-family browsers. (3) README correction only, not a behaviour change: the persistent profile lives under `ms-playwright-mcp/mcp-{channel}-{workspace-hash}` inside the cache directory (`%LOCALAPPDATA%` on Windows, `~/Library/Caches` on macOS, `$XDG_CACHE_HOME` or `~/.cache` on Linux). The 0.0.87 code already used this path, even though its README said `ms-playwright`. Point profile-cleanup scripts at this folder. Bundles `playwright` 1.67.0-alpha-2026-12-17, which is a pre-release.

---

## Typical Agentic Workflow

```
1. Agent calls browser_navigate { url: "https://app.example.com/login" }
   → server returns accessibility snapshot

2. Agent calls browser_fill { ref: "e12", value: "user@example.com" }
   → server fills email field, returns updated snapshot

3. Agent calls browser_fill { ref: "e14", value: "secret" }
4. Agent calls browser_click { ref: "e15" }   ← "Sign in" button
   → now authenticated; snapshot shows dashboard

5. Agent calls browser_storage_state_save { path: "auth.json" }
   → auth state saved for later reuse
```

---

## What This Is Not

- **Not** a test runner — it doesn't produce Playwright test files or JUnit XML
- **Not** the same as `playwright-agentic-apis` (1.59 in-process APIs like `locator.normalize()`, `page.pickLocator()`) — those run inside a test; this MCP server runs as an external process
- **Not** the same as `maestro-mcp-workflow` (Maestro's separate MCP server for mobile)

## Sources

- [Playwright MCP — Official Docs](https://playwright.dev/docs/getting-started-mcp)
- [microsoft/playwright-mcp — GitHub](https://github.com/microsoft/playwright-mcp)
- [Vision Mode — Playwright MCP Docs](https://playwright.dev/mcp/vision-mode)
- [Playwright MCP Explained: Setup, Config & Real-World Examples — TestDino](https://testdino.com/blog/playwright-mcp)
- [Playwright MCP Server: How to Set Up, Configure & Use It (2026) — TestCollab](https://testcollab.com/blog/playwright-mcp)
- https://raw.githubusercontent.com/microsoft/playwright/main/docs/src/release-notes-js.md (1.62 — bundled `npx playwright mcp` entry point)
- [6 Most Popular Playwright MCP Servers for AI Testing in 2026 — Bug0](https://bug0.com/blog/playwright-mcp-servers-ai-testing)
- [microsoft/playwright-mcp — Releases (v0.0.71–v0.0.80)](https://github.com/microsoft/playwright-mcp/releases)
- https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.80
- https://registry.npmjs.org/@playwright/mcp (v0.0.81 config.d.ts / package.json diff against v0.0.80, verified directly since the v0.0.81 GitHub release page would not render via automated fetch)
- https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.82
- https://registry.npmjs.org/@playwright/mcp/-/mcp-0.0.85.tgz (v0.0.85 vs v0.0.84 tarball diff, verified directly)
- https://registry.npmjs.org/@playwright/mcp/-/mcp-0.0.86.tgz (v0.0.86 vs v0.0.85 tarball diff + playwright-core 1.66.0-alpha-2026-11-18 env-var/tool code, verified directly)
- https://registry.npmjs.org/@playwright/mcp/-/mcp-0.0.87.tgz (v0.0.87 vs v0.0.86 tarball diff: README tool docs + `config.d.ts`, verified directly)
- https://registry.npmjs.org/@playwright/mcp/-/mcp-0.0.88.tgz (v0.0.88 vs v0.0.87 tarball diff + bundled playwright-core 1.67.0-alpha-2026-12-17 `kMaxRequests`/`kMaxEarlierNavigationRequests`/`kMaxServiceWorkerMessages` code, verified directly)
