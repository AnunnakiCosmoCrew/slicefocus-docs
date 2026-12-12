# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SliceFocus is a cross-platform time management app featuring a 24-hour radial schedule canvas and Pomodoro timer. It targets macOS, iOS, and Android from a single Flutter codebase, backed by a Java 21 / Spring Boot API on Google Cloud Run with Neon PostgreSQL.

**This repository (`slicefocus-docs`) contains project documentation only.** The app code lives in two separate repos.

## Production does not depend on a local machine

The founder's rule for every Luvita repository (2026-12-12): production is as independent of any
local environment as it can be. It is the Twelve-Factor App approach (all twelve factors, listed at
the end of this section) plus infrastructure as code.

Apply each point where it fits this repository. A static site, a library or an app that runs on
the user's own device has no live server, but its build and release still come from CI. Where a
point clashes with an older rule in this file, this section states the goal and the older rule
states today's setup: work towards the goal and don't break today's setup.

- Nothing that runs live needs the founder's Mac, an agent's workspace, or a file that only one
  machine holds.
- Build, test and deploy from the repository through CI (GitHub Actions). A deploy by hand from a
  laptop is the emergency path only, and each use is written down in the release's issue.
- Build once (a container image, or the stack's own artifact) and run that same build in every
  environment. Environments differ only in settings, never in code paths.
- Settings and secrets come from the environment and the hosting platform's secret store (Azure
  Key Vault on Azure, Secret Manager on Google Cloud, the platform's own secrets elsewhere), never
  from a file on one machine. Nothing secret is committed or logged.
- Cloud resources are created and changed from code kept in the repository (Bicep, Terraform or a
  script that is safe to run twice), not by hand in the portal. A step that still has to be done by
  hand is written down in the repository.
- Local development stays easy and is a copy of production for development, never a part of it.
- Where this repository still needs the founder's Mac today (a scheduled job, a token, a deploy by
  hand), that is a known gap, not the model: keep it working, add nothing new that needs it, and
  move it to CI when work touches it.
- A pull request that adds a step only one machine can do (a deploy or release by hand, a setting
  or secret in a local file, a path on one machine, a scheduled job on the Mac) says why in its
  body. The review treats a missing reason as a finding.

### The twelve factors here

All twelve Twelve-Factor rules, one line each for this repository. Where a line above already
says it, the list points there. This is a documentation repository; its only live part is the
public pages GitHub Pages builds from it, so the server factors say what holds here instead.

1. **Codebase:** this repository is the one home of SliceFocus's documents (ADRs, specs, legal
   pages); the app code lives in `SliceFocus` and `SliceFocusFE`, which link here instead of
   copying a document.
2. **Dependencies:** there is no package manifest; the public pages are built by GitHub Pages'
   Jekyll with the `minima` theme named in `_config.yml`. Nothing is assumed from the Mac.
3. **Config:** there are no secrets; the site's settings (`url`, `baseurl`, `exclude`) are in
   `_config.yml`.
4. **Backing services:** none; the documents describe the apps' services but attach to none.
5. **Build, release, run:** a commit on `main` is the release, and GitHub Pages builds the public
   pages from it (above). Nothing is edited by hand on the published site.
6. **Processes:** not a server here: the pages are static files and keep no state.
7. **Port binding:** not a server here: GitHub Pages serves the pages at the `url` and `baseurl`
   in `_config.yml`.
8. **Concurrency:** not a server here: GitHub Pages carries the load.
9. **Disposability:** not a server here: every page is a static file that any Pages server can
   serve at any time.
10. **Dev/prod parity:** what you read in the repository is the Markdown that Pages builds; the
    build adds only the theme and the `exclude` list from `_config.yml`.
11. **Logs:** not a server here: the repository keeps no logs, and each workflow's output is in
    its Actions run.
12. **Admin processes:** one-off tasks (a new ADR and its row in `adr/README.md`, a data export in
    `data/`, a legal page change) are commits from this repository, never an edit outside it.

## Repository Map

| Repo | Purpose | Push to main? |
|------|---------|---------------|
| `AnunnakiCosmoCrew/slicefocus-docs` (this repo) | ADRs, specs, roadmaps, audits, screenshots | Yes — direct push |
| `AnunnakiCosmoCrew/SliceFocus` | Spring Boot backend (Java 21, Cloud Run, Neon PostgreSQL) | No — branch + PR only |
| `AnunnakiCosmoCrew/SliceFocusFE` | Flutter frontend (macOS, iOS, Android) | No — branch + PR only |

## Git Workflow (Trunk-Based Development)

`main` is the single integration branch. All code changes land via short-lived feature branches and squash-merge PRs.

### Docs repo (this repo)

Documentation changes are committed and pushed directly to `main`. No branch or PR needed.

**Commit convention for docs changes:**

- Pure documentation (no linked issue): `docs: <description>` — e.g., `docs: ADR-040 adopt Drift for local persistence`
- Tied to a tracked GitHub Issue: `MER-N docs: <description>` — e.g., `MER-245 docs: add architecture diagram for push notifications`

### App repos (`SliceFocus` and `SliceFocusFE`)

**Never push directly to main** — always create a branch and PR, even for one-line changes.

#### Branch naming

| Repo | Pattern | Example |
|------|---------|---------|
| Backend | `mertyertugrul/mer-{N}-{slug}` | `mertyertugrul/mer-123-add-rate-limiting` |
| Frontend | `feature/mer-{N}-{slug}` | `feature/mer-290-live-activity-phase-advance` |

`{N}` is the GitHub Issue number (lowercase kebab slug).

#### Commit message format

`MER-{N} <type>[(<scope>)]: description`

Types: `feat`, `fix`, `chore`, `test`, `docs`, `refactor`

Examples:
- `MER-123 feat(domain): add user preferences schema and entity`
- `MER-298 fix(ci): pass NVD API key via env block`
- `MER-219 test: reproduce lock-screen timer regression`

#### Issue Workflow — Follow for Every GitHub Issue

1. **Add issue to the project board** if created via `gh issue create` (it does NOT auto-add): `gh project item-add 8 --owner AnunnakiCosmoCrew --url <issue-url>`.
2. **Set an estimate** (Fibonacci: 0, 1, 2, 3, 5, 8, 13) on the board's "Estimate" field. Bugs are `0`. Note: `gh` CLI refuses `--number 0` — use the raw `updateProjectV2ItemFieldValue` GraphQL mutation for bug estimates.
3. **Move ticket to "In Progress"** on the project board before writing any code.
4. **Create a feature branch** from latest `main` using the naming convention above.
5. **Implement and verify**:
   - Backend: `./mvnw verify` (all tests pass, coverage ≥ 80% unit / 70% component, Checkstyle clean)
   - Frontend: `flutter analyze --no-fatal-infos`, `dart format --set-exit-if-changed`, `flutter test`
6. **Commit** to the feature branch with a descriptive message referencing the issue number.
7. **Push and open a PR** with `Closes AnunnakiCosmoCrew/<repo>#NNN` in the body so the issue auto-closes on merge. Push and open the PR immediately after completing the task — do not wait for the user to ask.

> **Do NOT skip steps 1–3.** The project board must reflect the current state of work at all times.

#### Bug Fixes — Test-Driven Bug Fixing (TDBF)

When fixing a bug, the failing test that reproduces it must be written and committed *before* the fix. Two commits on the same branch:

1. **Red commit** — test that reproduces the bug. `flutter test` / `./mvnw test` will fail on this test by design; analyze/format/Checkstyle must still pass. Commit: `MER-{N} test: reproduce <bug description>`. Push before writing the fix so CI confirms the red path.
2. **Green commit** — the fix. All tests pass. Commit: `MER-{N} fix[(<scope>)]: <what the fix does>`.

#### Branch Protection

- Both app repos: `main` is protected by the `main-protection` ruleset (org on GitHub Team since 2026-10-06) — PR required, every review thread resolved (reply **and** explicitly resolve), linear history, no force-push or deletion; squash merge only and auto-delete head branches are repo settings. No approving review required (solo developer — Copilot provides automated review).
- Required checks (the ruleset, listed in `emirers/registry.yaml`): backend `verify` (PR Quality & Security) + `scan` (Semgrep SAST); frontend `analyze-and-test`.
- Locally, `git-guard.py` (Claude Code managed settings, from the private `emirers` repo) refuses `gh pr merge --admin`, a push to an app repo's `main`, and a merge with red, pending or skipped checks or open threads. This docs repo takes direct pushes (docs ruleset: no force-push or deletion only). Details: `emirers/README.md`.

## ADR Conventions

Architecture Decision Records live in [`adr/`](adr/). Number a new ADR one past the highest in `adr/`.

- **Filename**: `NNN-kebab-slug.md` (zero-padded to 3 digits, e.g., `042-new-decision.md`)
- **Template**: [`adr/template.md`](adr/template.md)
- **Index**: update [`adr/README.md`](adr/README.md) with a new row for every ADR
- **Linking**: reference ADRs from app repo comments/CLAUDE.md as `[ADR-NNN](https://github.com/AnunnakiCosmoCrew/slicefocus-docs/blob/main/adr/NNN-slug.md)`
- **Immutability**: once an ADR is accepted, mark superseded ones as `Superseded by ADR-NNN` rather than editing them

## Project Management

- **Issue tracking**: GitHub Issues on the app repos + [GitHub Projects board #8](https://github.com/orgs/AnunnakiCosmoCrew/projects/8) (migrated from Linear, March 2026)
- **Issue IDs**: `MER-N` (GitHub Issue numbers, not Linear IDs)
- **Issue location**: Backend and cross-stack issues live in `SliceFocus`; pure-FE issues live in `SliceFocusFE`; the project board aggregates both
- **Estimation**: Fibonacci story points (0, 1, 2, 3, 5, 8, 13) on the board's "Estimate" field; bugs are always `0`
- **Historical data**: Full Linear export (300 issues) available in [`data/`](data/) for velocity and analysis
- **Architecture decisions**: Documented as ADRs in [`adr/`](adr/) — consult ADRs before proposing changes to established patterns
