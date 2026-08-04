# Query Operations

OrbitQL models four HTTP-like operation types.

| Type | Database intent | Main request properties |
|---|---|---|
| `GET` | Select rows | `select`, `join`, `where`, `group_by`, `order_by`, `limit` |
| `POST` | Insert one or many rows | `data`, `returning` |
| `PUT` | Update matching rows | `data`, `where`, `returning`, `limit` |
| `DELETE` | Delete matching rows | `where`, `limit` |

## Select

```ts
{
  table: "orders",
  type: "GET",
  select: ["orders.id", "orders.total"],
  where: { field: "orders.status", operator: "=", value: "open" },
  order_by: "orders.created_at DESC",
  limit: 50
}
```

Aggregates are expressed as prefixed fields in the current implementation, including `$COUNT.orders.id`, `$SUM.orders.total`, `$AVG`, `$MIN`, and `$MAX` variants.

## Insert and bulk insert

`POST` requires `data`. An object inserts one record; an array represents a bulk insert.

```ts
{ table: "tags", type: "POST", data: [{ name: "security" }, { name: "sql" }] }
```

## Update

`PUT` requires `data`. The engine combines request filters with policy-derived row constraints before mutation.

```ts
{
  table: "orders",
  type: "PUT",
  data: { status: "cancelled" },
  where: { field: "orders.id", operator: "=", value: 17 },
  returning: ["id", "status"]
}
```

## Delete

`DELETE` targets rows selected by the combined request and authorization condition. Use restrictive policies and explicit filters.

## Joins

Only `INNER` and `LEFT` are represented by the exported `Join` type.

```ts
join: [{ table: "users", type: "INNER", on: { "orders.user_id": "users.id" } }]
```

## Phases

`{ phases: QueryPhase[] }` groups requests. `QUERY` executes queries independently and collects errors. `TRANSACTION` runs the phase in a shared transaction and rolls back on failure.

> [!CAUTION]
> The current top-level phase implementation builds and executes multiple phases concurrently. Do not assume ordering or data dependency between separate phases.

[← Build with OrbitQL](Build-with-OrbitQL.md) · [Authorization Patterns →](Authorization-Patterns.md)
