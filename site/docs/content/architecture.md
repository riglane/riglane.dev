# Architecture

For the curious: what actually runs where. You don't need this page to use riglane — it explains why the guarantees hold.

## The pieces

| Piece | What it is |
|---|---|
| **The engine** | an MCP server (`workflow_engine`) the agent host connects to; it owns the run state machine — step admission, gates, loops, routes, lanes, the cursor |
| **The tools server** | a second MCP server (`workflow_tools`) exposing the workflow's declared script tools, and only to the steps that declared them |
| **Hooks** | host-side guards wired by `riglane init`: the gate-check on step completion, a file guard over engine-owned files, a tool-call logger feeding the trace |
| **The Local API** | a token-gated localhost server: runs, traces, the Inbox answer endpoint, the Studio |
| **Adapters** | per-host wiring (Claude Code, Cursor, Codex, OpenCode, Copilot, Gemini) — different mechanisms, one behavior |

## The trust boundary

The agent is treated as capable but unreliable: it does the work inside a step, and *nothing else on its word alone*. Every claim that matters is checked by something that isn't an agent:

- a step is complete when the **engine's** gate passes — schema checks on declared outputs, script verdicts, a recorded human answer;
- a workflow tool call is allowed because the step **declared** it — an undeclared call is refused at the call;
- the trace is written by the engine and the hooks, not composed by the model;
- a human answer is recorded by the engine with who/what/when/channel — agents never relay it.

*Instruction is not guarantee* — every rule that must hold is enforced by construction, not by prompt.

## State lives on disk

A run is a directory: `manifest.json` (where the run is), `trace.json` (what happened), `data/` (declared outputs), the Inbox (questions and answers). Nothing essential lives in a chat window, which is why a run survives crashes, restarts, closed terminals and machine sleep — and why the launcher can supervise a headless run and re-attach it after a human answers hours later.

## One definition of everything

Where two components could disagree, riglane keeps a single source of truth: one supervision-state reader behind every "is it alive?" display, one version (read from `package.json`), one textbook (`workflow_learn`, shipped inside the engine so the docs an agent reads are the installed version's), one lock format for the catalog. Hand-maintained copies rot; the design names the property once and points everything at it.

## Source

The engine, CLI, templates and 3000+ tests: [github.com/riglane/riglane](https://github.com/riglane/riglane). MIT.
