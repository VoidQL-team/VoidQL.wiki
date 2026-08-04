# Frequently Asked Questions

## Is OrbitQL an ORM?

No. The current engine uses Drizzle to construct and execute database operations. OrbitQL adds a structured request and policy layer around that work.

## Is OrbitQL only RBAC?

No. Role selection is one layer. Policies can also constrain fields, rows, payloads, workflow transitions, limits, returning data, and trigger behavior.

## Does OrbitQL replace database row-level security?

Not automatically. They operate at different boundaries and can be combined. If you need defense in depth against application bypasses, database-native controls may still be appropriate.

## Does OrbitQL prevent SQL injection?

The main engine builds operations through Drizzle and validates table/field/operator shapes rather than concatenating arbitrary user SQL. That is a strong design property, but it is not a blanket security guarantee for the entire application, custom functions, dependencies, or bypass paths.

## Which databases are supported?

The TypeScript `Database` union includes many Drizzle drivers. The supplied repository does not publish a tested compatibility matrix, so only drivers covered by your own integration tests should be considered supported for deployment.

## Can I install it from npm?

There is no documented stable OrbitQL package in the supplied snapshot. The package metadata still says `@polaris/core`. Evaluate from the repository until the name and release process are finalized.

## Can I inspect generated SQL?

The public `compile()` result exposes `execute()`, not a generated SQL string. The demo may visualize SQL, but this is not currently documented as a stable programmatic API.

## Is it production ready?

Not yet. It is explicitly experimental and still needs API hardening, compatibility testing, release engineering, and security work.

## When is OrbitQL the wrong fit?

If your access model is very small, static, and already clear, a simpler middleware plus parameterized queries may be easier. OrbitQL is designed for systems where roles, rows, fields, payloads, and workflows create distributed rule complexity.

## Is OrbitQL open source?

Yes. The supplied repository includes the MIT License.

[← Roadmap](Roadmap.md) · [Home →](Home.md)
