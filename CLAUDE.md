# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Advanced OpenVox" — a self-paced course on advanced module development and testing with [OpenVox](https://voxpupuli.org/openvox/), the sequel to "Using OpenVox". It is a static site built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) and published to GitHub Pages. This repo is course content, **not** a software project. It was converted from an older instructor-led Showoff slide deck ("Advanced Puppet", by Onyx Point).

This is the sibling of the `using-openvox` repo; a future reorg may merge or re-split the two (see that repo / project notes).

## Commands

```bash
python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
mkdocs serve            # live-reload preview at http://127.0.0.1:8000/
mkdocs build --strict   # static build into site/ (CI uses --strict; fails on broken links)
```

## Architecture

- **`mkdocs.yml`** is the source of truth: the `nav:` block defines chapter order and which pages appear.
- **`docs/`** holds one Markdown page per chapter (`tooling.md`, `data.md`, `templates.md`, `functions.md`, `module-development.md`, `testing.md`, `hands-on.md`, `next-steps.md`) plus `index.md`. Media lives in `docs/assets/`.
- **`.github/workflows/deploy.yml`** builds with `--strict` and deploys to GitHub Pages on push to `main`.
- Mermaid via the `pymdownx.superfences` custom fence (```` ```mermaid ````). Exercises use `!!! tip "Try it yourself"` admonitions.

## Branding & terminology rules

Rebranded from Puppet to OpenVox. Keep these consistent:

- **OpenVox** = platform/product/project, packages, repos, docs. **Puppet** stays for the *language/DSL*, the `puppet` command (there is no `openvox` executable), `.pp` manifests, and file paths (`/etc/puppetlabs`, `/opt/puppetlabs` are retained).
- **Module-development tooling: use `jig` + `voxbox`, never `pdk`.** `jig` ([github.com/voxpupuli/jig](https://github.com/voxpupuli/jig)) is a Go PDK replacement supporting `jig new module/class/defined_type/task/fact/function/provider`, `jig validate`, `jig test unit`, `jig build`, `jig release`. It has **no** `convert` or `bundle`. `voxbox` ([github.com/voxpupuli/container-voxbox](https://github.com/voxpupuli/container-voxbox)) is a container whose entrypoint is `rake` — used for the full test suite including acceptance (`pdk bundle exec rake beaker` → run the rake task in voxbox).
- Companion tools renamed in OpenVox docs: Facter → **OpenFact**, Bolt → **OpenBolt** (`facter`/`bolt` commands still work).
- "master" → "server"; drop Puppet Enterprise (PE) specifics.
- **Literal command output** in ```` ```console ```` blocks is kept verbatim — it may still say `puppet`/`puppet.com`.

## Documentation URL mapping

- `puppet.com/docs/puppet/latest/X.html` → `docs.openvoxproject.org/openvox/latest/X.html` (except `types/index.html` → `type.html`)
- `facter/latest/*` → `openfact/latest/*`; `bolt/*/*` → `openbolt/latest/*`
- `pdk/*` docs → dropped (replaced by the jig/voxbox repos)

Not every page exists on the OpenVox docs site — verify new doc links resolve (404 check); `--strict` only validates internal links.
