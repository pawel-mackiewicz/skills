---
name: check-domain-rules
description: Review current Git changes for business rules or invariants implemented outside directories named domain. Use when checking whether domain logic belongs in the domain layer.
---

# Check domain rules

Review only; change code only when asked.

- Use the requested diff or base. Otherwise inspect staged, unstaged, and untracked files with `git status --short`, `git diff`, `git diff --cached`, and `git ls-files --others --exclude-standard`.
- Read existing domain docs (`CONTEXT.md`, `docs/domain-rules.md`, relevant ADRs) when present. Inspect surrounding code, callers, and existing domain implementations to understand each changed rule.
- Treat any directory named `domain` as the domain layer, including paths such as `app/main/domain`.
- Look outside it for business decisions: eligibility, allowed state changes, availability, pricing, limits, and relationships between domain values. Check use cases, read queries, validators, SQL, and helpers too.
- Flag rules added, changed, moved, or duplicated by this diff. Follow related code as needed; leave unrelated existing issues out.
- Confirm the code owns a business decision rather than calling a domain method. Do not flag orchestration, input parsing, transport checks, persistence plumbing, presentation, or tests merely asserting a rule. A read query can still contain a misplaced business rule.

Keep findings brief. For each, give `file:line`, the rule, why it belongs in the domain, and the smallest suitable change. If none, say: "No domain rules outside `/domain` found in the reviewed changes." Mention any material review limits. Do not invent findings.
