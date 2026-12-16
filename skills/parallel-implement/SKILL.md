---
name: parallel-implement
description: Find independent implementation tasks in a spec, tickets, refactoring plan or task list. Start them in separate Codex chats and worktrees when the user requests a parallel launch.
---

# Parallel implementation

Check the source, current code and work already underway. Choose tasks that can
each be implemented, tested and merged from the same revision in any order.
Prefer tasks with little overlap. Flag shared files and distinguish edits
that may need merge cleanup from changes that depend on another task's behavior.
Explain any shortfall.

- **Find or suggest** — propose the tasks and stop.
- **Start or launch** — use the named tasks or select the requested number.
  Launch independent tasks only. Flag blocked tasks without replacing them.

## Launch

1. If additional skills would help, briefly suggest them by task. Ask once
   which skills to include and wait for the user's answer. Carry forward
   skills the user already requested without asking again.
2. Record the parent branch and commit. Create one Codex chat per task, each
   with its own worktree and branch from that commit. Default to
   `gpt-6.3-astra` with `medium` reasoning unless the user specifies otherwise.
3. Keep prompts short. Add only approved skills and decisions missing from
   the source to the relevant prompts.

   > Use $implement for <task> in <source>.

4. Verify each chat uses the intended model and reasoning effort and has its
   own worktree with a named branch starting at the recorded commit. Check
   pending launches before retrying. Link the chats, report any launch failures
   and stop. The user reviews each task in its own chat.

## Follow-up

When asked to push after the last merge, wait for all selected tasks to be
merged and verified. Confirm the parent branch contains every change, push
it once and verify the remote commit.
