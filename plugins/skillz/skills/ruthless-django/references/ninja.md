# Django Ninja schemas and routes

Use these patterns only in projects that use Django Ninja.

There is no serializer layer. `ninja.Schema` subclasses
`pydantic.BaseModel`, so serialization is pydantic and every pydantic
tool is available and expected: `Field` constraints, `field_validator` /
`model_validator`, `model_config`, discriminated unions, `Annotated`
types, nested models. Anything you would have written as a DRF
`SerializerMethodField`, `to_representation`, or a `validate_<field>`
hook has a pydantic form — use it.

```python
class OrderItemOut(ModelSchema):
    class Meta:
        model = OrderItem
        fields = ["id", "price", "quantity"]

class OrderOut(ModelSchema):
    customer_name: str
    items: list[OrderItemOut]
    total: Decimal

    class Meta:
        model = Order
        fields = ["id", "created_at"]

class OrderIn(Schema):
    start_date: date
    end_date: date

    @model_validator(mode="after")
    def dates_ordered(self) -> Self:
        if self.start_date >= self.end_date:
            raise ValueError("end_date must be after start_date")
        return self

@router.get("/orders", response=list[OrderOut])
@paginate
def list_orders(request) -> QuerySet[Order]:
    return Order.objects.for_user(request.user)
```

Derive from the model with `ModelSchema` rather than restating fields;
hand-written `Schema` is for input shapes the model doesn't have.
Computed values (`total` above) resolve from a model property or an
annotated queryset — never a per-row loop in serialization.

**Reuse canonical schemas in Ninja.** Before adding an API response
schema, look for an existing domain schema or database-view model. Return
an existing compatible schema directly; otherwise derive a `ModelSchema`
with an explicit field allowlist. Declare only additional or transformed
fields. Do not introduce a version-specific `schemas.py` that restates
the domain's fields, types, or normalization rules. A separate transport
schema needs a concrete contract difference.

A schema is the wire contract, nothing more. Business rules ride on the
model or the service; validators enforce shape (ranges, formats, field
interdependence), not policy that needs a database read.
