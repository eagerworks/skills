# CI Speed — Python

| Job | Default | Replaces | Budget |
|---|---|---|---|
| Install & env | **uv** (`astral-sh/setup-uv` with `enable-cache: true`, `uv sync --frozen`) | pip, pip-tools, poetry install, virtualenv | setup < 15 s |
| Lint | **ruff check** | flake8 (+ plugins), pylint (partially), isort | < 1 s |
| Format | **ruff format --check** | black | < 1 s |
| Typecheck | pyright, or mypy with its cache (`.mypy_cache`) cached; dmypy locally | — | < 5 s with cache |
| Tests | **pytest** + **pytest-xdist** (`-n auto`) + **pytest-randomly** | serial pytest, nose | < 30 s per shard |
| Hooks | **hk**, or `pre-commit` if already in use and within budget | — | < 9 s |

## Install

- `uv.lock` committed; `uv sync --frozen` in CI. Cache the `.venv` itself keyed on `uv.lock` + Python version, seeded from the default branch, plus uv's own cache.
- Pin the Python version (`.python-version`) so the tool cache hits.

## Lint and format — ruff

- Side-by-side: map every flake8 plugin / pylint check in use to a ruff rule code; list the unmapped ones and keep the old tool *only for them* (rule 3).
- Turn on every rule set the codebase passes or `ruff check --fix` makes pass; record the remaining ignores with reasons in `pyproject.toml`.
- Black → ruff format: run both, diff; land the reformat as its own commit listed in `.git-blame-ignore-revs`.

## Tests

- `pytest -n auto` — workers = cores. `--dist loadfile` when fixtures are file-scoped.
- **DB per worker**: name the test DB from `PYTEST_XDIST_WORKER` (`gw0`, `gw1` …); Django's test runner and pytest-django do this automatically with `--create-db` on first run.
- **pytest-randomly** for random order; seed printed, reproduce with `pytest --randomly-seed=<n>`.
- Sharding across jobs: **pytest-split** with `.test_durations` generated on default-branch runs (`--store-durations`) and cached; final job checks every test file ran.
- `--durations=25` on default-branch runs to find files over 20 s.

## Selection

`pytest-testmon` maps tests to the code they execute; its database must come from a default-branch run. Rerun-everything inputs include `uv.lock`, `pyproject.toml`, `conftest.py` at any level, fixtures, and migrations.
