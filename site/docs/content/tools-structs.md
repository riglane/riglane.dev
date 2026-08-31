# Script tools & structs

Two mechanics carry most of riglane's reliability: **script tools** (a step calls code instead of improvising) and **structs** (a step's output is schema-checked before anything downstream may read it).

<div class="callout"><svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 3l1.9 4.6L18.5 9l-4.6 1.9L12 15.5l-1.9-4.6L5.5 9l4.6-1.4z M19 15l.9 2.1L22 18l-2.1.9L19 21l-.9-2.1L16 18l2.1-.9z" stroke-linejoin="round"/></svg><p>You don't have to write any of this by hand: the <code>/riglane-create-workflow</code> skill lets your agent author the workflow in conversation — it reads the engine's own textbook, so the format is always the installed version's. And the result is live in the <a href="?p=studio">Studio Editor</a>: watch it as a graph, validate it, keep editing it there.</p></div>

## Script tools — compute, don't improvise

A workflow declares its tools; the engine exposes them to the agent as callable MCP tools:

```yaml
tools:
  - name: lint_check                 # lowercase + underscores, no hyphens
    type: script
    command: "node .riglane/workflows/templates/my_workflows/<wf>/scripts/lint-check.mjs"
    description: "Run the lint check on given files"
    input_schema:
      type: object
      required: [files]
      properties:
        files: { type: string }
```

- The command runs **verbatim from the project root** — what you review is what executes. This literalness is deliberate: it is why a [catalog entry](/workflows/) can show every command before you install.
- Arguments arrive as `--key=value` flags *and* as JSON in `WORKFLOW_TOOL_ARGS` — parse whichever is easier.
- Anything deterministic belongs in a tool: date arithmetic, data fetching, rendering a report from a JSON artifact. The agent supplies judgment; the tool supplies facts. Hallucinated numbers are the failure mode this split exists to prevent.

## Declared is granted — absence is none

```yaml
steps:
  - name: analyze
    tools: [lint_check]     # this step may call lint_check — and only it
  - name: synthesize        # no tools: line → NO workflow tools at all
```

A step that calls a workflow tool must list it. Absent means none, never "all"; an unknown name is a **load error**, and an undeclared call is **refused at the call, on every host** — declaring is what grants, not what documents. (The harness's native tools — editing files, shell — are separate, and a step can deny those too, e.g. `deny: [shell]`.)

## Structs — the handoff contract

```yaml
structs:
  - name: result
    schema: structs/result.schema.yaml

steps:
  - name: implement
    outputs:
      - path: data/result.json
        struct: result
```

When the step finishes, the engine validates `data/result.json` against the schema **before the next step may start**. A malformed artifact stops the run at its source instead of propagating — "garbage in" gets caught at the boundary where it is still cheap. Between agents, a schema-checked file replaces a chat message: the downstream step reads a contract, not a vibe.

## See it real

The [market-thesis-review entry](/workflows/?id=market-thesis-review) in the catalog shows 19 script tools with their verbatim commands and 4 structs guarding every analyst handoff — the pattern above, at production scale.
