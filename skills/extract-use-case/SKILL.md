---
name: extract-use-case
description: Extract one use case at a time from an agreed modularization plan. Move each part to its owning module and preserve the workflow's behavior.
---

# Extract one use case

## Plan the move

Read the plan and its progress. Pick the requested use case or the next clear
outcome in the plan. Trace it from its normal entry point to see what it does,
what it changes, and what happens on failure.

Identify which module owns each step and what information passes between
modules. Reuse an agreed plan. If ownership or flow is still open, review it
with the user before moving code. Decide interfaces and wiring during
implementation.

Before editing, find the closest completed extraction in the target module.
Use it as the reference for structure, transactions, error handling, logging,
wiring and tests. Preserve the original behavior and explain any requirement
that calls for a different approach.

## Move the workflow

- Move each business rule and its exceptions into the owning module. When
  callers have different permissions to bypass a rule, expose operations that
  enforce those differences. Keep the workflow responsible for sequencing.
- Use the project's module entry points and dependency rules. Preserve when
  callers see success, the order of effects, and which changes must succeed
  or fail together.
- Update callers, wiring, and tests. Remove old paths once callers have moved
  and the replacement covers their behavior.

## Verify and record progress

Run the whole use case through its normal entry point, including relevant
failure cases. Check that callers use the new path and that dependencies follow
the agreed boundaries.

Record what moved, what you verified, and what remains in the existing plan or
issue. Finish the whole use case before starting another.
