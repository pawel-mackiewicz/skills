---
name: extract-use-case
description: Extract a module's part of one business use case from an agreed modularize plan. Use when moving an operation and its domain rules into their owner, including when the use case coordinates several modules.
---

# Extract one use case

Read the project's plan from [modularize](../modularize/SKILL.md), including
the ownership map, dependency direction, and progress so far.
Start with the user's chosen use case or the next clear one in the plan. If the
plan names only a module, choose one user-visible or system-triggered outcome
and identify the steps the target module owns. A single use case can call
several modules. Ask if ownership of a step is unclear and changes the extraction.

## Follow the working path

Start at the real entry point. Identify who calls it, what rules it applies,
what it saves or sends, and when the caller can report success. Use existing
tests to establish behavior, including what happens if a step fails.

Map each step to its owner. For a receptionist reply, Messaging records and
sends the submitted text. After the gateway accepts it, the application use case
marks pending drafts as used and commits both database changes together.
Messaging can send a reply without knowing about drafts. Other flows that use
the same message type may need import updates and can be extracted separately.

## Move ownership into the module

- Extract the steps the target module owns behind an entry point the use case
  can call. Move the domain classes and invariants owned by that module with
  them. Update consumers to use the same definitions.
- Inspect each service on the path before moving it. Put business decisions on
  the domain types that own them, coordinate writes in the application layer,
  and keep external I/O in adapters. Remove forwarding services once their
  callers use the owning operation directly.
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

Document the extracted operation at its entry point. Update the existing plan
with what now lives in the module, what verifies it,
and which use cases remain. Fix boundary findings that affect this outcome.
Record adjacent workflows for a later extraction and stop at the agreed slice.
