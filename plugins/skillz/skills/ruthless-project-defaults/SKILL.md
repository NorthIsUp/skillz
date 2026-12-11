---
name: ruthless-project-defaults
description: When choosing an unspecified stack for a new Python project.
---

# New Python project defaults

Use these preferences **one decision at a time**, not as an install list.
Check the request, project instructions, template, dependencies and CI first.
Skip choices they settle, including choices implied by the framework. A new
Django service uses Django's ORM, not a second stack. A new endpoint or test
in an existing repo is not a new project. Don't use these defaults as review
criteria or to justify a migration.

[new-project](../new-project/SKILL.md) owns scaffolding.
[ruthless-python](../ruthless-python/SKILL.md) owns Python standards, including
Pydantic models and validation.

## Library defaults

- `pydantic-ai` — LLM agents, tool calls, structured outputs.
- `we-love-matchbox` — typed guards (`TypeGuard`/`TypeIs`) and regex value patterns for `match` cases (ruthless-python Rule 6).
- `fastapi` — HTTP API. Async-native, pydantic-native. Routes take and return pydantic models; the OpenAPI schema in the docs _is_ the schema in the code. When using Tortoise, pair with the derived schemas below — never hand-write a parallel `BaseModel` for an endpoint that returns a DB row. See [FastAPI](../ruthless-python/references/fastapi.md).
- `tortoise-orm` — async ORM. Use `tortoise.contrib.pydantic.pydantic_model_creator` to derive pydantic schemas straight from the ORM models, so the same source of truth covers both the DB row and the API/tool schema. See [Pydantic](../ruthless-python/references/pydantic.md).

## Async and testing

**Reach in this order, and stop at the first rung that covers it:**

1. **Native structured concurrency** — `asyncio.TaskGroup`, `ExceptionGroup` / `except*`, `asyncio.timeout`. Stdlib, no dependency, and what every reader already knows.
2. **`asyncstdlib`** (`import asyncstdlib as a`) — async `itertools` / `functools` / builtins: `a.map`, `a.filter`, `a.zip`, `a.islice`, `a.cached_property`, `a.lru_cache`. Reads exactly like its sync counterpart, which is the point.
3. **`anyio`** — when you need what the stdlib lacks: memory object streams, `to_thread` / `from_thread`, cancel-scope nuance, or trio compatibility.
4. **The rest of `asyncio`** — primitives with no equivalent above (`Queue`, `Semaphore`, `Event`, loop internals).

Two rungs both work → take the higher one. See [async examples](../ruthless-python/references/async.md).

**Paths are `anyio.Path`.** There's no stdlib async `pathlib`, so this is rung 3 by default, not by exception. Same API as `pathlib.Path`, awaitable: `await p.read_text()`, `await p.exists()`, `async for child in p.iterdir()`. Plain `pathlib.Path` is fine for pure path algebra that never touches the disk (`/` joins, `.name`, `.suffix`, `.parent`) and in sync-only code; the moment a path is read, written, stat'd, or globbed from async code, it's `anyio.Path`.

**Tests are pytest; async tests use anyio.** No bare `asyncio` in tests,
no `unittest`. Use `@pytest.mark.anyio` (or set `anyio_mode = "auto"`).
Don't enable competing auto modes. Don't mock async iterators — use
`asyncstdlib`.

## Type checker setup

Apply only to open choices. When using `NorthIsUp/template-python` as a
starting point, check its current settings first.

- Set Pyright's `typeCheckingMode = "strict"`, plus `reportImplicitOverride`, `reportMissingTypeStubs`, and `reportUnnecessaryTypeIgnoreComment` as errors, and `enableTypeIgnoreComments = false` so every suppression names its rule.
- Add ty beside pyright: `[tool.ty.rules] all = "error"`, `[tool.ty.analysis] respect-type-ignore-comments = false`, run with `ty check --error-on-warning`.
- Both checkers run from hk, on pre-commit and pre-push, and in CI through the same hk step, so local and CI can't disagree. Strict from the first commit is cheap; turning it on later means a sweep.

## Tooling

- **Ruff is the formatter and the linter.** `ruff format` for formatting, `ruff check` for linting — one tool, one config. Not `black`, not `flake8`, not `isort`, not `pylint`. No formatting or style opinions in this skill or in code review; ruff decides. Configure rules in `[tool.ruff.lint]` in `pyproject.toml`; don't ship `# noqa` lines without an inline reason.
- **Pyright and ty are the type-checkers, both strict.** Not mypy, not pytype. Pyright enforces `ruthless-python` Rules 1, 2, 3, and the exhaustiveness of Rule 6; ty catches `Any` leaking into typed code (`unsound-assignment`, `unsound-return-statement`) that pyright strict lets through. Configure pyright with `typeCheckingMode = "strict"` and ty with `all = "error"`, and treat warnings as errors in both. The pyright checks that matter most: `reportUnusedCoroutine`, `reportMissingTypeStubs`, `reportUnknownArgumentType`, `reportUnknownMemberType`, `reportImplicitOverride`.
- **Run them through hk: `ruff format && ruff check --fix && pyright && ty check`.** Ruff does formatting and style; pyright and ty do correctness. hk is the canonical entry point on commit, push, and in CI.
