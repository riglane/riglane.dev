# Workflows

A workflow is a YAML file that declares **steps** and the **gates** between them. The key design decision: the engine — not the agent — owns the control flow. An agent can be brilliant inside a step; it cannot skip a step, reorder them, or stamp one complete when its gate failed. *Instruction is not guarantee* — so the rules live in the engine, not in the prompt.

<div class="callout"><svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 3l1.9 4.6L18.5 9l-4.6 1.9L12 15.5l-1.9-4.6L5.5 9l4.6-1.4z M19 15l.9 2.1L22 18l-2.1.9L19 21l-.9-2.1L16 18l2.1-.9z" stroke-linejoin="round"/></svg><p>You don't have to write any of this by hand: the <code>/riglane-create-workflow</code> skill lets your agent author the workflow in conversation — it reads the engine's own textbook, so the format is always the installed version's. And the result is live in the <a href="?p=studio">Studio Editor</a>: watch it as a graph, validate it, keep editing it there.</p></div>

## Where workflows live

```
.riglane/workflows/templates/
├── my_workflows/     ← yours — author here
├── predefined/       ← shipped, refreshed by `riglane update`
├── examples/         ← one small demo per mechanic (gates, lanes, routes, loops, inbox…)
└── community/        ← installed from the catalog, switched off until trusted
```

## The shape of a step

```yaml
steps:
  - name: implement
    subagent: true            # run in an isolated subagent with only its declared tools
    task: |
      What this step must do — the agent's brief.
    outputs:
      - path: data/result.json
        struct: result        # schema-checked before the next step may start
    gate:
      script: scripts/check.mjs   # a code verdict, not an opinion
      human: true                 # …and/or a person must sign off
```

Three kinds of gate, composable per step:

| Gate | Who judges | What it catches |
|---|---|---|
| **Structural** | the engine | a missing output, a malformed artifact — schemas checked byte-for-byte |
| **Script verdict** | your code | anything a script can test: builds, tests, invariants |
| **Human** | a person | the judgment call — delivered to the terminal, the [Inbox](?p=inbox), or both |

## Beyond a straight line

Steps compose into real control flow, still engine-owned: **parallel lanes** with a join barrier (independent work costs the wall-clock of its slowest member, not the sum), **conditional routes** (a decider script picks the branch — a deselected branch is skipped by the engine, not by an agent's good behaviour), and **loops** with a hard iteration ceiling. The [Try page](/try/) has a real workflow using all of it — open `market-thesis-review` in the editor and look at the graph.

## Author, validate, run

<div class="ways" data-tab="Projects" data-items="Run Workflow;Project Settings;Update (riglane update);Doctor (diagnose this project);Serve (Studio + Local API)" data-sel="Run Workflow" data-hint="Or author visually: the Studio Editor validates on save and regenerates the step files for you." data-cli="riglane validate-workflow .riglane/workflows/templates/my_workflows/<name>/workflow.yaml
riglane init-workflow <name>        # generate the per-step subagent files
/riglane-run-workflow <name>        # from your agent host"></div>

Everything about authoring is also teachable in place: agents (and you) can call `workflow_learn(topic=…)` — the engine ships its own textbook, so the knowledge is always the installed version's, never a stale copy.

## What a run leaves behind

Each run gets its own directory under `.riglane/local/workflow_runs/<run_id>/`: the **manifest** (where the run is), the **trace** (every step, tool call, gate verdict and retry), declared **outputs**, and the **Inbox** (every human question and its answer). State is on disk — a crashed or interrupted run resumes from its exact step, and the launcher supervises headless runs across restarts.
