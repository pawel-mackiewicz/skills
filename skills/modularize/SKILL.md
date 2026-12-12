---
name: modularize
description: "Create or revise a plan to split an application into business modules. Define module ownership, public entry points, and allowed dependencies in the plan."
---

# Modularize

Produce a module split plan in the project's planning format. Preserve existing
behavior, storage and execution unless the user asks for changes.

## Define the boundaries

Read the project's domain rules and architecture decisions, then trace
representative flows. Group business responsibilities that change together.

- Give business rules, workflows, data and lifecycles clear owners. Separate
  orchestration from the operations it coordinates, and distinguish lasting
  business entities from execution results and screen representations.
- Define public entry points and allowed dependencies. Give combined read models
  an owner and follow the project's read and write conventions.
- Place mixed responsibilities with their owners and keep shared infrastructure
  small.

## Plan the extraction

Record the ownership map and describe how the split will proceed one business
use case at a time. The plan should cover three steps for each use case.

1. Review the participating modules and intended flow.
2. Move the behavior, domain rules and ports to their owners. Update callers and
   wiring, remove superseded paths, and preserve operations that must stay atomic.
3. Verify the complete flow before starting another use case.

Keep the plan at the level of business responsibilities and flows unless the
user asks for package layout, exact interfaces or an extraction order.
Implementation follows [Extract one use case](../extract-use-case/SKILL.md).
