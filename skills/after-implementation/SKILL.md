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
user what guidance would have improved the result at any stage of the task.

For each reusable lesson, identify the guidance agents will consult when
making the relevant decision. Prefer revising an existing rule over adding
a duplicate.

Present proposed changes together for approval. Name each target file, show
the proposed wording, and explain how it would prevent the issue. Apply only
the changes the user approves, directly in the chosen files. The requested
corrections can proceed independently.
