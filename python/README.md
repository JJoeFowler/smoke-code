# Python

This folder holds the repository's Python project, once it has one: its `pyproject.toml` and `uv.lock`, its source under `src/`, and its tests under `tests/`. CI's Python job starts as soon as `python/pyproject.toml` exists, and is skipped until then.

The rules are in [STYLE.md](../STYLE.md) and [Python style](../docs/style/python.md); [CONTRIBUTING.md](../CONTRIBUTING.md#running-the-checks) has the commands CI runs. Replace this file with the project's own README when the project is added.
