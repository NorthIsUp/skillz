---
name: ruthless-python
description: |
  Modern Python best practices for any Python code in this workspace —
  writing, editing, reviewing, or designing. Use this whenever touching
  a `.py` file: it sets the bar for typing (100% typed, no bare `Any`),
  data modeling (pydantic first), control flow (`match` over
  `isinstance`), and concurrency (async-native, `TaskGroup`). Also fires
  for related phrases like "make this more Pythonic", "type this
  properly", "clean up this Python", "add types", "async this", or
  reviewing a pull request that changes Python code.
paths:
  - "**/*.py"
---

# Ruthless Python

The standing bar for Python in this workspace. Declarative: each rule
states _what_ good code looks like and _why_, so the principle applies
to cases the rule doesn't literally cover.

## The bar

- **Rule 1 — 100% typed.** Every signature, every attribute, every return. No untyped `def`, no implicit `Any` from a missing annotation. `**kwargs` is `**kwargs: Unpack[SomeTypedDict]` (PEP 692) whenever the keys are known, so every keyword is checked at the call site. Pyright and ty clean, both strict.
- **Rule 2 — `Any` is effectively banned.** Use it only when it is unambiguously the correct type, not the convenient one: a value that genuinely passes through untouched and could be anything, never one you then read, index, or call. An untyped third-party value is not that case — write a stub or validate it with pydantic at the boundary. `object` is the honest spelling for "anything, and I won't touch it without narrowing". Every `Any` carries a one-line comment saying why nothing narrower is correct.
- **Rule 2a — `cast` and suppression comments need the user's approval.** `cast(...)`, `# type: ignore`, `# pyright: ignore[...]`, and `# ty: ignore[...]` assert something the checker could not prove, so they are a last resort, not a fix. First exhaust the honest routes: narrowing (`isinstance`, `match`, `assert`, `TypeGuard`/`TypeIs`), a correct annotation or generic, pydantic validation at the boundary, official stubs, a local stub, or an upstream stub fix. If one is still needed, stop and ask the user, naming the exact diagnostic and what you tried. An agent never grants itself this. Once approved, keep it to one place (a single typed helper rather than 15 call sites), name the rule it silences, and give it a one-line reason. Configure both checkers to error on an unused suppression, so a stale one can't outlive its cause.
- **Rule 3 — Never return `list[Any]` or `dict[str, Any]`.** That's a missing type, not a type. Define a pydantic model (or a `TypedDict`) and return that. See `references/typing.md`.
- **Rule 4 — Every class that carries state is a pydantic `BaseModel`.** That covers I/O boundaries (HTTP, queue, file, LLM tool call, config), internal value objects, and equally stateful context managers, accumulators, scopes and service objects: "it isn't data" is not an exception. Non-field state (a `ContextVar` token, a lock, a client) goes in a `PrivateAttr`; a field whose type is third-party gets `model_config = ConfigDict(arbitrary_types_allowed=True)`. A plain `class X:` with no base is only for a `Protocol`/ABC, an `Exception`, an `Enum`, or a framework base the class must subclass (a Django `Model`, a ninja `Router`). A wrapped list, dict, or scalar is a `RootModel[T]`. Use `@dataclass` only where pydantic isn't a dependency. JSON input is parsed straight into its model with `Model.model_validate_json(raw)`, never `json.loads` followed by dict access. Plain dicts are not a data model. See `references/pydantic.md`.
- **Rule 5 — Methods live on the model, not in utility modules.** Behavior on an existing model belongs on that model; construction of another model belongs on the resulting model. Don't write `def _normalize_email(user: User) -> str` in a `helpers.py`; write `User.normalize_email(self) -> str`. Behavior belongs with the data it operates on. Reasons it matters:
  - Discoverability: `user.<TAB>` shows what a `User` can do; grepping `helpers.py` does not.
  - Refactor safety: renaming the field updates call sites via the type checker; loose utility functions silently rot.
  - Polymorphism: subclasses / discriminated unions can override; free functions can't.

  Exceptions (rare, deliberate):
  - The function legitimately operates on two unrelated types at the same level (`def merge(a: A, b: B) -> C`).
  - It's a pure constructor / parser that returns the model from raw input — that's a `@classmethod` (e.g., `User.from_row`), not a free function.
  - It's a cross-cutting concern with no natural owner (logging, tracing). Even then, prefer a method on the cross-cutting object (`tracer.span(...)`) over `do_traced(thing)`.

  Not exceptions (each still needs the method):
  - "It matches the module's existing pattern." Existing code is followed only where it agrees with this skill.
  - "It keeps layer X free of Y." The method goes on the owning type in the layer that knows Y, not in a free function.
  - "It's a context manager" / "it's not data." See Rule 4.
  - "A one-use helper isn't worth a method."

  The only owner-less case is a third-party type we can't add methods to, and it carries a one-line comment naming that type.

  Example:

  ```python
  # Bad
  def calculate_total(order: Order) -> Money: ...
  def is_expired(token: Token) -> bool: ...
  def to_row(user: User) -> UserRow: ...

  # Good
  class Order(BaseModel):
      def total(self) -> Money: ...

  class Token(BaseModel):
      def is_expired(self) -> bool: ...

  class UserRow(BaseModel):
      @classmethod
      def from_user(cls, user: User) -> Self: ...
  ```

- **Rule 5a — Construction belongs to the resulting model.** When a function parses, normalizes, groups, or summarizes inputs into a model, make it a named `@classmethod` on the model it returns: `Source.from_record(...)`, `Review.from_sources(...)`, `ReviewList.from_records(...)`. Use instance methods for behavior on an existing instance; use collection models for behavior requiring the whole collection. Choose ownership by the invariant being enforced and the result being constructed, not merely the first argument's type. The classmethod's name says what it builds from: `from_<input>` (`Order.from_row`) or, for a factory built from flags, `for_<purpose>`. A bare `of`, `make`, `create` or `new` names nothing.

  Reuse existing canonical models and schemas before introducing another representation. Derive unchanged fields through the framework's supported schema mechanism, with an explicit field allowlist at API boundaries. Declare only genuinely additional or transformed fields. Keep database querying in the model's manager/queryset and transport concerns in thin handlers; pure constructors should not fetch their own inputs.

  Moving a free function into a class is insufficient if it still duplicates an existing domain rule. Find the canonical owner and consolidate the implementation there.

  The Rule 5 "not exceptions" apply here too: a constructor written as a free function is a finding whatever the reason given.

- **Rule 6 —** `match` **over** `isinstance` **chains.** Pattern matching declares the _shape_ of the data; an `isinstance` ladder hides it in imperative branches. Convert any three-arm `isinstance` chain. Use `assert_never(x)` in the catch-all so the type checker flags missing variants.

  ```python
  match event:
      case Click(x=x, y=y):     ...
      case KeyPress(key=key):   ...
      case Scroll(delta=delta): ...
      case _:                   assert_never(event)

  match event.mode:
      case "open": ...
      case "closed":...
      case _: ...

  ```

  When a class pattern can't express the check (element types, JSON shape, a regex), put a typed guard in the case: a function returning `TypeIs[T]` (or `TypeGuard[T]` when `T` isn't a subtype of the input) narrows the subject in the body, where a bare `bool` helper doesn't. Reach for `we-love-matchbox` first: `is_list_of` / `is_dict_of` and friends for containers, `is_json_object` / `is_json_array` for decoded JSON, and `ReFullmatch` / `ReSearch` as regex value patterns. Write your own guard only when it has none.

  ```python
  from we_love.matchbox import ReFullmatch, is_list_of

  class Ticket:
      key = ReFullmatch(r"(?P<team>[A-Z]+)-(?P<number>\d+)")

  match value:
      case list() as ids if is_list_of(ids, int): ...   # ids: list[int]
      case Ticket.key: team = Ticket.key["team"]  # str | None
      case _: ...
  ```

- **Rule 7 — Async-native. I/O is `async` wherever the library allows it.** Every network call, file read, subprocess, sleep, and DB query is awaited; a sync I/O call in async code is a bug unless a comment names why no async path exists. `TaskGroup` is the default concurrency primitive — never `asyncio.gather`, raw `create_task`, threads, or `concurrent.futures` without a specific reason in a comment.

  **Reach in this order, and stop at the first rung that covers it:**

  1. **Native structured concurrency** — `asyncio.TaskGroup`, `ExceptionGroup` / `except*`, `asyncio.timeout`. Stdlib, no dependency, and what every reader already knows.
  2. **`asyncstdlib`** (`import asyncstdlib as a`) — async `itertools` / `functools` / builtins: `a.map`, `a.filter`, `a.zip`, `a.islice`, `a.cached_property`, `a.lru_cache`. Reads exactly like its sync counterpart, which is the point.
  3. **`anyio`** — when you need what the stdlib lacks: memory object streams, `to_thread` / `from_thread`, cancel-scope nuance, or trio compatibility.
  4. **The rest of `asyncio`** — primitives with no equivalent above (`Queue`, `Semaphore`, `Event`, loop internals).

  Two rungs both work → take the higher one. See `references/async.md`.

  **Paths are `anyio.Path`.** There's no stdlib async `pathlib`, so this is rung 3 by default, not by exception. Same API as `pathlib.Path`, awaitable: `await p.read_text()`, `await p.exists()`, `async for child in p.iterdir()`. Plain `pathlib.Path` is fine for pure path algebra that never touches the disk (`/` joins, `.name`, `.suffix`, `.parent`) and in sync-only code; the moment a path is read, written, stat'd, or globbed from async code, it's `anyio.Path`.

- **Rule 8 — Succinct, low-magic.** Prefer comprehensions, model declarations, and stdlib iter tools over hand-rolled loops. Avoid metaclasses, dynamic class creation, monkeypatching, clever decorators. Some magic (descriptors, `__init_subclass__`, pydantic validators) earns its keep — pick it deliberately, never by default.
- **Rule 9 — Tests are pytest; async tests use anyio.** No bare `asyncio` in tests, no `unittest`. Use `@pytest.mark.anyio` (or set `anyio_mode = "auto"`). Don't mock pydantic models — construct them; that's what they're for. Don't mock async iterators — use `asyncstdlib`. See "Testing" below.

- **Rule 10 — Never `pickle`. Serialize through pydantic.** `pickle.loads` on anything you didn't produce is arbitrary code execution, and even when the input is trusted the format is unversioned: the blob embeds a class path and an instance `__dict__`, so renaming the class, moving the module, or adding a field breaks every stored value with no migration path and no error until load. A pydantic model gives you a validated schema, JSON on the wire, and a place to put a version tag:

  ```python
  class CachedProfile(BaseModel):
      v: Literal[2] = 2          # bump on a breaking change; old readers reject loudly
      user_id: int
      display_name: str

  blob = profile.model_dump_json()
  profile = CachedProfile.model_validate_json(blob)   # rejects a v1 blob instead of silently decoding it wrong
  ```

  Same rule for the calls that pickle without saying so: `shelve`, `dill`, `joblib`, `pandas.to_pickle`, `numpy.load(allow_pickle=True)`, `torch.save` of a whole model. Cross-process handoff is JSON or a real format (Parquet, Arrow, safetensors). What a framework does inside its own storage layer isn't your problem — this is about the serialization _you_ write.

- **Rule 11 — Time is `datetime`, `date`, `timedelta` — never a bare `str` or number.** A duration typed `int` doesn't say whether it's seconds or milliseconds, and a timestamp typed `str` doesn't say whether it's ISO, epoch, or naive-local; both only fail once, in production, far from where the unit was decided. Keep the rich type as the internal representation and convert at the edge that demands a primitive:

  ```python
  FIVE_MINUTES = timedelta(minutes=5)
  cache.set(key, value, ttl=FIVE_MINUTES.total_seconds())   # convert at the boundary, once

  class Job(BaseModel):
      started_at: datetime          # not `str`, not an epoch int
      timeout: timedelta = timedelta(seconds=30)
  ```

  - Arithmetic then reads as arithmetic (`deadline = started_at + timeout`), pydantic parses and serializes both directions for free, and the type checker catches a seconds/milliseconds mix that no amount of naming discipline would.
  - Datetimes are timezone-aware (`datetime.now(UTC)`, never `utcnow()`); a naive one needs a comment saying whose clock it is.
  - If an int or str is required for API compatibility, the name carries the unit (`datetime_iso`, `epoch_ts`, `epoch_ms`, `timeout_seconds`, `ttl_ms`).

- **Rule 12 — Use `inspect.cleandoc` for every triple-quoted string literal outside docstrings.** Indent the string body within its enclosing code block. `cleandoc` removes the common indentation and trims leading and trailing blank lines while preserving relative indentation. Leave docstrings as plain literals so Python recognizes them.

  ```python
  from inspect import cleandoc

  def foo() -> str:
      return cleandoc("""
          hi
          ho
      """)
  ```

  Use ordinary quoted strings for one-line text. If a fixture or golden output needs exact whitespace, encode it explicitly with escapes in adjacent quoted strings.

- **Rule 13 — Every module explicitly declares its public interface with `__all__`.** List the names callers may rely on, including intentional re-exports; everything else is internal. This applies to every Python module, including package `__init__.py` files. A module with no public interface declares `__all__ = []`. Keep the list explicit and update it when the supported interface changes; do not generate it from `globals()` or expose imported dependencies by accident. `__all__` documents the supported contract and controls wildcard imports; it does not prevent explicit imports of internal names. A package's public exports go through its `__init__.py` and its `__all__`, and nowhere else: no central `module_exports.py` registry, no `exports.py`/`public.py` side module. A second list of exports drifts from the package, and callers can't tell which one is the contract.
- **Rule 14 — Names say what the value is, and booleans read as a question.** A name, private `_` ones especially, names the thing in its role, not its type or a verb: `_current_request_run = HttpRequest()`, not `_run`. A boolean starts with a verb that makes it a yes/no question: `is_request_active`, `has_local_context`, `can_retry`, `should_flush`, not `active`, `local_context` or `retry`. It asks the positive question: `is_ready` and `use_cache`, never `is_not_ready` or `disable_cache`, so a negation reads `not is_ready` rather than a double negative. Collections are plural (`users`, not `user_list` or `data`) and mappings are `<value>_by_<key>` (`user_by_id`). No abbreviations beyond universal ones (`id`, `url`, `db`): `request` and `config`, not `req`, `cfg`, `tmp` or `mgr`. Functions and methods are verbs, attributes and properties are nouns: `load_user()`, not `user()`; a `total` property, not `get_total`. Never shadow a builtin: `user_id` and `kind`, not `id`, `type`, `list`, `input` or `hash`. The type stays out of the name, since the annotation carries it (`users: list[User]`, not `users_list`), unless the type word is the action: `list_users()`, `to_dict()`, `as_set()`. Loop variables name the item (`for order in orders`); `x` and `i` belong only inside a one-line comprehension.

## Library defaults

Reach for these first; don't introduce alternatives without a reason:

- `pydantic` — data models, settings, validation.
- `pydantic-ai` — LLM agents, tool calls, structured outputs.
- `we-love-matchbox` — typed guards (`TypeGuard`/`TypeIs`) and regex value patterns for `match` cases (Rule 6).
- `fastapi` — HTTP API. Async-native, pydantic-native. Routes take and return pydantic models; the OpenAPI schema in the docs _is_ the schema in the code. Pair with the Tortoise-derived schemas below — never hand-write a parallel `BaseModel` for an endpoint that returns a DB row. See `references/fastapi.md`.
- `tortoise-orm` — async ORM. Use `tortoise.contrib.pydantic.pydantic_model_creator` to derive pydantic schemas straight from the ORM models, so the same source of truth covers both the DB row and the API/tool schema. See `references/pydantic.md`.
- `asyncstdlib` (as `a`) — async equivalents of `itertools` / `functools` / `builtins` (`a.map`, `a.filter`, `a.zip`, `a.cached_property`). Rung 2 of Rule 7.
- `anyio` — memory object streams, thread bridging, cancel scopes, `anyio.Path`, trio compatibility. Rung 3: what the stdlib doesn't cover.
- `pytest` (+ anyio's pytest plugin) — tests.

Before adding a new dependency, check whether `anyio` or `asyncstdlib` already covers it.

## New projects

Start from `NorthIsUp/template-python`: `gh repo create <owner>/<name> --template NorthIsUp/template-python --clone` (the `new-project` skill has the rename steps). It ships mise (Python 3.13, uv, ruff, hk, pkl), a uv-built package under `src/`, ruff with a broad rule set including `ANN`, pyright, pytest, and hk hooks (ruff + pyright on commit, pytest on push). One `ci.yml` tests every push; on `main`, a version bump (`mise run bump-{patch,minor,major}`) tags `v<version>`, publishes to PyPI by trusted publishing, and cuts a GitHub release.

Template defaults that sit below this bar; fix them in a new project:

- Pyright's `typeCheckingMode = "basic"` becomes `"strict"`, plus `reportImplicitOverride`, `reportMissingTypeStubs`, and `reportUnnecessaryTypeIgnoreComment` as errors, and `enableTypeIgnoreComments = false` so every suppression names its rule.
- Add ty beside pyright: `[tool.ty.rules] all = "error"`, `[tool.ty.analysis] respect-type-ignore-comments = false`, run with `ty check --error-on-warning`.
- Both checkers run from hk, on pre-commit and pre-push, and in CI through the same hk step, so local and CI can't disagree. Strict from the first commit is cheap; turning it on later means a sweep.
- pytest's `asyncio_mode = "auto"` gives way to the anyio plugin (Rule 9).

## Tooling

- **Ruff is the formatter and the linter.** `ruff format` for formatting, `ruff check` for linting — one tool, one config. Not `black`, not `flake8`, not `isort`, not `pylint`. No formatting or style opinions in this skill or in code review; ruff decides. Configure rules in `[tool.ruff.lint]` in `pyproject.toml`; don't ship `# noqa` lines without an inline reason.
- **Pyright and ty are the type-checkers, both strict.** Not mypy, not pytype. Pyright enforces Rules 1, 2, 3, and the exhaustiveness of Rule 6; ty catches `Any` leaking into typed code (`unsound-assignment`, `unsound-return-statement`) that pyright strict lets through. Configure pyright with `typeCheckingMode = "strict"` and ty with `all = "error"`, and treat warnings as errors in both. The pyright checks that matter most: `reportUnusedCoroutine`, `reportMissingTypeStubs`, `reportUnknownArgumentType`, `reportUnknownMemberType`, `reportImplicitOverride`.
- **Run them through hk: `ruff format && ruff check --fix && pyright && ty check`.** Ruff does formatting and style; pyright and ty do correctness. hk is the canonical entry point on commit, push, and in CI.

## When you're editing Python

- **Read the surrounding module.** Match its existing patterns where they agree with this skill; flag (don't silently rewrite) places where the existing code violates it but isn't in scope.
- **Type as you go.** Don't leave a function half-typed for "later".
- **Model the data once.** If a dict is passed between three functions, it should be a pydantic model or `TypedDict` before the third — not a fourth.
- **Co-locate behavior with data.** When you find yourself writing the second utility function that takes the same model as its first argument, stop and make both into methods on the model.
- **Replace `isinstance` chains with `match**` at three arms or any tagged union.
- **Audit concurrency.** Loose `create_task` calls or bare `gather(..., return_exceptions=True)` are usually bugs in waiting — convert to a `TaskGroup`.

## Testing (the short version)

- Layout: tests live next to source as `test_*.py`, or in a parallel `tests/` tree mirroring the package.
- One behavior per test. The name says what it asserts: `test_user_create_rejects_empty_email`.
- **Tests tell direct stories of the user journey they exercise.** Keep the meaningful setup, action, and outcome visible; use helpers to remove mechanical repetition without hiding the behavior or assertions under test.
- **Every test must have a plain-English docstring.** Describe the human purpose, the setup and context of the situation, and the expected outcome. Explain why the scenario matters to a user; do not merely restate the test name or implementation steps.
- **Check test reuse before deleting a production helper.** A private helper that is redundant in production may still belong in a test file. Inspect its test callers and move it into test support when it makes the tests DRY and keeps their user journeys clear. Do not expand repeated setup or orchestration inline merely to remove a helper; keep production behavior in its production owner and assertions visible in the tests.
- Async: `@pytest.mark.anyio` on async tests; parametrize the backend if the code is supposed to work under both asyncio and trio.
- Fixtures: use a fixture or factory fixture for test-data construction and dependency setup. Test-local action helpers may compose production calls when they remove repetition and keep the scenario readable. A test-file helper that builds and returns a domain object is a fixture, not a private function. `_make_user(...) -> User` becomes a `@pytest.fixture` returning the factory, so it composes with the fixtures it needs (`db`, `settings`, a stub clock) and a `conftest.py` can override it per package:

  ```python
  @pytest.fixture
  def make_user(db: None) -> Callable[..., User]:
      """Unique username/email per call, so assertions never collide with existing rows."""

      def _make(prefix: str, *, is_active: bool = True) -> User:
          suffix = uuid.uuid4().hex[:12]
          return User.objects.create(username=f"{prefix}-{suffix}", email=f"{prefix}-{suffix}@example.com", is_active=is_active)

      return _make
  ```

  A `Protocol` types the keyword arguments when `Callable[..., User]` is too loose. Prefer several small factory fixtures over one giant shared fixture.

- Don't mock what you own. Construct real pydantic models. Mock only at I/O boundaries (HTTP, DB, time, randomness).
- Property-based tests (`hypothesis`) earn their keep for parsers, validators, serializers.

See `references/pydantic.md` for model factory patterns.

## Anti-patterns (reject on sight)

| Smell                                                             | Replace with                                                    |
| ----------------------------------------------------------------- | --------------------------------------------------------------- |
| `def f(x):` (no annotations)                                      | Full signature with types                                       |
| `-> dict[str, Any]` / `-> list[dict]`                             | `TypedDict` or pydantic model                                   |
| `def helper(model: M, ...)` in a utils module                     | A method on `M`                                                 |
| `def f(model: M, ...)` at module level beside `M`'s owner         | A method on `M`                                                 |
| `def build_x(...) -> X` free-function constructor                 | `@classmethod` on `X` (Rule 5a)                                 |
| `@classmethod def of(...)` / `make` / `create`                    | `from_<input>` / `for_<purpose>` (Rule 5a / Rule 14)            |
| `class X:` with no base that carries state                        | `BaseModel`, non-field state in `PrivateAttr` (Rule 4)          |
| `def _make_user(...) -> User` in a test file                      | `@pytest.fixture` returning the factory                         |
| Three-arm `if isinstance(x, A): ... elif ...`                     | `match x: case A(): ...`                                        |
| `asyncio.gather(*tasks)` for fan-out                              | `async with asyncio.TaskGroup() as tg:`                         |
| `asyncio.create_task(f())` then forgetting it                     | `tg.create_task(f())` inside a task group                       |
| `asyncio.wait_for(...)` for a deadline                            | `async with asyncio.timeout(...):`                              |
| `threading.Thread` for I/O concurrency                            | async + task group                                              |
| `time.sleep` in async code                                        | `await asyncio.sleep(...)`                                      |
| `open(...)` / `Path.read_text()` in async code                    | `await anyio.Path(p).read_text()`                               |
| `os.path` / `pathlib` for disk access                             | `anyio.Path` (plain `Path` for path algebra only)               |
| Hand-rolled `async for` accumulation loop                         | `import asyncstdlib as a` → `a.map` / `a.filter`                |
| `for x in await collect_all(): ...`                               | `async for x in stream: ...` (via `asyncstdlib`)                |
| `json.loads(raw)` then `data["key"]`                              | `Model.model_validate_json(raw)`                                |
| Plain dict as a data carrier across modules                       | pydantic model (or `TypedDict` if internal-only)                |
| `@dataclass` in a project that has pydantic                       | `BaseModel` (`frozen=True`), or `RootModel[T]`                  |
| `**kwargs: Any` for config                                        | A `BaseModel` for config; pass the model                        |
| `**kwargs: Any` / untyped `**kwargs` passthrough                  | `**kwargs: Unpack[SomeTypedDict]`                               |
| `@property` doing real I/O                                        | Make it an explicit `async def` method                          |
| `module_exports.py` / `exports.py` listing a package's API        | The package's `__init__.py` with `__all__` (Rule 13)            |
| `all(isinstance(i, int) for i in xs)` or a `-> bool` check helper | A `TypeIs`/`TypeGuard` guard, `we-love-matchbox` first (Rule 6) |
| `cast(T, x)` to silence the checker                               | Fix the type at the source, or `TypeGuard`; else ask (Rule 2a)  |
| `# type: ignore` / `# pyright: ignore` / `# ty: ignore`           | Fix the type at the source; else ask (Rule 2a)                  |
| `Any` because the real type is awkward                            | The real type, a stub, or pydantic (Rule 2)                     |
| `pickle` / `shelve` / `dill` for persistence                      | `model_dump_json()` + `model_validate_json()`                   |
| `pandas.to_pickle`, `numpy` `allow_pickle`                        | Parquet / Arrow / `npz` without pickle                          |
| A model instance as a cache or queue payload                      | A versioned pydantic schema, dumped to JSON                     |
| `timeout: int` / `ttl: int` (unit only in docs)                   | `timeout: timedelta`; `timeout_seconds` at an API               |
| `created_at: str` / epoch `int` on a model                        | `created_at: datetime` (tz-aware)                               |
| `datetime.utcnow()`                                               | `datetime.now(UTC)`                                             |
| Triple-quoted string outside a docstring without `cleandoc`       | `inspect.cleandoc(""" ... """)` at the code's indent (Rule 12)  |
| `_run = HttpRequest()` / `active: bool`                           | `_current_request_run` / `is_request_active` (Rule 14)          |
| `is_not_ready` / `disable_cache`                                  | `is_ready` / `use_cache` (Rule 14)                              |
| `user_list`, `data`, `req`, `cfg`                                 | `users`, `user_by_id`, `request`, `config` (Rule 14)            |
| `def user()` / `@property def get_total`                          | `def load_user()` / `@property def total` (Rule 14)             |
| `id = ...`, `type = ...`, `list = ...`                            | `user_id`, `kind`, `users` (Rule 14)                            |
| `users_list: list[User]`, `for x in orders:`                      | `users: list[User]`, `for order in orders:` (Rule 14)           |
| Stored blob with no version field                                 | A `v: Literal[N]` on the model                                  |

## Reviewing Python (PRs, diffs)

Walk the diff against the bar. For each violation, quote the line and propose the replacement. Lead with the rule number ("Rule 3: `dict[str, Any]` return — model as `UserRecord` (TypedDict)") so the author can map feedback back to the standard.

For PR review, run the [per-callable review](../thermo-nuclear-code-quality-review/references/callable-review.md) on every added Python function or method. Add this check to the lower-model review loop: keep every doctrine, docstring, and comment direct. Cut unnecessary implementation details and errata. Most agent-written comments do more harm than good for future agents. Cut them ruthlessly, keeping only the minimum needed to explain critical code. If an external constraint forces a pattern departure, document it in one line: `pattern departure: blocked by external factor <specific constraint>`. Fix other departures. Apply Python naming, ownership, and typing rules to each entry. Reuse the per-callable results when the other review skills already ran the same checks.

## Reference files (load on demand)

- `references/typing.md` — eliminating `Any`, when each container type fits, `Protocol` vs `ABC`, generics, `Self`, `TypeGuard`, `assert_never` for exhaustiveness.
- `references/async.md` — the four-rung library ladder, `TaskGroup` patterns, `asyncio.timeout`, `asyncstdlib` recipes, `anyio.Path`, memory streams.
- `references/pydantic.md` — model design, validators, settings, discriminated unions, model factories for tests, `pydantic-ai` agent shape, Tortoise ORM + `pydantic_model_creator`.
- `references/fastapi.md` — router and endpoint shape, dependency injection (`Depends`), lifespan + Tortoise wiring, error responses, testing with `httpx.AsyncClient`.

## Review workflow

For a review, apply this skill through the [parallel review and synthesis workflow](../thermo-nuclear-code-quality-review/references/review-axes.md). Share mechanical evidence with other review passes and re-examine intersecting findings together.
