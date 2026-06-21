# Python Stack Reference

## Gate levels

| Level | Command | When to use |
|---|---|---|
| `quick` | `pytest -q` | After each atomic task (fast feedback) |
| `full` | `pytest && ruff check .` | After a logical group of tasks |
| `build` | `pytest && ruff check . && mypy . && black --check .` | Before marking a feature complete |

Always run the gate in the project root. Exit code 0 = green. Non-zero = red (fix before continuing).

---

## Tool contracts

### pytest
- Tests live next to the code they test (co-location): `src/module.py` → `src/test_module.py`
  OR in a top-level `tests/` directory — follow the existing project convention.
- Every new behavior gets at least one test before the task is marked done.
- Run with `-q` for quick gate, without flags for full/build gate (shows full output on failure).

### ruff
- Config lives in `pyproject.toml` or `ruff.toml`. Follow existing project config.
- Common auto-fixable issues: `ruff check . --fix` (run manually; never auto-fix in RED phase).
- Do not suppress rules with `# noqa` unless there is a concrete reason. Document it.

### mypy
- Run from project root: `mypy .`
- Honor existing `mypy.ini` / `pyproject.toml` `[tool.mypy]` config. Do not weaken settings.
- If the project has no mypy config, use strict mode: `mypy --strict .`
- New code must pass mypy before the build gate is considered green.

### black
- Run with `--check` in gate (read-only, exit 1 if formatting differs).
- To format: `black .` (run manually during development, not automatically by the skill).
- Config in `pyproject.toml` `[tool.black]`. Follow existing line-length settings.

---

## Project layout conventions

```
<project>/
  src/
    <package>/
      __init__.py
      <module>.py
      test_<module>.py   # co-located tests (if project uses co-location)
  tests/                 # alternative: top-level tests dir
  pyproject.toml         # single source of truth for tool config
  ruff.toml              # optional: ruff-specific config
```

### FastAPI conventions
```
<package>/
  main.py               # FastAPI app factory, router registration, lifespan
  api/
    routers/            # one file per domain
    dependencies/       # Depends() factories
  services/             # business logic, no HTTP
  schemas/              # Pydantic I/O models
  models/               # DB models (SQLAlchemy / Beanie / etc.)
  core/
    config.py           # Settings via pydantic-settings
    database.py         # DB session factory
```

### Pydantic v2 patterns
```python
from pydantic import BaseModel, Field, model_validator
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    secret_key: str = Field(min_length=32)
    model_config = SettingsConfigDict(env_file=".env")
```

---

## Package manager neutrality

The skill never prescribes pip/uv/poetry. Always use the bare command names:
- `pytest` (not `python -m pytest` unless the project's README says so)
- `ruff check .`
- `mypy .`
- `black --check .`

The user's environment resolves these to the right binary.

---

## Conventional Commits (proposed, never executed)

Prefixes aligned to repo `.cz.toml`:
`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `ci`

Format: `<type>(<scope>): <imperative summary>`

Examples:
- `feat(auth): add JWT refresh token endpoint`
- `fix(users): handle missing profile on first login`
- `test(payments): add edge cases for zero-amount transactions`

The skill **proposes** the message after each task completes. The user runs `git commit` manually.
