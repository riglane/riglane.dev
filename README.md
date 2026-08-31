# riglane.dev

The [Riglane](https://github.com/riglane/riglane) website: landing page, docs,
the Studio demo, and the workflow catalog browser.

A static site — the committed `site/` directory IS the deployed artifact, there
is no build step. GitHub Pages serves it via `.github/workflows/pages.yml`.

The workflow catalog **data** does not live here. It lives in
[riglane/riglane-catalog](https://github.com/riglane/riglane-catalog); the
deploy clones that repository and copies its served JSON (`catalog/v1/`,
`revoked.json`) into the artifact. Site and catalog stay independently
publishable: a catalog change cannot break the site, a site change cannot
break the catalog.

To publish a workflow to the catalog, see the
[riglane-catalog README](https://github.com/riglane/riglane-catalog#readme) —
contributions happen there, not here.
