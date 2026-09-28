Repo-specific companion to **[Release Process](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Release-Process)**, which has the
branch model, squash rules, CHANGELOG format, semver guide and tagging convention. Read
that first; this page only records what is different here.

| | |
| --- | --- |
| Branches | `develop` (default), `main` |
| Release branch form | `release-<version>` — e.g. `release-4.16.0` |
| Tag form | `v4.16.0` |
| Latest release | v4.16.0 |
| Version source of truth | **two**: `manual_jb/content/_config.yml` (manual) and `restapi/data.json` (API reference) |
| Published as | Docker images `incore/doc/incore` and `incore/doc/api` → tools.in-core.org |
| CI publish trigger | push to `main` / `develop` / `release/*` / any tag |

## Two versions, not one

This repository publishes **two independent artifacts with two independent versions**:

| Artifact | Version read from | Image |
| --- | --- | --- |
| IN-CORE manual (Jupyter Book) | `manual_jb/content/_config.yml` | `incore/doc/incore` |
| REST API reference (Swagger) | `restapi/data.json` | `incore/doc/api` |

CI computes cascading tags from each independently. Bump whichever actually changed — the
API reference version should track `incore-services`, not the manual.

## Docker tags by branch

| Branch | Tag |
| --- | --- |
| `main` | `latest` + cascading version tags |
| `develop` | `develop` |
| anything else | the branch name, version `testing` |

## Before releasing

- Build from clean — Jupyter Book caches aggressively and a stale `_build` hides
  breakages:
  ```bash
  cd manual_jb
  jupyter-book clean content
  jupyter-book build content
  ```
- **Run the example notebooks against the release being documented.** After a pyincore
  release this is the main job: notebooks under `manual_jb/content/notebooks/` are the
  de-facto integration test for the whole platform.
- Per [CONTRIBUTING.md](https://github.com/IN-CORE/IN-CORE/blob/main/CONTRIBUTING.md),
  documentation contributions do not require unit tests — but a release still requires the
  book to build with no errors.

## Watch out

Release branch naming switched from `release/3.8.0` to `release-4.0` partway through this
repo's history. The workflow triggers on `'release/*'` only, so pushes to `release-4.16.0`
do not build. Same problem as [incore-ui](https://github.com/IN-CORE/IN-CORE/wiki/incore-ui).
