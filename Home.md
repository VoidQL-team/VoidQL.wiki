<div align="center">
  <img src="assets/wiki-header.svg" alt="OrbitQL Documentation" width="100%" />

  <p><strong>Centralize the chaos. Keep systems in orbit.</strong></p>
  <p>Technical documentation for OrbitQL, a policy-driven SQL handler for TypeScript backends.</p>
</div>

---

OrbitQL brings authorization, field and row permissions, payload validation, workflow rules, and SQL construction into one declarative layer. A request is checked against the policy for its table, operation, and role before the corresponding Drizzle operation executes.

> [!WARNING]
> OrbitQL is experimental. The public package, stable API contract, versioned releases, and production compatibility matrix are not available yet. Use the repository and demo for evaluation; expect breaking changes.

## Choose your path

| I want to… | Start here |
|---|---|
| Understand the idea | [The OrbitQL mental model](Learn-OrbitQL.md) |
| Try a concrete request | [Explore the demo](Explore-the-Demo.md) |
| Write policy configuration | [Build with OrbitQL](Build-with-OrbitQL.md) |
| Find exact syntax | [DSL reference](DSL-Reference.md) |
| Solve a common access problem | [Recipes](Recipes.md) |
| Understand internals | [Understand the engine](Understand-the-Engine.md) |
| Evaluate risk and boundaries | [Security](Security.md) |
| Contribute | [Develop OrbitQL](Develop-OrbitQL.md) |

## What OrbitQL controls

| Layer | Question answered |
|---|---|
| Operation | May this role perform `GET`, `POST`, `PUT`, or `DELETE`? |
| Fields | Which columns may be read, written, or returned? |
| Rows | Which records may the operation target? |
| Payload | Is the proposed data allowed? |
| Workflow | Is this state change valid now? |
| Execution | Which triggers and transactional steps run around the operation? |

![OrbitQL processing pipeline](assets/pipeline.svg)

## Documentation contract

This Wiki uses three status labels:

- **Implemented** — supported by the supplied source or tests.
- **Experimental** — implemented, but API stability and compatibility are not guaranteed.
- **Planned** — product direction only; not documented as callable functionality.

Start with [Choose Your Path →](Choose-Your-Path.md)
