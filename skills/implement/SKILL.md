---
name: implement
description: Implement an agreed backend, frontend, or full-stack feature, fix, ticket, or prototype in the real application. Use when the user asks for working code. Follow existing app conventions and verify the completed behavior; use a design or planning skill when the behavior is still being explored.
---

# Implement

Turn the agreed behavior into working application code. Read the task and accepted decisions, then follow the instructions and patterns in each repository being changed.

If you haven't already applied [Before implementation](../before-implementation/SKILL.md) to this change, do so before editing. Carry forward decisions the user has already made.

## Choose the relevant guidance

- Read [BACKEND.md](BACKEND.md) for business rules, application use cases, APIs, persistence, or background processing. This also applies to application and storage logic that runs locally in a client app.
- Read [FRONTEND.md](FRONTEND.md) for screens, components, presentation state, user interactions, or implementing an approved mockup.
- For work spanning both, read both guides and trace the contract between them. Choose by the behavior being changed, not by repository or directory names.

Load only the guidance relevant to the task. These guides describe responsibilities; use the project's existing language, framework, architecture, and execution model.

## Integrate with the app

- Start with the closest existing flow and its tests. Identify the entry point, business rules, data reads and writes, and observable result before editing; expand discovery only when the change requires it.
- Implement the smallest complete path through the affected layers, including registration, dependency wiring, callers, and affected mocks. Follow existing contracts and make intentional contract changes consistent across their consumers.
- Preserve the app's storage, synchronization, and execution model. Put behavior in the layer that already owns it and reuse existing abstractions before adding new ones.
- Add concise "why" comments next to code that implements business rules or policy decisions. Explain the business goal, stakeholder interest, or constraint behind the behavior using the agreed requirements; focus on rationale the code alone cannot convey. Update these comments when the rule changes.
- Keep comments and docstrings focused on the current purpose or reason, stated directly in simple language. Omit unnecessary exclusions, comparisons with old behavior, and implementation history. For example, prefer `"""Preview editable instructions"""` over `"""Preview editable instructions without history or retired business hours."""`. Mention an exclusion only when it is needed to understand a rule or constraint.
- Connect real application services and data sources. Keep prototype fixtures, fixed example dates, debug controls, and auth bypasses out of production code.
- Handle validation, missing data, and failures according to the contract. Distinguish a failed write from a successful write followed by a failed refresh or delivery, so callers can recover without repeating a completed operation.

## Verify and finish

- Verify the behavior through its real entry point and affected boundaries. Use isolated dependencies or test data when exercising writes; include the relevant checks from the selected guides.
- Add or update tests where the changed behavior needs coverage, using the repository's style. Focus on observable outcomes and meaningful failure cases, and run checks appropriate to the change.
- After every implementation and its checks, run [Review boundaries](../review-boundaries/SKILL.md) in a fresh-context subagent before reporting completion. Give it the task requirements and change scope, without implementation reasoning or suggested findings. Address concrete violations within the task and verify fixes; report larger design proposals as follow-ups.
- Update concise usage docs and the task's status only when the behavior is complete. Record significant design decisions and their rationale in the project's ADRs; follow [ADR guidance](../domain-modeling/ADR-FORMAT.md) for what belongs there.
- When committing is authorized, commit only the task's changes after the required checks pass. Use a one-line conventional commit message. Report what works, what was verified, and any remaining limitation.

If the user later requests a correction to completed work, follow [After implementation](../after-implementation/SKILL.md).
