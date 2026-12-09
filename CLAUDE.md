# CLAUDE.md — TaoStudio

_Last verified: 2026-12-06._

TaoStudio is the Tao Studio public website: a static HTML/CSS/JavaScript site with no build, served from the `gh-pages` branch under the custom domain in `CNAME` (taostudio.org).
Owner: team taolimited (`orbital.yaml`). There is no seated Commander, so the Admiral assigns the reviewer.

## Build, test, run, ship
- Build: none. There is no package manager and no build step in the repo. CI builds nothing; there is nothing to build locally.
- Run: open an HTML page in a browser. No server is needed.
- Test: `node scripts/check-local-refs.mjs .` lists local references to missing files. Some predate the gate; `scripts/check-new-missing-refs.sh <base-commit>` fails only on new ones.
- Pipeline: `.gitlab-ci.yml` has one job, `check:local-refs`, run on merge request events and on pushes to `gh-pages`.
- Ship: branch `agent/<seat>/<issue>-<slug>`, open an MR into `gh-pages`, get the pipeline green, merge. Pages serves `gh-pages` (per the `.gitlab-ci.yml` header), so a merge there goes live.
- Cluster: none. `orbital.yaml` has `delivery.live: none`, so there is no Argo CD application or namespace.

## Layout and traps
- Pages: `index.html`, the top-level `*.html` pages, `course-*.html`, and `locations/*.html`.
- Assets: `css/` (Bootstrap, `css/fontawesome`, `css/style.css`), `js/`, `images/`, `fonts/`, `plugins/`.
- Images are webp and png in the tree. No image-format rule is recorded in this repo.
- `CNAME` must never be deleted or changed.
- `js/sweetalert2/` is vendored upstream code, excluded from Renovate. Do not edit it.
- `plan.md` and `notes` are working notes, not specs. `plan.md` still cites an older CLAUDE.md.
- `.claude/skills/comfyui` is a repo-local skill.

## Decisions that bind it
- No ADRs in this repo. The `orbital.yaml` schema follows launch-sequence ADR 0016 (DroidOpsInc/launch-sequence).
- `protection: []`: the repo declares no databases or volumes.

## Standards
- Fleet standards: `~/.claude/CLAUDE.md`. Ownership statement: src/hyperharness/prompts/ownership.md in hypervoid/hyperharness. Neither is copied here.
