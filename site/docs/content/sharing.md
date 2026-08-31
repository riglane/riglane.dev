# Sharing workflows

A shared workflow is **someone else's code that will run on your machine** — riglane's catalog design starts from that sentence and never forgets it.

## Pointers, not uploads

A [catalog](/workflows/) entry does not contain the workflow. It **points** at the author's own repository, pinned to an exact commit, and carries `entry.lock.yaml` — a byte-locked inventory of everything the workflow can execute: every step, every script tool command verbatim, every bundled file with its content hash. The catalog CI regenerates the lock from the pinned commit and **rejects an entry whose lock differs from what was submitted** — the inventory cannot lie.

## Installing

<div class="ways" data-tab="Community" data-items="market-thesis-review   community   tools:19 deciders:6" data-sel="market-thesis-review   community   tools:19 deciders:6" data-keys="Enter open entry · i install · t trust · / filter · r reload" data-hint="Install runs the full CLI inspection with the typed-id confirmation — the TUI never skips the gate." data-cli="riglane search <query>
riglane add <id>"></div>

`add` fetches the entry from the live catalog, verifies **every byte** against the lock's hashes, shows you the full inventory — what each step does, which commands the tools run — and asks for a typed confirmation at a real terminal. Then the workflow lands **switched off**:

<div class="ways" data-tab="Community" data-items="market-thesis-review   installed · switched OFF" data-sel="market-thesis-review   installed · switched OFF" data-keys="t trust · Enter open entry · / filter" data-hint="The executable surface is shown once more before the switch flips." data-cli="riglane trust <id>"></div>

Trusting is a separate, deliberate act. Updating (`riglane update <id>`) moves to the entry's newer pinned commit and shows you the diff. A revoked entry is caught by the emergency brake (`revoked.json`) before anything is fetched.

## Publishing your workflow

1. Keep the workflow in your own public repository (the working copy and the publishable copy can differ only in tool paths — `my_workflows/` vs `community/`).
2. Generate the inventory from a clean checkout: `riglane catalog pack <dir>` → `entry.lock.yaml`.
3. Write `entry.yaml` — the id, summary, your honest description, the repo + pinned commit.
4. Open a PR against [riglane-catalog](https://github.com/riglane/riglane-catalog). CI validates the lock against your pinned commit; fork PRs run with a read-only token and no secrets — validation never executes contributed code, it only compares.

The [market-thesis-review](/workflows/?id=market-thesis-review) entry is the worked example: a twelve-role workflow, 19 script tools, all of it inspectable before a single byte lands on your machine.
