# Operators

## Exported safe operators

| Category | Operators |
|---|---|
| Comparison | `=`, `!=`, `<`, `<=`, `>`, `>=` |
| Pattern | `LIKE`, `NOT LIKE`, `ILIKE`, `NOT ILIKE` |
| Null/value identity | `IS`, `IS NOT`, `IS NULL`, `IS NOT NULL` |
| Membership | `IN`, `NOT IN` |

The condition builder additionally handles `BETWEEN`, `NOT BETWEEN`, `EXISTS`, and `NOT EXISTS`, although these values are not all included in the current `SAFE_OPERATORS` constant/type. This type/runtime mismatch is a known experimental API issue.

## Simple condition

```ts
{ field: "orders.total", operator: ">=", value: 100 }
```

`op` is accepted as an alias for `operator`.

## Null conditions

```ts
{ field: "deleted_at", operator: "IS NULL" }
```

## Between

```ts
{ field: "created_at", operator: "BETWEEN", start: from, end: to }
```

## IN with literal values

```ts
{ field: "status", operator: "IN", value: ["draft", "submitted"] }
```

## IN with subquery

```ts
{
  field: "user_id",
  operator: "IN",
  value: {
    select: "id",
    from: "users",
    where: { field: "active", operator: "=", value: true }
  }
}
```

## EXISTS

```ts
{
  operator: "EXISTS",
  query: {
    select: "id",
    from: "approvals",
    where: { field: "approvals.request_id", operator: "=", value: { left_value: "id" } }
  }
}
```

## Logical composition

Use `and`, `or`, and `not` to create nested conditions. Empty arrays and ambiguous condition objects should be avoided; prefer explicit, testable expressions.

[← DSL Reference](DSL-Reference.md) · [Engine →](Understand-the-Engine.md)
