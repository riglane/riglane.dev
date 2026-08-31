# The Inbox & human gates

Some steps need a person: approve the plan, sign the decision, pick a direction. In riglane that need is **structural, not polite** — a human-gated step *waits*, and nothing downstream runs until the answer arrives. The Inbox is how that waiting works when you are not staring at a terminal.

![The Inbox: a human-gate question card with choices; answers arrive from the Studio, your own app via webhook, or a terminal dialog — all through the one Local API endpoint; the recorded answer resumes the run.](figures/inbox-card.svg?v=2)

Three surfaces can *show* the question — the Studio, your own app, the terminal — but every answer travels through the **one Local API endpoint**, and the engine records it before the run moves. (This exact card, live: [the demo's Messages tab](/try/tools/workflow-studio.html?project=riglane-trader&section=messages).)

## What it is

Every run has a durable inbox — the question and the answer are **engine-owned artifacts**: who answered, what, when, through which channel. The engine is the sole writer; agents never compose, relay or record an answer themselves. That makes an approval auditable: the signature is on the decision artifact, not in a chat scrollback.

## Choosing the channel

The channel is configured per human question:

```yaml
gate:
  human: true
  human_channel: external    # terminal (default) | external | both
```

| Channel | The question appears | Best for |
|---|---|---|
| `terminal` | in the agent host, as a native dialog | you're at the keyboard anyway |
| `external` | in the Inbox only | unattended runs, runs launched from an app |
| `both` | both places — first answer wins | the common default for long runs |

The same setting works on loop and route deciders (`loop_back.when`, `routes.when`), so "should we iterate again?" can be a durable question too.

## Where you answer

Answers travel through the project's **local server** — the only way in. Anything that shows the question ultimately answers through that one endpoint:

- **Workflow Studio → Messages** — the pending questions across your runs, with the verified decision artifacts inline, and Accept/Reject buttons. ([See it live in the demo.](/try/tools/workflow-studio.html?project=riglane-trader&section=messages))
- **Your own app** — configure an **inbox webhook** and the engine POSTs each question as a self-contained envelope (`{message, respond: {url, token}, run}`); the app shows it in its own UI and POSTs the answer back. This is how a page can say "WAITING FOR YOU" with real Approve/Reject buttons.
- **The terminal** — on `terminal`/`both`, the engine renders its own native host dialog from the stored structure.

If no server can come up for an `external` question, the engine **refuses to post it** rather than store a question with no way back — a parked-forever run is the failure mode this design exists to prevent. `riglane serve` in the project hosts the answer endpoint.

## The waiting is durable

A run holding a human question survives a closed terminal, a machine going to sleep, a crash. Answer it hours or days later and the run resumes from exactly that step — the launcher supervises headless runs and re-attaches them after an answer. A rejection isn't a dead end either: it returns to the step with your feedback instead of discarding the work.

> The whole pattern in one sentence: **the agent proposes, the engine holds, the person disposes** — and all three leave evidence.
