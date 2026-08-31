# The Studio

Every riglane project ships its own **Workflow Studio** — a local page for the three things you actually do with workflows: author them, watch them run, and answer them. No cloud, no account; it serves from your project directory.

> Want to click around one right now? The [Try page](/try/) hosts the Studio loaded with a real project, frozen mid-run.

## Opening it

<div class="ways" data-tab="Projects" data-items="Run Workflow;Project Settings;Update (riglane update);Doctor (diagnose this project);Serve (Studio + Local API)" data-sel="Serve (Studio + Local API)" data-hint="The same server hosts the Inbox answer endpoint and the Local API." data-cli="riglane serve"></div>

It prints the Studio URL (token-gated, localhost-only). Runs also print a direct trace-viewer link as they start, and apps built on riglane — like the [market-thesis demo](https://github.com/todor-rusev/riglane-trader) — embed the same views.

## The three sections

### Editor

The workflow as a **graph**: steps, gates, parallel lanes with their join barrier, conditional routes, loops. Three synchronized views — Graph, Form, YAML — over the same file; Validate runs the full structural check, Check & Save writes only when it passes. The Tools and Structs tabs list what the workflow declares — which is exactly what its steps can be granted, nothing more.

### Traces

Every run, live or finished. A run's trace shows each step with its status, tool calls, gate verdicts and retries; parallel lanes render as lanes; a human-gated step waiting for sign-off says so instead of pretending to be complete. A spinner marks a run whose owner process is alive — the Local API tells "dead" from "thinking".

### Messages

The Inbox across your runs: every pending human question with its verified decision artifacts inline, and the Accept/Reject controls that actually answer it. Answered questions stay on record — who, what, when, through which channel. See [The Inbox & human gates](?p=inbox) for how delivery works.

## One definition of "alive"

The Studio, the `GET /api/runs.json` endpoint, the run screen and the trace spinner all read the **same supervision state** — manifest, inbox and owner-process liveness. When one of them says a run is waiting, they all do; there is no second opinion to drift.
