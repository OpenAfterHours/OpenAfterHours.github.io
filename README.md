# OpenAfterHours.github.io

Landing page for the [OpenAfterHours](https://github.com/OpenAfterHours) organisation.
Live at <https://openafterhours.github.io>.

Open-source tooling for the boring half of finance that protects the public but
rarely makes the slide deck — written by engineers, for engineers, in the small
hours.

## Active projects

| Project | What it does | Built with |
| --- | --- | --- |
| [rwa_calculator](https://github.com/OpenAfterHours/rwa_calculator) | UK Credit Risk RWA engine for CRR (Basel 3.0) and Basel 3.1 (PRA PS1/26) — Standardised, F-IRB, A-IRB, Slotting. | Python · Polars · marimo |
| [RWA Filer](https://openafterhours.github.io/rwa_calculator/rwa-filer/) · [PyPI](https://pypi.org/project/rwa-filer/) | Validate UK regulatory returns against published Bank of England rules and build XBRL filing packages. A standalone package in the RWA Calculator repository. | Python · Polars · XBRL |
| [bothybook](https://github.com/OpenAfterHours/bothybook) | Give AI agents shared team memory in a synced folder. Save and find handovers, decisions and guidance, with citations back to the source files. | Python · MCP · Markdown |
| [moonlit](https://github.com/OpenAfterHours/moonlit) | Bundles a uv-managed project (or whole workspace) into a single self-contained zipapp per PEP 441 — no installer, no host venv. | Python · uv · zipapp |
| [mooring](https://github.com/OpenAfterHours/mooring) | Git-free marimo notebook sharing over the GitHub API — pull, edit and push shared notebooks with no git installed (just Python 3.12+), plus an opt-in AI copilot limited to schema and code, never your data. | Python · marimo · GitHub API |
| [watchfire](https://github.com/OpenAfterHours/watchfire) | Static analysis for UK financial regulatory citations — annotate functions with CRR articles or PRA rules and check them in CI against a versioned rulebook snapshot. | Python · CRR · PRA Rulebook |
| [curfew](https://github.com/OpenAfterHours/curfew) | Local-first dependency and module-boundary checking for Python — enforce import architecture, validate declared dependencies, catch uv workspace leakage, and render offline dependency graphs. | Python · static analysis · uv |
| [kedge](https://github.com/OpenAfterHours/kedge) | Turns manual Excel processes into reviewable, reproducible marimo notebooks — analyse, plan, scaffold, and reconcile a conversion against Excel&apos;s cached values. | Python · Excel · marimo · Polars |
| [abeam](https://github.com/OpenAfterHours/abeam) | A focused terminal workspace for AI coding sessions — host Claude Code, Codex, Copilot, or another CLI agent alongside live git, files, shell, notes, and queued work. | Rust · PTY · terminal UI |

## This site

Static HTML/CSS/JS — no build step. Pushing to `main` deploys via GitHub Actions
(`.github/workflows/deploy.yml`) using the official Pages actions.

### Local preview

```sh
python -m http.server 8000
# then open http://localhost:8000
```

### Layout

```
index.html                    Single-page landing
assets/css/tokens.css         OpenAfterHours design tokens (shared across org)
assets/css/landing.css        Page-specific styles + responsive rules
assets/js/main.js             Typewriter, cursor parallax, tap-to-flip
assets/img/                   Logo + icon
.github/workflows/deploy.yml  Pages deploy
```

### First-time Pages setup

In **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**.
The workflow handles everything from there.
