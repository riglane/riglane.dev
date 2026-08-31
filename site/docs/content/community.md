# Community workflows

The **Community** tab of the TUI — and the `community/` directory in your project — is where workflows written by other people live. This page is about working with them day to day: what you do, in what order, and why each gate exists.

## Why community workflows are different

A workflow you wrote runs with your full trust. A community workflow is **someone else's code that will run on your machine** — so riglane treats it differently at every stage:

- it lives in its own directory (`.riglane/workflows/templates/community/`), never mixed with `my_workflows/`;
- it arrives **byte-verified** against a signed inventory — what you inspected is what landed;
- it lands **switched off**, and stays off until you flip it on deliberately;
- your trust decision is **per machine** — it never travels through the repository to a teammate who hasn't reviewed anything. (`trusted.json` is gitignored by design.)

## The lifecycle

### 1 — Find

<div class="ways" data-tab="Community" data-items="market-thesis-review   community   tools:19 deciders:6" data-sel="market-thesis-review   community   tools:19 deciders:6" data-keys="Enter open entry · i install · / filter · r reload" data-hint="The browser view of the same catalog lives at riglane.dev/workflows — counts of script tools and deciders are visible before you open anything." data-cli="riglane search <query>"></div>

The risk is visible in the list itself: how many script tools, how many deciders. Open an entry to read both halves — what the author *says* it does, and what it *can execute* (generated from the lock, not from prose).

### 2 — Install (and actually read the screen)

<div class="ways" data-tab="Community" data-items="market-thesis-review   community   tools:19 deciders:6" data-sel="market-thesis-review   community   tools:19 deciders:6" data-keys="i install (full inspection + typed-id confirm)" data-hint="The TUI hands installation to the same CLI flow — the inspection screen and the typed confirmation are never skipped." data-cli="riglane add <id>"></div>

`add` fetches the entry, verifies **every byte** against the lock's content hashes, then shows the full inventory: each step's brief, each tool's verbatim command. The confirmation is typed (the workflow's id, at a real terminal) because a reflexive Enter is not a decision. Nothing runs yet — the workflow lands off.

### 3 — Trust

<div class="ways" data-tab="Community" data-items="market-thesis-review   installed · switched OFF" data-sel="market-thesis-review   installed · switched OFF" data-keys="t trust" data-hint="Trust is per machine — a teammate reviews and trusts on their own." data-cli="riglane trust <id>"></div>

Trusting shows the executable surface once more and flips the switch. Why a second step? Because installing is often exploratory — you want to read the files, maybe diff the tools — and *"I looked at it"* and *"I let it run"* deserve to be different moments.

### 4 — Run, update, retire

Once trusted, a community workflow runs like any other: `/riglane-run-workflow <id>` from your agent host, or **Projects → Run Workflow** in the TUI. Later:

- `riglane update <id>` moves to the entry's newer pinned commit **and shows you the diff** before anything changes — an update is a new trust decision, not an automatic pull;
- a revoked entry is stopped by the catalog's emergency brake (`revoked.json`) before anything is fetched;
- deleting the workflow's directory removes it; the trust record dies with the machine-local store.

## Rehearsing before you publish

Authors get the same machinery in reverse: **`l` — install from a local entry directory** rehearses the full install experience against your not-yet-published entry, and **`p` — publish** walks preflight → lock generation → entry checklist. When it's ready, see [Sharing workflows](?p=sharing) for the pull request flow.

## The one-sentence model

> Browse freely, install skeptically, trust deliberately, update consciously — and the engine makes each of those a separate, inspectable act.
