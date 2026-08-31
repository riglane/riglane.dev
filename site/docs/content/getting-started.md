# Getting started

riglane turns an AI coding agent from "a chat that edits files" into a **process you can trust**: workflows are declared as explicit steps, hard gates stand between them, and every run leaves a trace you can prove. It runs on the agent host you already use — Claude Code, Cursor, Codex, OpenCode, GitHub Copilot or Gemini CLI — with **identical behavior on every host**. No LLM API key: your harness is the model.

![Anatomy of a run](figures/run-anatomy.svg?v=6)

## Install

Node.js 20.10+ and npm, then:

```
npm install -g riglane
```

Verify with `riglane --version`. Later, the package itself updates like any global npm tool:

```
npm update -g riglane
```

## The TUI

Everything below can be driven from the interactive TUI. Start it by running `riglane` **with no arguments** in any terminal (`riglane ui` is the same thing):

```
riglane
```

Four tabs — **Projects · Tools · Community · Settings** — cover initializing and updating projects, running workflows, browsing the community catalog, doctor and status. Every "riglane ui" panel in these docs shows where in that menu the action lives; the CLI tab next to it is the scriptable equivalent.

## Set up a project

<div class="ways" data-tab="Projects" data-items="my-app        ok  ·  ~/code/my-app;+ Add project… (initialize here)" data-sel="+ Add project… (initialize here)" data-hint="The init form detects the agent hosts installed on this machine and pre-selects them." data-cli="cd /path/to/your/project
riglane init ."></div>

This seeds the workflow infrastructure (`.riglane/`), installs adapter files for every agent host detected on your machine (`.claude/`, `.cursor/`, …), wires the MCP servers and hooks, and registers the project. **Restart your agent host afterwards** — hosts read MCP servers and skills once, at startup.

## Run your first workflow

From your agent host:

```
/riglane-run-workflow gate-hook-check
```

`gate-hook-check` is a self-test workflow that proves the gates actually fire in your setup. Or drive everything from the **TUI** — just run `riglane` with no arguments: initialize and update projects, run workflows, check doctor and status, all from menus.

While a run is going, open the **Workflow Studio** (`riglane serve`, or the trace viewer link the run prints) to watch it live: every step, tool call and gate verdict, as it happens. You can taste that experience right now, without installing anything, on the [Try page](/try/).

## The two-layer update

First the package (`npm update -g riglane`), then each project:

<div class="ways" data-tab="Projects" data-items="Run Workflow;Project Settings;Update (riglane update);Doctor (diagnose this project);Serve (Studio + Local API)" data-sel="Update (riglane update)" data-keys="Enter action menu · D doctor · U bulk update all" data-hint="Doctor lives in the same menu — it flags a project that drifted behind the installed package." data-cli="npm update -g riglane        # 1. the package: engine, CLI, templates
cd /path/to/your/project
riglane update .             # 2. each project: refresh installed templates"></div>

`riglane doctor` tells you when a project has drifted behind the installed package — a drifted project is the most common cause of "the docs show a feature my editor doesn't have".

## Where to go next

- [Workflows](?p=workflows) — declare steps, put gates between them, run them anywhere.
- [The Inbox & human gates](?p=inbox) — how a run waits for a person, durably.
- [The catalog](/workflows/) — install a shared workflow and see exactly what it can execute first.
