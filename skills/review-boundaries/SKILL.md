---
name: review-boundaries
description: Review an implementation in a fresh context for crossed module and layer boundaries, misplaced responsibilities, and abstractions with mismatched lifecycles. Run after implementation and verification, before reporting completion; also use for an explicit boundary review.
---

# Review boundaries

Find design problems that make the changed behavior harder to extend or keep correct. Review the architecture of the affected flow, including problems larger than local cleanup. Report findings; leave code changes to the implementation workflow.

## Start with fresh context

Run this review in a new subagent with no inherited conversation history. Use `fork_turns="none"` when that option is available. If already acting as that fresh reviewer, review directly instead of delegating again.

Give the reviewer only:

- The original task, accepted requirements, and explicit constraints.
- Repository paths and the implementation's diff range or changed files, including relevant untracked files. Distinguish the task's changes from unrelated work.
- This skill's path and the paths of relevant project instructions or decisions.

Let the reviewer discover the code and tests. Keep implementation reasoning, suspected findings, prior review verdicts, and suggested fixes out of the handoff. If fresh-context delegation is unavailable, report that limitation; do not claim an independent review.

Wait for the review before reporting implementation complete. Fix concrete findings within the authorized task and verify those fixes. Any re-review starts in another fresh context. Keep larger design proposals separate from required corrections.

## Establish the scope

- Use the supplied task scope or diff. Inspect Git status and staged, unstaged, and relevant untracked changes. If implementation is already committed, inspect its commits rather than treating an empty working tree as an empty review.
- Read applicable project instructions, domain terms, rules, module contracts, and relevant ADRs when present. Check selected and deferred decisions before recommending a change. Missing documentation alone is not a finding.
- Trace the changed behavior through entry points, callers, state changes, persistence, external effects, and read models. Inspect enough surrounding code to identify who owns each decision and transaction.
- Compare the implementation with similar completed workflows. Flag unnecessary abstractions and unexplained departures from established patterns, even when dependency rules are met.
- Include adjacent design problems that the implementation exposes or worsens, clearly labelled as pre-existing. Keep unrelated repository debt outside the review.

## Examine ownership and boundaries

Apply these questions to the changed flow using the project's architecture:

- **Business ownership:** Which module owns the concept, its invariants, and allowed transitions? Are other layers deciding or duplicating those rules? Are transport, storage, or UI concerns shaping business objects?
- **Workflow ownership:** Who coordinates the complete operation and its follow-ups? Do callers reach into another use case's internal transaction phases? Does a core operation depend on an optional agent, delivery, or presentation workflow? Do callbacks hide business operations, transaction ordering or follow-up actions from the owning workflow?
- **Lifecycles:** Does one abstraction combine a durable business entity, an execution attempt, a completed result, and screen state? Can one outlive, replace, or retry independently of another? Check identity, sources, approval, and freshness.
- **Dependencies and contracts:** Do writes use the owning module's entry point, or bypass it through tables and internal services? Do public types expose implementation details? Which changes force unrelated modules to change together, and why?
- **Consistency and effects:** Are changes that must succeed together atomic? Who owns commit, rollback, result publication, and resource cleanup? Can retries, concurrent changes, cancellation, or partial delivery produce a result that disagrees with saved state?
- **Abstraction value:** Does a new service, interface, registry, generic helper, or configuration option hide a meaningful decision? Could removing a wrapper or composing existing behavior make ownership clearer? Check hidden initialization and resource lifetimes too.

Combined read projections, DTO mappings, multiple touched layers, and use-case composition can be appropriate. File length, directory names, and import counts alone do not prove a boundary problem. Explain the concrete dependency, lifecycle mismatch, or change scenario that makes a finding matter.

## Return actionable findings

Lead with the most consequential findings, including structural problems when supported. For each, give a code location, the misplaced responsibility or boundary, its practical consequence, and the smallest useful correction. Distinguish new problems from pre-existing ones, and definite violations from proposals that depend on a product or architecture decision.

Prefer clearer ownership and fewer abstractions. Recommend larger module or workflow changes only when the evidence explains their benefit. Preserve existing behavior, atomicity, and approved decisions; identify any proposal that requires revisiting them. Do not start a redesign or create tickets or ADRs as part of this review.

Do not invent findings or require a quota. If none are supported, say: "No boundary issues found in the reviewed implementation." State material review limits, including what was inspected or tested; do not imply that tests or real-storage checks ran unless they did.
