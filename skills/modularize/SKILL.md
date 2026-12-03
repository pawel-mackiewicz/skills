---
name: modularize
description: "Clarify business boundaries and separate an existing application into cohesive modules. Use when planning or implementing a module split, defining module ownership, or untangling responsibilities across modules."
---

# Modularize

Establish clear ownership before moving code. Preserve existing behavior and the
application's storage and execution model unless the task changes them.

## Clarify boundaries

Read the project's domain rules and architecture decisions, then trace representative
flows through the code. Derive modules from business responsibilities and concepts
that change together.

- Give business rules, workflows, data and lifecycles clear owners. Separate
  orchestration from the core operations it coordinates, and distinguish lasting
  business entities from execution results and screen representations.
- Define module entry points and allowed dependencies. Give combined read models
  an owner while respecting the project's read and write conventions.
- Keep shared infrastructure small. Resolve mixed responsibilities rather than
  moving existing coupling into a shared package.

## Refactor in order

1. Define responsibilities, owners and dependency direction.
2. Make the chosen boundary explicit in the existing code by separating mixed
   responsibilities.
3. Extract the module, updating callers and wiring. Remove superseded paths and
   verify its dependencies and existing behavior through relevant entry points.

Apply steps 2 and 3 incrementally, one module at a time. Physical separation should
reflect ownership; moving files alone does not establish a boundary. Keep required
atomic operations intact across modules.

## Match the requested scope

For planning, produce a short ownership map and the high-level order above in the
project's planning format. Leave package layout, exact interfaces and extraction
order to the implementer unless the user asks for those details.

For implementation, apply the agreed boundaries in working code and update concise
documentation. Verify behavior and dependency boundaries with checks appropriate
to the change.
