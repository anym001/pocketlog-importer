# Contributing

This project mirrors PocketLog's branching and release model.

## Branching

```
feature/xyz ──PR──▶ dev ──(:dev image)──▶ PR ──▶ main ──▶ tag v* ──▶ release
```

- **`main`** — production-stable, protected. Updated **only** via a PR from `dev`.
- **`dev`** — integration/staging, protected. Pushing here publishes the
  `:dev` image to GHCR.
- **`feature/*`** — short-lived branches, **always** branched from `dev`.

Rules:

1. Branch from `dev`:
   ```sh
   git switch dev && git pull && git switch -c feature/xyz
   ```
2. Open the PR against **`dev`** (never directly against `main`).
3. CI (`test.yml`: ruff + pytest) must be green before merge.
4. A release is a PR `dev → main`; tagging `vX.Y.Z` builds and publishes the
   versioned image and a GitHub release.

`main` and `dev` should be protected by a ruleset (PR required, green checks,
no direct/force pushes) — a one-time GitHub setup.

## Image channels

| Tag | Meaning |
|---|---|
| `:dev` | latest `dev` push (mutable staging) |
| `:dev-<sha>` | immutable dev build |
| `:latest` | latest release |
| `:X.Y.Z` | versioned release |

## Security rebuilds

The latest release image (`:X.Y.Z` + `:latest`) is rebuilt in place when its
base image (`python:3.14-slim`) gets a new build upstream or Debian security
updates are pending inside the published image. `image-freshness.yml` checks
both (logic in [`anym001/ci-workflows`](https://github.com/anym001/ci-workflows);
dispatched externally because GitHub disables scheduled workflows in inactive
repositories) and dispatches `build.yml` with `VERSION=<release tag>` and
`REBUILD=true`:

- same code (checked out from the tag), fresh base image, `apt-get upgrade`,
  no layer cache;
- no test run (the tag already passed at release time; the reusable
  `test.yml` would test the dispatching branch, not the tag) and no new
  GitHub release;
- the tag keeps its version, only its digest changes — pulling the same
  `:X.Y.Z` again picks up the security fixes.

Manual rebuild: Actions → `build.yml` → *Run workflow* → `VERSION` = release
tag. The workflows take effect from `main`, i.e. after the next release PR.

## Local checks

Set up once:

```sh
python -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt && pip install -e .
```

Run before pushing — this is exactly what CI runs:

```sh
ruff check .
ruff format --check .
pytest -q
```

### Contract tests

`tests/integration/` runs the real pipeline against a real PocketLog container
and pins the import API contract (round-trip, dedup idempotency, per-row error
format, auth scopes). Requires Docker; excluded from the default `pytest -q`
run:

```sh
pytest -m integration                                          # released image
POCKETLOG_IMAGE=ghcr.io/anym001/pocketlog:dev pytest -m integration
```

CI runs them on every PR against the released image, and nightly against
`:latest` + `:dev` (`contract.yml`) to catch contract drift from the PocketLog
side before it is released.

## Conventions

- **Everything is English** — code, comments, YAML, docs, commit messages, logs.
- Python (version pinned in `docker/Dockerfile`), `ruff` for lint + format (`ruff.toml`).
- Pure parsing helpers (`pocketlog_importer/parsing.py`) take data as arguments and
  stay unit-tested; I/O and orchestration live in `pipeline.py` / `cli.py`.
- New bank → new parser module implementing `sniff` + `parse`, registered in
  `pocketlog_importer/parsers/__init__.py`, with a fixture-based test.
- Never log secrets (the API key); never commit a real `config.yaml` /
  `rules.yaml` or any bank data (see `.gitignore`).
