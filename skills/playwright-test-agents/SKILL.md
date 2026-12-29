---
name: playwright-test-agents
description: |
  Playwright's official three-agent workflow for AI-assisted test creation and maintenance:
  Planner (explores the app, writes a Markdown test plan), Generator (converts the plan to
  executable .spec.ts files, verifies selectors live), and Healer (reruns failing tests,
  distinguishes regression from drifted locator, proposes repairs). Use when you want to:
  bootstrap E2E test coverage with AI from a running app, auto-fix selector drift without
  manually debugging, or understand the official Playwright agentic test workflow.
  Triggers on: "playwright test agents", "playwright init-agents", "playwright planner generator healer",
  "playwright ai test generation", "playwright ai test workflow", "playwright agent setup".
---

# Playwright Test Agents (Planner / Generator / Healer)

Playwright ships three official AI agents (v1.56+) that work as a **pipeline**: the Planner
explores the running app and writes a test plan, the Generator converts it to `.spec.ts` files,
and the Healer auto-repairs failing tests. All three are MCP-backed agent definitions — they
run inside your AI coding tool (Claude Code, VS Code Copilot, etc.).

---

## Prerequisites

- Playwright **v1.56+** (`npm install --save-dev @playwright/test`)
- A running local dev server (agents browse it live)
- A MCP-compatible coding tool: Claude Code, GitHub Copilot (VS Code), or OpenCode

---

## One-time Setup

```bash
npx playwright init-agents --loop=claude     # Claude Code
npx playwright init-agents --loop=vscode     # GitHub Copilot in VS Code
# other loops: codex, copilot, opencode, vscode-legacy
# --project <name>  project to use for the seed test    -c <file>  config file
# --prompts         also write prompt templates (.claude/prompts/ for Claude)
```

Files created by `--loop=claude` (checked on 1.66.1):

```
.claude/agents/playwright-test-planner.md
.claude/agents/playwright-test-generator.md
.claude/agents/playwright-test-healer.md
.mcp.json          ← playwright-test server: npx playwright run-test-mcp-server
specs/README.md    ← test plans go in specs/
seed.spec.ts       ← seed test, created only if missing
```

Always pass `--loop`. Without it, 1.66.1 writes the GitHub Copilot files (`.github/agents/`).

⚠ **`--loop=claude` overwrites `.mcp.json`**: other MCP servers configured there are lost. It also overwrites edits
to the agent files. An existing `seed.spec.ts` is kept. Regenerate after every Playwright upgrade, in this order:

```bash
git status --short .mcp.json .claude   # must be clean, so git can restore it
npm i -D @playwright/test@latest && npx playwright init-agents --loop=claude
git diff .mcp.json .claude             # put your other servers and custom rules back
```

Keep project rules in `CLAUDE.md` rather than in the agent files, so they survive regeneration.

---

## The Three Agents

### 1 — Planner

**What it does:** Browses the running app as a user would, captures the interaction flow, and writes
`specs/<flow>.md` with numbered scenarios, steps, and expected outcomes.

**Invoke:**

```
// In your coding agent (e.g. Claude Code):
"Use the Playwright Planner to explore the checkout flow and write a test plan."
```

**Output — `specs/<flow>.md` (example):**

```markdown
## Scenario 1: Guest checkout with valid card
1. Navigate to /products
2. Click "Add to cart" on "Widget Pro"
3. Click cart icon → "Proceed to checkout"
4. Fill shipping form (name, address, zip)
5. Enter card number 4242424242424242, exp 12/28, CVV 123
6. Click "Place order"
Expected: Order confirmation page with order number visible

## Scenario 2: Checkout with invalid card
...
```

**Tips:**
- Give the Planner a one-paragraph description of the app and the flow to cover.
- Let it run uninterrupted — it opens a real browser and navigates live.
- Review the plan before passing it to the Generator; edit any steps that shouldn't be automated.

---

### 2 — Generator

**What it does:** Reads `specs/<flow>.md`, generates `.spec.ts` files, and runs each scenario live in
a browser to verify that selectors and assertions work before saving.

**Invoke:**

```
"Use the Playwright Generator to create tests from specs/<flow>.md."
```

**Output:** executable `*.spec.ts` files seeded from your `seed.spec.ts`, using
`getByRole`, `getByLabel`, `getByText` locators verified against the live page.

**What makes it different from Codegen:** The Generator verifies selectors by actually performing
each interaction — it won't emit a selector that doesn't work on the running app. Codegen records
without validation.

---

### 3 — Healer

**What it does:** Runs the tests (`test_run`), debugs each failure (`test_debug`) using page snapshot, console and
network, edits the test, and repeats until it passes. If the error persists and it is highly confident the test
is correct, it marks the test `test.fixme()` with a comment describing what happens instead.

**Invoke:**

```
"Use the Playwright Healer to fix the failing tests. Do not change assertions or expected values; report them instead."
```

⚠ **The Healer may change assertions.** Its shipped instructions include "Fixing assertions and expected values",
and tell it to ask no questions and "do the most reasonable thing possible to pass the test". A real regression can
therefore come back as a green test with a new expected value. Treat its output as a proposal:

```bash
git diff -U0 -- '*.spec.ts' | grep -E '^[-+].*(expect|toHave|toBe|toContain|toMatch)'  # every hit needs a human reason
git diff -U0 -- '*.spec.ts' | grep -E '^\+.*test\.(fixme|skip)'                        # every hit needs a bug ticket
```

⚠ **`test.fixme` keeps CI green.** A run with one fixme and one passing test reports "1 skipped, 1 passed" and
exits 0, so a confirmed bug disappears unless you check for new fixmes.

---

## End-to-End Workflow

```
1. Start dev server:   npm run dev   (or your equivalent)
2. Plan:               "Planner: explore the registration flow"
                        → produces specs/<flow>.md
3. Review:             Edit specs/<flow>.md if needed (remove or clarify steps)
4. Generate:           "Generator: create tests from specs/<flow>.md"
                        → produces registration.spec.ts
5. Run:                npx playwright test registration.spec.ts
6. Heal (if failures): "Healer: fix failing tests in registration.spec.ts"
7. Commit:             tests/ directory → PR
```

Estimated first-time coverage for a typical 5-scenario flow: **~15–30 minutes end-to-end**.

---

## Decision Table: Agents vs Other Test Creation Methods

| Method | When to use |
|---|---|
| **Playwright Agents** (this skill) | Greenfield coverage: app is running, no tests exist yet |
| `playwright-mcp-server` | AI navigates the app for exploratory/ad-hoc tasks; not generating tests |
| `self-healing-test-automation` | Existing suite with selector drift; AI repair via Anthropic SDK |
| `playwright-bdd-gherkin` | Team uses Gherkin + product owners write scenarios |
| Manual authoring + POM | Fine-grained control over test structure; large existing suite |

---

## Anti-Patterns

```
❌  Running the Generator without reviewing the test plan first
    → Agent may generate tests for flows that shouldn't be automated (e.g., payment with real card)

❌  Invoking the Healer for every red test automatically
    → It may rewrite the assertion, or mark a real regression test.fixme() (CI stays green). Review every diff

❌  Forgetting to regenerate agents after a Playwright version bump
    → Agents encode the version's tool schema; stale agents may use deprecated tools

✓  Keep specs/<flow>.md in version control — it's the spec artifact, not a temp file
✓  Seed file (seed.spec.ts) controls imports/fixtures across all generated tests — customize it
```

---

## Sources

- Files, options, overwrite behaviour and agent instructions: generated locally with `init-agents` from [@playwright/test 1.66.1](https://www.npmjs.com/package/@playwright/test/v/1.66.1)
- [Test agents docs source](https://raw.githubusercontent.com/microsoft/playwright/main/docs/src/test-agents-js.md)
- [Playwright Test Agents — official docs](https://playwright.dev/docs/test-agents)
- [Playwright Agents: Planner, Generator and Healer in Action — DEV Community](https://dev.to/playwright/playwright-agents-planner-generator-and-healer-in-action-5ajh)
- [Playwright Test Agents Guide 2026 — TestDino](https://testdino.com/blog/playwright-test-agents)
- [Playwright Test Agents — qaskills.sh guide](https://qaskills.sh/blog/playwright-test-agents-planner-generator-healer-guide)
- [Playwright Agents in Action — TestMu AI](https://www.testmuai.com/blog/playwright-agents/)
