---
name: extract-use-case
description: Extract one business use case across all participating modules from an agreed modularize plan. Use when moving its operations and domain rules into their owners while preserving the complete workflow.
---

# Extract one use case

Read the project's [modularize](../modularize/SKILL.md) plan and progress.
Start with the user's chosen use case or the next clear one in the plan. If the
plan names only a module, choose one user-visible or system-triggered outcome.

Before extraction, define every business module involved in that use case,
including owners not yet present in the code. Describe each module's steps,
domain rules, dependencies and exchanged information. Review this high-level
plan with the user before implementation, reusing already agreed decisions.
Leave exact interfaces and package layout to implementation. Ask if unclear
ownership changes the extraction. Finish all participating modules' parts
before choosing another use case.

## Follow the working path

Start at the real entry point. Identify who calls it, what rules it applies,
what it saves or sends, and when the caller can report success. Use existing
tests to establish behavior, including what happens if a step fails.

Map each step to its owner. For a receptionist reply, Messaging records and
sends the submitted text. After the gateway accepts it, Booking assistance
marks pending drafts as used. The application workflow coordinates both and
commits their database changes together. Messaging can send a reply without
knowing about drafts. Other flows that use the same message type may need
import updates and can be extracted separately.

## Move each part to its owner

- Extract each participating module's steps behind an entry point the use case
  can call. Move its domain classes and invariants with them. Update consumers
  to use the same definitions.
- Inspect each service on the path before moving it. Put business decisions on
  the domain types that own them, coordinate writes in the application layer,
  and keep external I/O in adapters. Add concise comments for business reasons
  the code alone does not explain. Remove forwarding services once their callers
  use the owning operation directly.
- Keep cross-module sequencing and the transaction with the application workflow
  that owns the outcome. Preserve lock scope, the order of external calls, which
  writes commit or roll back together, and when success can be reported.
- Wire the real caller to the extracted operation. Keep related adapter
  contracts, selection, and implementations easy to find. Apply project naming
  conventions throughout moved code, wiring, fixtures, and tests. When dropping
  a redundant `Async` prefix, preserve the asynchronous behavior.
- Check callers before deleting old methods or tests. Where the project uses
  CQS and a read use case appears obsolete, confirm the active query covers its
  behavior through the read entry point. Carry over any missing business cases
  before removing the duplicate path and its tests.

## Verify and hand off

Exercise the whole use case through its normal entry point. For a cross-module
workflow, also check what happens to later steps when an earlier operation fails.
Check all importers of moved types and search for callers that still bypass
the new operation. Review the dependency direction against the ownership map.

Document each public operation's purpose and return contract at its entry
point, including the meaning of `None` or other early-exit results. Update the
existing plan with what now lives in each module, what verifies it, and which
use cases remain. Fix boundary findings that affect this outcome.
Record adjacent workflows for a later extraction and stop at the agreed slice.
