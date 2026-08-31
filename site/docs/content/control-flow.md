# Lanes, routes, loops

A workflow is rarely a straight line. riglane gives you three composable control-flow mechanics — and all three are **engine-owned**: the engine evaluates the conditions, moves the cursor, resets or injects steps; the orchestrating agent only obeys the returned actions. An agent cannot "decide" to skip a branch or stop a loop early, because the decision was never its to make.

<div class="callout"><svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 3l1.9 4.6L18.5 9l-4.6 1.9L12 15.5l-1.9-4.6L5.5 9l4.6-1.4z M19 15l.9 2.1L22 18l-2.1.9L19 21l-.9-2.1L16 18l2.1-.9z" stroke-linejoin="round"/></svg><p>You don't have to write any of this by hand: the <code>/riglane-create-workflow</code> skill lets your agent author the workflow in conversation — it reads the engine's own textbook, so the format is always the installed version's. And the result is live in the <a href="?p=studio">Studio Editor</a>: watch it as a graph, validate it, keep editing it there.</p></div>

| Mechanic | Direction | The engine… | Use when |
|---|---|---|---|
| **Lanes** | forward, simultaneous | runs *all* defined lanes concurrently, joins at a barrier | independent work — pay the slowest lane, not the sum |
| **Routes** | forward, alternative | picks *one* route (or none) and injects its steps | triage: hotfix vs full review, per-item paths |
| **Loop back** | backward | repeats an earlier slice, under a hard iteration budget | test cycles, refine-until-done |

## Lanes — simultaneous

```yaml
- name: gather
  lanes:
    join:
      require: all            # the barrier: nothing after runs until every lane is done
    define:
      - id: research
        steps: [ ... ]        # a full linear segment — loops, routes, tools all work inside
      - id: review
        steps: [ ... ]
```

A lane is a complete workflow segment scoped to itself. The join is the point where the wall-clock story changes: five independent analysts cost the slowest one. In the [Try demo](/try/) the `market-thesis-review` graph fans out into five lanes right after `configure` — open it and look.

## Routes — one of several

```yaml
- name: triage
  outputs: [ { path: data/triage.json, struct: triage } ]
  routes:
    when:
      script: "node .../pick_route.mjs"   # a decider script yields the route id
      human: true                          # …or a person picks (Inbox-capable)
    define:
      - id: hotfix
        steps: [ ... ]
      - id: full_review
        steps: [ ... ]
```

The chosen route's steps run as ordinary steps in the same run and trace. A deselected route is skipped **by the engine**, not by an agent's good behaviour — which is why "run only the analysts I picked" is a guarantee, not a hope.

## Loop back — repeat, with a ceiling

```yaml
- name: report                 # declared on the LAST step of the cycle
  loop_back:
    to: design-scenario        # backward only
    max_iterations: 20         # required — a hard engine budget, anti-runaway
    when:
      script: "node .../has_more.mjs"
      human: true
```

To loop, **every** configured decider must say loop; the first "proceed" moves the workflow on. Deciders come in three flavors — a script verdict, a semantic question, a human decision (deliverable to the [Inbox](?p=inbox)) — and the iteration ceiling is a literal number the engine enforces no matter what anyone decides.

## They compose

A step may loop until done and *then* route. Lanes may contain routes and loops inside each lane. The order inside `step_complete` is fixed and engine-owned: gate pass → loop decision → route decision — a failed step never evaluates either.
