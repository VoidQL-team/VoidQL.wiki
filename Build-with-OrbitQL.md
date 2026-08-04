# Build with OrbitQL

This page is the guided implementation map. Exact types are in [DSL Reference](DSL-Reference.md).

## 1. Define the structure

Each key maps a public table name to its Drizzle table object and endpoint definitions.

```ts
const structure = {
  projects: {
    table: projects,
    endpoints: [
      { type: "GET", admin: ALL, member: { allowed: ["id", "name"], disallowed: [] } },
      { type: "PUT", admin: ALL, member: NONE }
    ]
  }
};
```

## 2. Configure permissions by operation and role

Every operation needs its own endpoint. A role that is absent is rejected. `ALL`, `ALL_EXCEPT_ID`, and `NONE` are built-in permission presets.

## 3. Add field control

Use `allowed` and `disallowed` (or their aliases `allow` and `deny`) to form the effective field set. `"*"` represents every mapped field.

## 4. Add row control

Use an object-shaped field permission with `field` and `where`:

```ts
member: {
  allowed: {
    field: ["id", "name", "owner_id"],
    where: { field: "owner_id", operator: "=", value: "$user.id" }
  },
  disallowed: []
}
```

## 5. Build a request

```ts
const request = {
  table: "projects",
  type: "GET",
  select: ["projects.id", "projects.name"],
  order_by: "projects.name ASC",
  limit: 25
};
```

## 6. Compile, then execute

```ts
const plan = await compile(db, request, currentUser, currentRole, structure);
const result = await plan.execute();
```

Compilation can reject invalid tables, fields, endpoints, roles, or policy shapes. Execution returns the result envelope described in [Errors and Results](Errors-and-Results.md).

## Build checklist

- Define an endpoint for every intended operation.
- Give every supported role an explicit permission object or preset.
- Prefer qualified field names in joins and complex conditions.
- Treat `$user` values as trusted only if the application constructed the session securely.
- Test both allowed and denied paths.
- Route all protected access through OrbitQL if OrbitQL is your enforcement boundary.

[← Learn OrbitQL](Learn-OrbitQL.md) · [Query Operations →](Query-Operations.md)
