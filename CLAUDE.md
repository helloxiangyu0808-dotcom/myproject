# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project overview

`myproject` is a minimal Python package skeleton (currently a starter scaffold, not a developed application). It uses a `src/` layout and is built with [Hatchling](https://hatch.pypa.io/). Python 3.8+ is supported.

The public surface is a single `hello()` function returning `"Hello, World!"`. Treat this repo as a starting point: when adding real functionality, extend the structure described below rather than restructuring it.

## Repository layout

```
.
├── pyproject.toml          # Build config (hatchling), deps, tool config
├── README.md               # User-facing install/usage docs
├── src/
│   └── myproject/
│       └── __init__.py     # Package entry point; exports __version__, hello()
└── tests/
    ├── __init__.py
    └── test_main.py        # pytest tests, import from myproject
```

- **`src/` layout**: code lives under `src/myproject/`. Always import as `from myproject import ...`, never via relative paths from the repo root. This requires an editable install before tests will resolve imports.
- **Tests** live in `tests/` (sibling to `src/`, not nested inside the package) and use plain `pytest` discovery (`test_*.py`, `test_*` functions).

## Development workflow

Install (editable, with dev extras) before doing anything else:

```bash
pip install -e ".[dev]"
```

Common commands:

```bash
pytest                       # Run the test suite
black src tests              # Format
ruff check src tests         # Lint
ruff check --fix src tests   # Lint with autofix
mypy src                     # Type-check
```

`black`, `ruff`, `mypy`, and `pytest` are all declared as dev dependencies in `pyproject.toml` but have no project-specific configuration yet — they run with defaults. If you add config (e.g. `[tool.ruff]`, `[tool.mypy]`), put it in `pyproject.toml`.

## Conventions

- **Type hints**: the existing `hello() -> str` is annotated. Match that style — annotate function signatures.
- **Docstrings**: module and function docstrings use triple-quoted one-liners (see `src/myproject/__init__.py`). Keep them short.
- **Version**: `__version__` lives in `src/myproject/__init__.py` *and* in `pyproject.toml`. Bump both together.
- **License/author metadata** in `pyproject.toml` is placeholder (`Your Name`, `yourusername`) — leave it unless the user asks to fill it in.
- **No comments by default**. The existing code has none beyond docstrings; follow suit.

## Adding code

- New modules go under `src/myproject/` (e.g. `src/myproject/foo.py`), exposed via `__init__.py` if they're part of the public API.
- New tests go under `tests/` as `test_<thing>.py`, importing from `myproject`.
- New runtime dependencies → `[project].dependencies` in `pyproject.toml`. New dev-only deps → `[project.optional-dependencies].dev`.
- After dependency changes, re-run `pip install -e ".[dev]"`.

## Git workflow

- Default branch: `main`.
- Feature work happens on dedicated branches; this session is on `claude/claude-md-docs-qrP87`.
- Don't push to branches other than the one assigned for the task, and don't open PRs unless explicitly asked.
