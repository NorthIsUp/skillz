---
name: ruthless-django
description: When designing, writing or reviewing Django models, queries, views or validation.
---

# Ruthless Django

Apply [ruthless-python](../ruthless-python/SKILL.md) to the Python code.
Keep the project's API framework and serializers. For Django Ninja projects
only, see [schemas and routes](references/ninja.md).

## Layout

```text
project/
  config/settings/{base,local,production}.py, urls.py, asgi.py
  apps/orders/
    models/{__init__,order,line_item}.py   # each model + its QuerySet/Manager together
    api.py                                  # domain routes
    schemas.py
    services.py                             # cross-model orchestration; often absent
    tests/
  common/{models,permissions}.py
```

**Code goes where its dependencies are**, not by read-vs-write. Three
homes, and the question that picks one:

| Depends on                                    | Lives on              |
| --------------------------------------------- | --------------------- |
| One instance's own fields                     | model method/property |
| A query shape over one model                  | queryset / manager    |
| Multiple models, external calls, transactions | `services.py`         |

Reads and writes both occur at all three levels, which is why there's no
`selectors.py`: a read over one model is a queryset method, and a read
spanning models is a service. A selector module is a queryset method with
the chaining removed.

Route handlers stay thin — a handler that does more than call one of the
three and return its result has business logic in the wrong file.

**Keep views with the domain they expose.** HTTP views and routers
belong in the app that owns the models and behavior they expose. API
version packages compose routers, authentication, and transport
configuration; a URL prefix does not determine domain ownership. Follow
the app's existing module layout before creating another package.

**Move the whole feature.** An ownership refactor includes its tests,
fixtures, imports, route registration, and test discovery. Tests follow
the code they exercise; shared fixtures live with their owning domain.
Before calling the move complete, check for stale references and run the
tests from their new location. Moving implementation while leaving its
tests in the old app is an incomplete refactor.

## Public app API

Declare an app's supported public functionality in `__all__` in its
`__init__.py`, re-exporting the supported names there. Other apps import
that functionality from the app package. Do not create a `public.py`
module; names absent from `__all__` are app internals.

Keep package initialization safe during Django app discovery. Exports
that depend on models must defer loading until the app registry is ready
(for example, through module-level `__getattr__`); listing a name in
`__all__` alone neither imports it nor makes it available as an attribute.

## Splitting models.py

Replace `models.py` with a `models/` package when either condition holds:

- It contains more than five models.
- It contains multiple distinct families of related models, even with five or fewer models overall.

```text
appname/
  models/
    __init__.py
    modelname.py or modelfamily.py
    core.py
    tests/
      conftest.py
      test_modelname.py or test_modelfamily.py
```

Use one module per model or cohesive model family. Put shared helpers specific
to this app in `models/core.py`. Keep model tests in `models/tests/`, with their
shared fixtures in its `conftest.py`; move existing tests and fixtures with the
models and verify discovery from the new location.

`models/__init__.py` explicitly imports and re-exports every model and lists
them in `__all__`, preserving `from appname.models import ModelName` as though
the app still had a single `models.py`. Listing names in `__all__` alone is
insufficient: the imports also make every model available to Django's model
discovery. This is the model package, distinct from the app-root `__init__.py`
whose initialization constraints are described above.

## Fat models, fat managers

Behavior lives with the data. A model owns the logic about one instance;
its manager owns the _query vocabulary_ for the set.

```python
class OrderQuerySet(models.QuerySet[Order]):
    def open(self) -> Self:
        return self.filter(status=Order.Status.OPEN)

    def with_totals(self) -> Self:
        return self.annotate(total=Sum(F("items__price") * F("items__quantity")))

class Order(models.Model):
    objects = models.Manager.from_queryset(OrderQuerySet)()

    @cached_property
    def total(self) -> Decimal: ...

    def can_cancel(self, by: User) -> bool: ...
    async def cancel(self, *, by: User, reason: str) -> None: ...
```

Chainable querysets, not `Order.objects.filter(status=...)` copied across
call sites — the second copy of a filter is a queryset method.
`Order.objects.open().with_totals()` composes; an `order_list(filters=...)`
function does not.

**Managers get fat with queries, never with flows.** A method that
reserves stock, charges a card, and emails a receipt is not an `Order`
method just because it happens to create one — it touches three models
and an external service, and putting it on `OrderManager` picks an owner
by accident. That's `services.py`. The tell: the method's body names a
model the manager doesn't manage.

**In async paths**, use the native ORM methods — `aget`,
`acreate`, `asave`, `adelete`, `aupdate_or_create`, `async for` over a
queryset, `sync_to_async` only at a boundary you can name in a comment.
Keep synchronous ORM calls in synchronous paths. In async paths, avoid
implicit queries when accessing fields and relations.

**Cache stable computations.** Use `functools.cached_property` for repeated
computations over stable fields. For async computations in projects using
`asyncstdlib`, use its async `cached_property`. Account for invalidation if
fields can change or instances outlive a request.

**Row rules come in twins: a queryset method and an instance predicate.**
When a rule decides which rows qualify (released, signed, visible to
clinicians), the set form is a queryset method and the one-instance form
is a `cached_property` on the model, named for the same rule. A row
fetched through the queryset method arrives with the predicate already
answered: annotate it under the property's name, and the instance's
`__dict__` wins over the non-data `cached_property`, so reading it costs
no query.

```python
class ProfileQuerySet(models.QuerySet[Profile]):
    def chart_patients(self) -> Self:
        return self.filter(CHART_PATIENT_Q).annotate(is_chart_patient=Value(True))

class Profile(models.Model):
    objects = models.Manager.from_queryset(ProfileQuerySet)()

    @cached_property
    def is_chart_patient(self) -> bool:
        return Profile.objects.chart_patients().filter(pk=self.pk).exists()
```

**A checked fact is a property of the model, never a wrapper type.**
"This patient passed the access check" is a fact about the row, so it
lives on the row as the predicate above. Don't carry it in a `NewType`,
a `RootModel[Profile]`, a token object, or a "ticket" class: a wrapper
isn't the model (`isinstance` fails, attributes need `.root`), it fights
every caller that takes the model, and a `NewType` can be built anywhere
without the check. Code that needs the guarantee asserts the predicate.
The one exception is a fact that depends on who is asking, not on the
row; that belongs to the request, not the model.

**A free function that fetches one model is a queryset method.** `def
patient(mrn) -> Profile` that filters, `.aget()`s, and raises 404 is
`Profile.objects.chart_patients().by_mrn(mrn)` plus the boundary's
existing not-found handling. Map `DoesNotExist` to an HTTP error once, at
the API layer, not in a per-model lookup helper.

**One `model_id` as the first parameter is the tell.** `def
cancel_order(order_id, ...)` is a manager method or a classmethod; `def
cancel(order: Order, ...)` is a method on `Order`. Same rule as
ruthless-python Rule 5, one level down. But count the models first — a
function taking `order_id` _and_ `warehouse_id` is correctly a service;
the heuristic only fires when a single model owns every argument.

Services own what no single model can: work spanning models or apps, an
external call, a `transaction.atomic` block, anything the domain names
but the schema doesn't. A `services.py` full of one-model functions is a
fat model turned inside out; a `services.py` that's empty because the app
really is one model is a healthy outcome, not a missing file.

## Validation

Three layers, innermost first — push each rule as far down as it goes.

```python
class Course(models.Model):
    start_date = models.DateField()
    end_date = models.DateField()

    class Meta:
        constraints = [
            models.CheckConstraint(
                name="start_date_before_end_date",
                check=Q(start_date__lt=F("end_date")),
            )
        ]

    def clean(self) -> None:
        if self.start_date >= self.end_date:
            raise ValidationError("end_date must be after start_date")
```

1. **`Meta.constraints`** — the database enforces it on every write path,
   including bulk operations, `update()`, migrations, and psql. A rule
   that can be a `CheckConstraint` or `UniqueConstraint` is one.
2. **`clean()`** — multi-field checks over the instance's own fields, when
   the rule is simple and needs no query. Since Django 4.1 `full_clean()`
   also runs constraints, so you get one `ValidationError` for both.
3. **The service** — anything spanning relations, fetching data, or
   calling out. Call `full_clean()` before `save()`; it's the only thing
   that runs layer 2.

Schema validators are a fourth, outermost layer, and they belong to the
wire contract, not the domain. Reuse existing compatible response schemas
and explicitly allowlist exposed fields.

## ORM

```python
Order.objects.select_related("customer", "customer__profile")          # FK / O2O: JOIN
Author.objects.prefetch_related(
    Prefetch("books", queryset=Book.objects.filter(published=True)))   # M2M / reverse FK
Post.objects.defer("body", "metadata")                                 # skip fat columns
User.objects.only("id", "email")                                       # or name the few you need
Product.objects.bulk_create(products, batch_size=1000)
Product.objects.bulk_update(products, ["price", "stock"], batch_size=1000)
```

Every list endpoint is paginated and has its query count asserted in a
test with `assertNumQueries`. An N+1
that no test pins comes back.

## Cache and queue payloads

Cache the schema, never the model instance. A cached value is a pydantic
model dumped to JSON, carrying a version you bump on a breaking change so
stale entries fail loudly instead of half-loading into a model that no
longer matches.

```python
class CachedTotals(pydantic.BaseModel):
    v: Literal[1] = 1
    order_id: int
    total: Decimal

await cache.aset(key, CachedTotals(...).model_dump_json(), timeout=300)
```

Celery tasks take ids and primitives, never model instances — refetch in
the task, so it acts on current rows rather than a snapshot from whenever
it was queued.

## Signals

Cross-app side effects only, and the handler dispatches rather than works:

```python
@receiver(post_save, sender=Order)
def order_created(sender, instance, created, **kwargs):
    if created:
        send_order_confirmation.delay(instance.id)
```

Same-app logic calls the service directly. A signal firing another app's
signal is untraceable at 3am.

## Reject on sight

| Smell                                              | Replace with                                           |
| -------------------------------------------------- | ------------------------------------------------------ |
| Domain views placed in a generic API app           | Router in the owning domain; central API composes it   |
| Implementation moved, tests left behind            | Code, tests, fixtures, and discovery moved together    |
| Logic in a view, handler, or schema                | A model method, manager method, or service             |
| `def f(order_id, ...)` in a service module         | `Order.objects.f(...)` or an `Order` method            |
| Manager method touching a model it doesn't own     | A service                                              |
| The same `.filter(...)` at two call sites          | A queryset method on the manager                       |
| Business logic in `save()`                         | A service — bulk paths skip `save()` entirely          |
| Validation only in `clean()`                       | A `CheckConstraint` too, if the DB can express it      |
| `.save()` in a service with no `full_clean()`      | `obj.full_clean()` first — it's what runs `clean()`    |
| Sync `.get()` / `.save()` in an async request path | `await obj.arefresh_from_db()`, `aget`, `asave`        |
| `sync_to_async` with no comment justifying it      | The `a`-prefixed ORM method                            |
| Recomputing a derived value twice per instance     | Cache within the lifetime of the instance              |
| `Model.objects.all()` in a list route              | A paginated selector                                   |
| Missing `select_related` / `prefetch_related`      | The right one, plus `assertNumQueries`                 |
| Signal for same-app logic                          | Direct service call                                    |
| `NewType`/`RootModel`/"ticket" wrapping a model    | A `cached_property` predicate on the model             |
| Queryset rule with no instance twin (or reverse)   | Both, same name; the queryset primes the property      |
| `def get_x(key) -> Model` fetch-filter-404 helper  | A queryset method; map `DoesNotExist` at the API layer |
| Secret in `settings.py`                            | Environment variable read in `settings/base.py`        |
| `cache.set(key, model_instance)`                   | A versioned pydantic schema, `.model_dump_json()`      |
| Pickled blob in a `BinaryField`                    | A `JSONField` holding a versioned schema               |
| Model instance as a Celery task argument           | Its pk; refetch in the task                            |
| Raw SQL with f-string interpolation                | Parameterized `.raw()` / `cursor.execute(sql, params)` |
| Hand-rolled dict building in a handler             | The project’s schema or serializer                     |

Migrations get read before merge — a migration is a production
statement, not a generated artifact.

## Reviewing Django PRs

For PR review, run the [per-callable review](../thermo-nuclear-code-quality-review/references/callable-review.md) on every added function or method in the Django diff. Apply Django model and manager ownership and verify app boundaries against callers and public APIs. Reuse the per-callable results when the other review skills already ran the same checks.
