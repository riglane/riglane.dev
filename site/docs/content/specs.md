# Specs & the spec guard

An agent starts every session from a blank slate. Decisions you already made — "the edit field must show an error past the limit", "exit code 7 means NVRAM failure" — simply don't exist for the next context, so the system degrades gradually and invisibly. The spec guard gives the agent **long-term memory for rules**.

## Behavioral specs

A spec is a Markdown file with explicit requirements, each carrying a severity:

| Severity | Meaning |
|---|---|
| **MUST** | violating it is a bug |
| **SHOULD** | violating it is a warning |
| **MAY** | context — good to know |

A spec can describe anything worth remembering: a component (`EditField`), a subsystem (`recovery`), a protocol or convention (`exit-code`, `error-handling`). Specs live in `.riglane/specs/`; a **registry** links each spec to the files that implement it.

## The guard

When an agent edits a file that a spec covers, the guard puts that spec's requirements **into the context of that change** — the rules arrive at the moment they can be violated, not in a document nobody reopens. It works the same on every host, and in chat you can pin a rule explicitly with `[spec::EditField]`.

## Where specs come from

Write them by hand, or extract them from documentation with the shipped `doc-spec-extraction` workflow: it reads a source document, drafts candidate requirements, walks them past a **human gate** (you curate what becomes a rule), validates and commits. A `spec-audit` workflow checks the existing set against the code, and `registry-sync` keeps the file links honest.

## Scopes — when one project serves several contexts

If your project has one context, do nothing — everything works in an implicit `generic` scope. When one codebase serves several integrations or variants, each with its *own* version of the same concepts, scopes keep them apart:

```
.riglane/specs/
├── generic/        # applies everywhere
├── aurora/         # one integration's rules
└── vega/           # the other's
```

Each scope has its own directory, its own registry, and an **active scope** per machine (`/scope-set aurora`). Workflows that write specs resolve the active scope and are *blocked* from writing into another scope's directory — the collision and the semantic bleed are prevented structurally, not by care.

```
/scope-add vega "Vega integration (SDK-B 2.1)"
/scope-set vega
/run-workflow doc-spec-extraction --source docs/vega/framework-api.md
```
