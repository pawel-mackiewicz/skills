---
name: after-implementation
description: Finish every implementation after verification. Review boundaries, update documentation and task status, handle authorized commits and merges, and report results. Also use for requested corrections.
---

# After implementation

For a new request to correct completed work, start with [Handle a requested correction](#handle-a-requested-correction).

## Finish every implementation

- After checks, run [Review boundaries](../review-boundaries/SKILL.md) in a fresh-context subagent. Give it the task requirements and change scope without implementation reasoning or suggested findings. Fix concrete violations within scope and verify the fixes. Report larger design proposals as follow-ups.
- Once the behavior is complete, update concise usage docs and the task's status. Record significant design decisions and their rationale in the project's ADRs following [ADR guidance](../domain-modeling/ADR-FORMAT.md).
- If the user made corrections at any point in the task, [review them together and propose reusable rules for approval](#handle-a-requested-correction).
- When authorized, commit only the task's changes after the required checks pass. Use a one-line conventional commit message.

## Merge from a separate workspace

If you implemented the change in a separate workspace or worktree, identify the parent branch the workspace started from. After checks and review pass, ask the user whether to merge the task into that branch by name. Include any necessary task-only commit in the request. Wait for approval unless the user already authorized these steps. If they decline, leave the changes in the workspace.

Once approved, ensure the reviewed changes are committed on the task branch. Then pull the latest upstream changes into the parent branch before merging the task branch. Other agents may be working concurrently. Preserve their work, resolve conflicts, and rerun affected checks on the combined result. If the parent advances during integration, incorporate those changes and repeat the affected checks. Before reporting completion, verify that the parent branch contains the reviewed changes and the affected checks pass. Push only if explicitly requested.

## Report the result

Report what works, what was verified, any merge outcome, and remaining limitations.

## Handle a requested correction

Use [Implement](../implement/SKILL.md) for agreed corrections. Gather all user
corrections across the task, including follow-up messages and review comments.

Before reporting completion, review the corrections together. Discuss with the
user what could have been clarified earlier. If an earlier question or decision
could have prevented rework, include a small rule for
[Before implementation](../before-implementation/SKILL.md) in your proposal.

Present reusable rules together for approval, naming the skill or project agent
instructions each would update. For example, after requests to add and shorten
class docstrings, propose “Give every new class a concise docstring describing
its responsibility.”

Wait for the user's approval before editing skills or agent instructions. Apply
only the approved rules. The requested corrections can proceed independently.
