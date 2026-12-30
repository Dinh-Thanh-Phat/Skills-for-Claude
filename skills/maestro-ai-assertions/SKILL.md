---
name: maestro-ai-assertions
description: |
  Maestro's three LLM-powered assertion commands for mobile UI testing: assertWithAI (natural-language visual validation), extractTextWithAI (screen text extraction to variable), and assertNoDefectsWithAI (automatic UI defect detection — clipped text, overlaps). Use when standard element-based assertions are insufficient, when testing dynamic/generated content, CAPTCHA, OTP screens, or running visual smoke checks.
  Triggers on: "assertWithAI", "extractTextWithAI", "assertNoDefectsWithAI", "maestro AI assertion", "maestro visual assertion", "LLM assertion mobile", "maestro CAPTCHA", "maestro OTP test", "AI mobile test command".
---

# Maestro AI Assertion Commands

Maestro ships three LLM-powered commands for scenarios where element selectors can't reach what you need to assert. All three are **experimental** — `optional: true` by default, meaning a failure is logged but does not stop the flow. Set `optional: false` to make them blocking.

---

## False passes: read this before using them in CI

Checked on CLI 2.14.0. A flow that contains these commands can report **Passed** without any AI check having run.

| How you run it | What the AI commands do |
|---|---|
| `maestro test flow.yaml` (one file, no `--format`) with `MAESTRO_CLOUD_API_KEY` exported | Call the LLM |
| `maestro test flows/` (folder or several files) | **Never call the LLM**, even with the key exported |
| `maestro test --format junit flow.yaml` (any `--format`) | **Never call the LLM**, even with the key exported |
| `--api-key` flag instead of the environment variable | Not used by the AI commands |

When the LLM is not called, the error is "`MAESTRO_CLOUD_API_KEY` is not available", even if you did export it.
With the default `optional: true` that is only a warning, so the flow passes. JUnit then shows a plain success.
The key is simply not passed on in the multi-flow runner; `main` had the same code on 2026-12-30.
Runs on Maestro Cloud (`maestro cloud`) were not checked.

So:

1. Set `optional: false` on every AI command whose result matters.
2. Keep AI flows in their own folder and run them one process per flow, without `--format`:

```bash
#!/usr/bin/env bash
# run-ai.sh <folder> [extra maestro args]
# One process per flow, no --format: the only mode where the AI commands get the key on 2.14.0
set -uo pipefail
: "${MAESTRO_CLOUD_API_KEY:?must be set}"
dir=$1; shift
shopt -s nullglob
flows=("$dir"/*.yaml)
(( ${#flows[@]} )) || { echo "No flows in $dir"; exit 1; }
failed=0
for f in "${flows[@]}"; do
  out=$(maestro test "$@" "$f" 2>&1); code=$?
  echo "$out"
  # WARNED = an optional command failed; Maestro still exits 0
  if (( code != 0 )) || grep -q 'WARNED' <<<"$out"; then echo "AI CHECK FAILED: $f"; failed=1; fi
done
exit $failed
```

If the AI service itself is down (HTTP 500), the flow **fails** even with `optional: true`. Do not put AI
commands inside flows that gate a release unless you accept that dependency.

---

## 1 — `assertWithAI`

Takes a screenshot of the current screen and asks an LLM whether the natural-language assertion is true. Returns `pass` / `fail`.

**Use when:** The assertion requires reasoning about visual layout or dynamic content that has no stable element ID — OTP prompts, CAPTCHA, rendered chart labels, conditionally composed UI.

```yaml
# Minimal form — assertion string directly
- assertWithAI: "A 6-digit two-factor authentication input is visible"

# Map form — add optional: false to fail the flow on mismatch
- assertWithAI:
    assertion: "The checkout summary shows exactly 3 line items and a total amount"
    optional: false

# Multi-step example: login then assert OTP screen
- tapOn: "Sign in"
- assertWithAI:
    assertion: "An OTP prompt with space for 6 digits is visible on screen"
    optional: false
```

**Key rules:**
- Write assertions as declarative present-tense facts, not questions.
- Be specific — "3 line items" is better than "some items".
- Default `optional: true` lets the flow continue on failure; logs the result in the run report.
- Needs `MAESTRO_CLOUD_API_KEY`. The screenshot is sent to Maestro's API; there is no local-LLM option in 2.14.0.

---

## 2 — `extractTextWithAI`

Takes a screenshot and uses an LLM to extract a text value matching your query. Stores the result in `${aiOutput}` (or a custom variable).

**Use when:** You need a dynamically generated value from the screen to use in subsequent steps — CAPTCHA text, OTP codes, confirmation numbers, search result titles.

```yaml
# Simple form — query as a string, output goes to ${aiOutput}
- extractTextWithAI: "The CAPTCHA value shown on screen"
- inputText: ${aiOutput}

# Map form — custom output variable
- extractTextWithAI:
    query: "The order confirmation number"
    outputVariable: confirmationCode
    optional: false
- tapOn: "Track order ${confirmationCode}"

# Extract and assert: get search result title, tap it
- extractTextWithAI: "Title of the first search result"
- tapOn: ${aiOutput}
```

**Key rules:**
- Frame the query as "The [thing] shown/visible on screen."
- With the default `optional: true`, a failed extraction leaves the variable undefined, and `inputText: ${aiOutput}`
  types the literal word `undefined`. Use `optional: false`, then `assertTrue: ${confirmationCode}` to catch an empty result.
- Combine with `runScript` if you need to transform the extracted value.

---

## 3 — `assertNoDefectsWithAI`

Takes a screenshot and runs it through a pre-built LLM prompt that checks for common UI defects: text/elements clipped at edges, overlapping components, items not centered in containers.

**Use when:** You want a visual smoke check without writing per-element assertions. Add it after navigating to a screen you want to certify "looks correct."

```yaml
# Basic usage — add to any flow after navigation
- tapOn: "Settings"
- assertNoDefectsWithAI        # no trailing colon: `assertNoDefectsWithAI:` is a syntax error

# Explicit blocking mode
- assertNoDefectsWithAI:
    optional: false
```

**Output:** `ai-report-<flow>.html` and `ai-(<flow>).json` in the test-run folder (`~/.maestro/tests/<timestamp>/`, or `--test-output-dir`), with the full screenshot of each failing screen.

**Key rules:**
- Treat as a smoke check, not a pixel-perfect visual diff — it detects layout breakage, not minor spacing regressions.
- One invocation per screen state you want to certify; don't call it on every step.
- Needs `MAESTRO_CLOUD_API_KEY`, same as above.

---

## When to Use Which

| Scenario | Command |
|---|---|
| Assert something visually complex is present | `assertWithAI` |
| Read dynamic generated text for use in next step | `extractTextWithAI` |
| Certify a screen has no obvious layout defects | `assertNoDefectsWithAI` |
| Standard element is findable by ID/text/role | Use `assertVisible` / `assertTrue` instead |

---

## Configuration (AI Backend)

```bash
export MAESTRO_CLOUD_API_KEY=<key>     # or run `maestro login` once on a dev machine
maestro test flow.yaml
```

`MAESTRO_AI_API_KEY` is not read by the CLI, and OpenAI keys cannot be used directly.

To test your own flows without spending AI calls, point `MAESTRO_CLOUD_API_URL` at a local stub that answers:

- `POST /v2/find-defects` → `{"defects": []}` (pass) or `{"defects": [{"category": "assertion", "reasoning": "..."}]}` (fail)
- `POST /v2/extract-text` → `{"text": "ABC123"}`

---

## Sources
- [assertWithAI — Maestro Docs](https://docs.maestro.dev/reference/commands-available/assertwithai)
- [extractTextWithAI — Maestro Docs](https://docs.maestro.dev/reference/commands-available/extracttextwithai)
- [assertNoDefectsWithAi — Maestro Docs](https://docs.maestro.dev/api-reference/commands/assertnodefectswithai)
- [AI Features and MCP Server — DeepWiki / Maestro](https://deepwiki.com/mobile-dev-inc/Maestro/6.5-ai-features-and-mcp-server)
- [Advanced Maestro Testing: Event Validation & AI-Powered Test Generation — Trendyol Tech / Medium](https://medium.com/trendyol-tech/advanced-maestro-testing-event-validation-ai-powered-test-generation-0bb86f3ca481)
- Maestro 2.14.0 source, read and run for the false-pass section: [TestSuiteInteractor.kt](https://github.com/mobile-dev-inc/maestro/blob/cli-2.14.0/maestro-cli/src/main/java/maestro/cli/runner/TestSuiteInteractor.kt), [Orchestra.kt](https://github.com/mobile-dev-inc/maestro/blob/cli-2.14.0/maestro-orchestra/src/main/java/maestro/orchestra/Orchestra.kt), [ApiClient.kt](https://github.com/mobile-dev-inc/maestro/blob/cli-2.14.0/maestro-ai/src/main/java/maestro/ai/cloud/ApiClient.kt)
