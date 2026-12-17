---
name: review-tests
description: Review existing or changed tests when asked whether they make sense, catch regressions, cover important cases, or are worth keeping. Identify weak assertions, misleading mocks, brittle checks, and redundant coverage.
---

# Review tests

What could break while these tests still pass? What could change safely yet make them fail? Review only unless the user asks for edits.

## Establish the expected behavior

Use the requested tests, feature, or diff. Otherwise start with current staged, unstaged, and relevant untracked changes, including changed behavior with no test changes. Read nearby tests, fixtures, and the code they exercise.

State the rule in terms of an observable outcome. Ground it in requirements, public contracts, or established usage. If the test and implementation disagree and intent is unclear, surface the ambiguity before recommending which to change.

## Challenge the tests

- **Trace the actual path.** Follow the setup through the action to the assertion. Check that the input reaches the claimed decision and that the assertion runs. A rejection for the wrong reason can satisfy a broad exception check.
- **Try a plausible regression.** Identify the assertion that would fail if the rule broke. Look for expected values computed by the same logic under test, unchanged defaults, or missing checks on saved state and side effects. For example, a test that expects a rejected withdrawal to raise can still pass if the account was debited first. Check the balance after rejection.
- **Check what mocks prove.** A stub that supplies the decision cannot prove that decision. It can still help verify how the caller handles it. An interaction check is meaningful when the interaction itself matters, such as charging a customer exactly once.
- **Try a harmless refactor.** Name a change that preserves the contract but breaks the test. Flag coupling to private calls, incidental ordering, or unrelated output when it causes real maintenance work.
- **Compare the surrounding suite.** Before reporting a gap, look for the same protection elsewhere. Prioritize realistic boundary values and failure paths with consequences. Before suggesting removal, explain what would still catch the regression. Similar tests may protect different entry points, integrations, or failure modes.

Run focused tests when useful and feasible. If a counterexample needs confirmation, compare the original and deliberately broken behavior in an isolated copy. Verify that any failure occurs for the expected reason. Distinguish observed results from predictions.

## Report findings

Lead with the most consequential findings. Give `file:line`, the concrete regression that slips through or the cost of keeping the test, and the smallest useful correction. For missing coverage, identify the input and expected outcome. Separate a product defect from a weakness in its tests.

If no material issues emerge, say so and briefly explain what the tests protect. State the scope, what ran, and any material limits. Avoid style-only findings and speculative cases.
