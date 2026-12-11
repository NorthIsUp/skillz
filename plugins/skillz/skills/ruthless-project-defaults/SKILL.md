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

## Pick only what the project needs

| Open decision                            | Preference                                                                                                                                                 |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTTP API                                 | [FastAPI](../ruthless-python/references/fastapi.md) with typed request and response models.                                                                |
| Async persistence                        | [Tortoise ORM](../ruthless-python/references/pydantic.md#tortoise-orm--pydantic-database-models); derive compatible schemas instead of duplicating fields. |
| LLM agents                               | [Pydantic AI](../ruthless-python/references/pydantic.md#pydantic-ai-agent-shape) for typed tools and outputs.                                              |
| Typed container guards or regex patterns | `we-love-matchbox` when ordinary class patterns and type guards aren't enough.                                                                             |
| Async helpers                            | Start with the standard library. Consider `asyncstdlib` for iterator recipes and AnyIO for streams, cancellation scopes, async paths or Trio support.      |
| Tests                                    | pytest. For async tests without a selected plugin, use AnyIO's pytest plugin with `@pytest.mark.anyio`. Don't enable competing auto modes.                 |
| Formatting and lint                      | Ruff for both.                                                                                                                                             |
| Type checking                            | Strict Pyright and ty. Treat warnings, unused suppressions and missing type information as errors.                                                         |

For a new checker setup, use Pyright's `typeCheckingMode = "strict"`,
`reportImplicitOverride`, `reportMissingTypeStubs`, `reportUnusedCoroutine`
and `reportUnnecessaryTypeIgnoreComment`. Disable blanket ignores with
`enableTypeIgnoreComments = false`. For ty, use `[tool.ty.rules] all = "error"`,
`[tool.ty.analysis] respect-type-ignore-comments = false` and `ty check --error-on-warning`.
Use the same checks locally and in CI; see [ruthless-hk](../ruthless-hk/SKILL.md)
for hook configuration.
