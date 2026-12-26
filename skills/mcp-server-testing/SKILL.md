---
name: mcp-server-testing
description: >-
  Test an MCP (Model Context Protocol) server itself — as the system under test, not as a tool
  your agent calls. Covers in-memory unit testing (no transport), MCP Inspector's scriptable CLI
  mode for CI, schema-drift checks against tool contracts, and the MCP-specific security surface
  (token passthrough, confused deputy, tool poisoning). Distinct from
  playwright-mcp-server/maestro-mcp-workflow (those document consuming an MCP server as a tool);
  this is for verifying an MCP server you build or integrate is correct and safe. Covers Inspector
  v2's CLI breaking changes from v1 (target ordering, exit codes, --catalog vs --config). Triggers
  on: "test MCP server", "MCP Inspector", "mcp-inspector --cli", "MCP conformance", "test my mcp
  tool", "tool poisoning", "token passthrough mcp", "InMemoryTransport", "FastMCP test", "MCP
  server CI", "MCP Inspector v2", "inspector v1 to v2", "mcp oauth ci", "--use-stored-auth",
  "--wait-for-auth", "mcp inspector oauth fixture", "@modelcontextprotocol/conformance",
  "expected-failures baseline", "mcp load test", "MCPServer test", "--protocol-era".
---

# Testing MCP Servers

Testing an MCP server means verifying the server itself — its tools, resources, prompts, and protocol behavior — not verifying an agent's use of someone else's MCP server. Three layers, cheapest first.

## Layer 1 — In-Memory Unit Tests (no transport, no subprocess)

Fastest feedback loop: connect a `Client` straight to the server object in the same process, skipping stdio/HTTP transport entirely.

**Python SDK:**
```python
# Official SDK v2 (checked on mcp 2.4.1). FastMCP 1.x's server class is now MCPServer.
import pytest
from mcp import Client
from mcp.server import MCPServer

mcp = MCPServer("demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two integers."""
    return a + b

@pytest.fixture
def anyio_backend():
    return "asyncio"

@pytest.mark.anyio
async def test_add():
    async with Client(mcp, raise_exceptions=True) as client:
        result = await client.call_tool("add", {"a": 1, "b": 2})
        assert result.is_error is False
        assert result.structured_content == {"result": 3}

        bad = await client.call_tool("add", {"a": "x", "b": 2})
        assert bad.is_error is True          # returned, NOT raised
```

- `result.data` belongs to the separate `fastmcp` package; on the official SDK it does not exist.
- A crashing tool, bad arguments and an unknown tool all come back as `is_error=True`, even with
  `raise_exceptions=True`. `pytest.raises` will not catch them, and a test that never checks `is_error` can miss them.
- An unexpected exception is reported to the client only as `Error executing tool <name>`. Assert that internal
  details do not leak; raise `ToolError` when the message is meant for the caller.
- `Client(mcp)` picks the protocol version itself. Pin `mode="legacy"` to test sampling or elicitation push.

**TypeScript SDK** uses the equivalent `InMemoryTransport` pair — connect a client and server transport to each other in-process instead of spawning a child. Use this tier for the bulk of your suite: assert on tool output shape, error responses for bad input, and resource/prompt content, all in milliseconds with no process spawn.

## Layer 2 — MCP Inspector: Interactive + Scriptable CLI

`@modelcontextprotocol/inspector` is the official dev tool for exercising a server end-to-end, over its real transport (stdio or HTTP), as three interfaces from one package. **As of v2.0.0 (July 28, 2026) this is a ground-up rewrite** — same package name and `npx` entry point, but the CLI surface changed in ways that silently break naive CI scripts (see "V2 CLI Gotchas" below). v1 is deprecated (security fixes only); pin `npx @modelcontextprotocol/inspector@v1-latest` if you must stay on it. v2.14+ requires Node `^22.23.4 || ^24.22.1 || >=26.12.1`.

```bash
npx @modelcontextprotocol/inspector          # web UI — manual exploration
npx @modelcontextprotocol/inspector --cli    # scriptable CLI — CI / automation
npx @modelcontextprotocol/inspector --tui    # terminal UI
```

The `--cli` mode is the one that matters for QA/CI — it's a real MCP client that spawns your server as a subprocess (or connects over HTTP) and drives one JSON-RPC method per invocation:

```bash
# List tools
npx @modelcontextprotocol/inspector --cli node build/index.js --method tools/list

# Call a tool — key=value args
npx @modelcontextprotocol/inspector --cli node build/index.js \
  --method tools/call --tool-name mytool \
  --tool-arg key=value --tool-arg another=value2

# Call a tool — JSON-valued arg, or all args as one JSON blob
npx @modelcontextprotocol/inspector --cli node build/index.js \
  --method tools/call --tool-name mytool \
  --tool-arg 'options={"format": "json", "max_tokens": 100}'
# --tool-args-json '{"zip":"10001"}'   # alternative: single JSON object

# Resources / prompts
npx @modelcontextprotocol/inspector --cli node build/index.js --method resources/list
npx @modelcontextprotocol/inspector --cli node build/index.js \
  --method resources/read --uri resource_uri_here
npx @modelcontextprotocol/inspector --cli node build/index.js \
  --method prompts/get --prompt-name promptname --prompt-args key=value

# Remote server over HTTP, with auth header
npx @modelcontextprotocol/inspector --cli https://my-mcp-server.example.com \
  --transport http --header "X-API-Key: your-api-key" --method tools/list
```

**CI-friendly output**: add `--format json` and pipe to `jq` for assertions —
```bash
npx @modelcontextprotocol/inspector --cli node build/index.js \
  --method tools/list --format json | jq '.result.tools | length'
```

**Exit codes** (check these in CI instead of parsing text):

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Usage / unexpected error, including a `--tool-arg` value of the wrong type |
| 2 | No MCP app found |
| 3 | Authentication required |
| 4 | Server unreachable |
| 5 | Tool error, tool not found, or a JSON-RPC error from the server |
| 6 | `--strict` found an error-severity schema portability problem |
| 7 / 8 / 9 / 13 | `--verify` on skills: violation / incomplete check / no digests / empty catalog |
| 10 | A `--load` threshold was breached |
| 11 | Rate limited (HTTP 429) |
| 12 | OAuth destination guard refused a URL |
| 14 | A stdio server never started (missing binary, or it exited early) |

Non-zero exits also write a JSON error envelope to stderr (`code`, `message`, `status`, `url`) — assert on that envelope rather than screen-scraping human text.

**Negative tests need `--tool-args-json`.** `--tool-arg a=x` for an integer is rejected by the Inspector itself
(exit 1, code `usage`), so the server is never tested. `--tool-args-json '{"a":"x","b":2}'` reaches the server,
which should answer with exit 5.

**Test both protocol eras.** An ad-hoc target uses the legacy handshake by default (negotiated `2025-11-25` in our
check). Add `--protocol-era modern` to exercise the stateless `2026-07-28` protocol.

**Load-test one tool** (exits 10 on a breach):
```bash
npx @modelcontextprotocol/inspector --cli node build/index.js \
  --method tools/call --tool-name add --tool-arg a=1 b=2 \
  --load --load-requests 500 --load-concurrency 10 \
  --load-max-error-rate 0 --load-max-p95 300 --format json
```
Always set `--load-max-error-rate`: without a threshold, a run where 100% of calls failed still exits 0.

For a fleet of servers or repeatable presets (fixtures for tools/resources/prompts/OAuth flows), use `--config path/to/config.json --server <name>` instead of ad-hoc args — this is how you turn a manual Inspector session into a versioned, CI-checked-in test fixture. **`--config` is read-only** in v2 — it errors if the file is missing and the Inspector never writes to it, which is what you want for a checked-in CI fixture. `--catalog <path>` is the separate, writable-by-the-Inspector variant (auto-created/seeded if missing, editable from the web UI) — reach for it only when you want the Inspector itself to manage the server list. The two flags are mutually exclusive with each other and with an ad-hoc target.

### V2 CLI Gotchas for CI (breaking changes from v1, verified against the v1→v2 migration guide)

- **Before v2.11, the target must come first or it's silently dropped.** v2.11+ accepts either order (checked on 2.20.0); target-first is safe everywhere. Those earlier releases read the leading run of non-dash tokens as the server target; the first `--flag` ends that run. `--cli node build/index.js --method tools/list` works; `--cli --method tools/list node build/index.js` does **not** error — it silently discards the target and falls back to your default catalog, so the check appears to pass while quietly running against the wrong server. Put the target (command or URL) immediately after `--cli`, and pin the Inspector version in CI.
- **`--` reverses meaning under `--cli`.** On the web/TUI clients, everything after `--` goes to the target (same as v1). Under `--cli` it's the opposite: everything *before* `--` is the target (and its own flags), everything *after* is the Inspector's own options — e.g. `mcp-inspector --cli node build/index.js --server-flag -- --method tools/list`. Before v2.11 this was needed whenever the target took dash-prefixed flags; from v2.11 a flag the Inspector does not define reaches the server without it.
- **A failing tool call now exits non-zero.** v1 exited `0` even when a `tools/call` came back `isError: true` (the RPC succeeded even though the tool failed). v2 exits `5` for `isError: true` or a not-found tool. A CI step chaining `inspector --cli … --method tools/call … && next-step` that silently continued past a failing tool in v1 will now correctly stop in v2 — expect this to surface as "v2 broke my pipeline" the first time it catches a real, previously-masked failure. Parse the failure via `2>&1 | tail -1 | jq .error`, not by matching stdout prose.
- **Ambiguous URLs no longer guess a transport.** With no `--transport`, v2 infers it *only* from an exact `/mcp` or `/sse` URL path suffix; anything else (including a trailing slash) now errors with `Transport type not specified and could not be determined from URL`, where v1 silently fell back to SSE. Pass `--transport http` or `--transport sse` explicitly for any server whose URL doesn't end in one of those two suffixes.
- **New CLI-only methods**: `initialize` (connect-only probe returning `serverInfo`/`protocolVersion`/`capabilities`/`instructions` — a cheap connectivity smoke test), `servers/list` / `servers/show` (read the catalog/config without connecting to anything, redacting secret-bearing fields).
- **OAuth for CI**: v1's CLI had no OAuth support at all. v2 adds `--stored-auth-only` — never opens a browser or waits on the interactive loopback callback, fails fast with `auth_required` if no token is already in the shared store (`~/.mcp-inspector/storage/oauth.json`). This is the flag to reach for when a fixture server requires auth in a headless pipeline. See "OAuth-Protected Fixture Servers in CI" below for the fuller flag set (stored-token reuse, refresh, remote-VM handoff) beyond this one flag.

### OAuth-Protected Fixture Servers in CI

Beyond `--stored-auth-only` (fail fast if no token is cached), the CLI has a full flag set for consuming OAuth tokens that were obtained elsewhere rather than performing an interactive login itself — the pattern for a fixture server that requires auth in a pipeline with no browser:

| Flag | Purpose |
|------|---------|
| `--use-stored-auth` | Read the stored token for `--server-url` and inject `Authorization: Bearer`. Runs the OAuth refresh grant first if a `refresh_token` is on file (persisting the rotated token back to the store), else injects the access token as-is. Exits `3`/`no_stored_token` if nothing matches. |
| `--wait-for-auth <sec>` | Poll the OAuth state file every 500ms until a token for `--server-url` lands, then inject it — for a "hand off to a human, then resume the pipeline" pattern. Times out at `3`/`auth_wait_timeout`. Does not run the refresh grant (a token that just landed isn't expired). |
| `--list-stored-auth` | Print `{ oauthStatePath, storedServerUrls }` and exit; no connection made. Useful for a CI pre-check ("is this fixture server already authenticated?"). |
| `--print-handoff` | Print `{ deepLink, portForwardCmd, oauthStatePath, apiToken }` for `--server-url` and exit — everything a script needs to hand a human the browser-side OAuth step from a remote/headless VM. |
| `--client-id` / `--client-secret` / `--client-metadata-url` | Override the install-level `client.json` for a static OAuth client or CIMD metadata URL, per-invocation. |
| `--callback-url` (or `MCP_OAUTH_CALLBACK_URL`) | Override the loopback redirect URI (`http://127.0.0.1:6276/oauth/callback` default) — must stay loopback, no opt-out (the listener speaks plaintext HTTP). Register this URI with enterprise IdPs that require pre-registered redirects. |

State-file resolution: `MCP_INSPECTOR_OAUTH_STATE_PATH` → `<MCP_STORAGE_DIR>/oauth.json` → `~/.mcp-inspector/storage/oauth.json` — the CLI and the web Inspector share this file, so completing OAuth once in the web UI on the same machine is enough for every subsequent `--use-stored-auth`/`--stored-auth-only` CLI run.

**Remote-VM pattern** (no browser on the CI runner): print the handoff, complete OAuth on a human's machine, then resume the pipeline once the token lands:
```bash
mcp-inspector --cli --server-url https://api.example/mcp --print-handoff
# … human opens deepLink or port-forwards and completes OAuth …
mcp-inspector --cli --transport http --server-url https://api.example/mcp \
  --wait-for-auth 120 --method tools/list
```

**Exit code 3 has more than one cause** — don't treat every auth-related exit the same in CI: `auth_required` (no credential at all / interactive login not permitted), `no_stored_token` (`--use-stored-auth` found nothing for that URL), `auth_wait_timeout` (`--wait-for-auth` gave up), `refresh_failed` (a stored `refresh_token` was rejected and no fallback access token existed). All four share exit code `3`; distinguish them via the stderr `ErrorEnvelope`'s `error.code` field (`2>&1 | tail -1 | jq -r .error.code`), not the exit code alone.

**Step-up mid-session**: when a tool call needs broader scope than the current token grants, the CLI prompts on stderr (`Proceed with step-up authorization? [y/N]`) rather than failing outright — a piped `echo y |` answers it, but the line must be newline-terminated or the prompt times out waiting for a flush. For unattended CI, prefer having the required scopes already on the stored token over relying on an automated step-up answer.

## Protocol Conformance — `@modelcontextprotocol/conformance`

The MCP project publishes an official conformance runner (checked on 0.2.0). It connects to a **running HTTP server**:

```bash
npx @modelcontextprotocol/conformance@0.2.0 list --server                       # scenarios and their spec versions
npx @modelcontextprotocol/conformance@0.2.0 server --url http://localhost:3000/mcp --scenario tools-list
npx @modelcontextprotocol/conformance@0.2.0 server --url http://localhost:3000/mcp --spec-version 2025-11-25
npx @modelcontextprotocol/conformance@0.2.0 server --url http://localhost:3000/mcp --requirements 2026-07-28
```

**Do not gate an ordinary server on the full run.** Many scenarios call fixture tools, resources and prompts that an
SDK's test server is expected to provide (e.g. `test_missing_capability`), so a healthy one-tool server failed most of
them. Pick scenarios that do not need fixtures. These ran cleanly against a plain server: `tools-list`, `caching`,
`http-header-validation`, `dns-rebinding-protection`, `server-initialize`. `tools-list` also fails tools that have no description.

**Known failures** go in a YAML baseline passed with `--expected-failures`:
```yaml
server:
  - server-stateless:sep-2575-missing-capability-http-400   # one check
  # - tools-call-image                                      # or a whole scenario
```
- An unlisted failure exits 1, and so does a listed entry that now passes (stale baseline).
- With a baseline file, **warnings count too**: SHOULD-level warnings were reported as unexpected failures until listed.
- With no `--spec-version`, only the latest release (`2026-07-28`, stateless) is tested. Servers on the older
  `initialize` handshake need `--spec-version 2025-11-25`.

## Layer 3 — Schema-Drift and Security Checks

**Schema drift**: a tool's declared JSON-schema input contract silently diverging from what the handler actually accepts/returns breaks LLM tool routing without touching business logic. Snapshot `tools/list` output (via `--format json`) in CI and diff it against a committed baseline — any unreviewed shape change should fail the build, the same discipline `playwright-snapshot-parser` applies to UI snapshots.

**MCP-specific security surface** (test these explicitly, they're not generic web-app bugs):
- **Token passthrough** — a server MUST NOT accept a token that wasn't issued specifically for it. Test by presenting a token minted for a different audience/resource and asserting rejection, not silent forwarding.
- **Confused deputy** — a server acting on a client's behalf with its own elevated credentials; test that a tool call can't be used to make the server perform an action the *calling client* isn't itself authorized for.
- **Tool poisoning** — malicious or drifted tool descriptions that steer an LLM into unintended calls; diff tool `description` fields the same way you diff schemas.
- **SSRF via tool args** — any tool that accepts a URL/host argument should be fuzzed with internal/link-local targets (`169.254.169.254`, `localhost`, RFC1918 ranges) and asserted to reject or explicitly allow-list them.

Token handling additionally requires expiration/rotation enforcement on the server side — a Layer 2 CLI check against an expired or wrong-audience token should return exit code 3.

## What This Is Not

- **Not** `playwright-mcp-server` / `maestro-mcp-workflow` — those document *consuming* a first-party MCP server as an automation tool. This skill is for testing an MCP server (yours, or a third party's) as the thing under test.
- **Not** `llm-red-teaming` — that skill red-teams an LLM/chatbot's *conversational* output (jailbreaks, prompt injection into the model). MCP server testing is protocol/contract/transport-level, closer to API testing than to LLM-judge evaluation, though the two overlap where a tool-poisoning payload is itself a prompt-injection vector.
- **Not** a certification — passing selected conformance scenarios shows those behaviours match the spec, not that the server is correct or safe.

## Sources
- https://github.com/modelcontextprotocol/inspector
- https://raw.githubusercontent.com/modelcontextprotocol/inspector/main/clients/cli/README.md (verified verbatim via curl, August 2026, v2.3.0-era CLI OAuth flag set)
- https://raw.githubusercontent.com/modelcontextprotocol/inspector/main/docs/v1-to-v2-migration.md
- https://github.com/modelcontextprotocol/inspector/releases
- https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md
- https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/docs/get-started/testing.md
- https://raw.githubusercontent.com/modelcontextprotocol/conformance/main/README.md
- https://labs.cloudsecurityalliance.org/agentic/agentic-mcp-security-best-practices-v1/
