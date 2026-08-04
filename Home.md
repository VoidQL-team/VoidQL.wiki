<div align="center">
  <img src="assets/wiki-header.png" alt="OrbitQL Documentation" width="100%" />

  <p>Technical documentation for OrbitQL, a policy-driven SQL handler for TypeScript backends.</p>
</div>

---

OrbitQL brings authorization, field and row permissions, payload validation, workflow rules, and SQL construction into one declarative layer. A request is checked against the policy for its table, operation, and role before the corresponding Drizzle operation executes.

> [!WARNING]
> OrbitQL is experimental. The public package, stable API contract, versioned releases, and production compatibility matrix are not available yet. Use the repository and demo for evaluation; expect breaking changes.

## Find what you need

| I want to… | Start here |
|---|---|
| Understand the idea | [The OrbitQL mental model](Learn-OrbitQL) |
| Try a concrete request | [Explore the demo](Explore-the-Demo) |
| Write policy configuration | [Build with OrbitQL](Build-with-OrbitQL) |
| Find exact syntax | [DSL reference](DSL-Reference) |
| Solve a common access problem | [Recipes](Recipes) |
| Understand internals | [Understand the engine](Understand-the-Engine) |
| Evaluate risk and boundaries | [Security](Security) |
| Contribute | [Develop OrbitQL](Develop-OrbitQL) |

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

Start with [Choose Your Path →](Choose-Your-Path)
