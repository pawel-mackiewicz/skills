---
name: before-implementation
description: Confirm which cases a change needs to handle before implementation when the scope is unclear.
---

# Before implementation

If the proposed approach adds complexity to cover a case the request and existing
requirements leave open, explain the trade-off and ask whether the change needs
to cover that case. Wait for agreement before implementing that behavior.

Before proposing a new name, check existing terminology in related APIs,
domain models and documentation. Prefer consistent naming unless there is
a reason to diverge.

For workflows with multiple writes or external calls, trace who owns each
transaction, what commits together, when external calls run and what stays
saved if a step fails.

Once the scope is clear, continue with [Implement](../implement/SKILL.md)
if the user requested working code.
