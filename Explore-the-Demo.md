# Explore the Demo

The interactive playground is the safest first contact while OrbitQL has no documented stable package release.

Use it to compare four things side by side:

1. the structured request;
2. the active role and user context;
3. the policy or rulebook;
4. the resulting response or generated SQL.

## Suggested walkthrough

1. Start with a `GET` request and a role that can read all non-sensitive fields.
2. Change the role and observe which fields or rows disappear or are rejected.
3. Add a `$user`-based ownership condition.
4. Try a mutation whose `$data` violates a policy.
5. Compare an independent `QUERY` phase with a `TRANSACTION` phase.

> [!NOTE]
> Replace `DEMO_URL` with the deployed playground URL before publishing this page.

**Demo:** [Open the OrbitQL playground →](DEMO_URL)

[← Choose Your Path](Choose-Your-Path.md) · [Your First Policy →](Your-First-Policy.md)
