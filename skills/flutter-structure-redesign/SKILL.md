---
name: flutter-structure-redesign
description: "Design a target architecture and incremental migration for an existing Flutter codebase. Use for restructuring, untangling features or planning a modular refactor. Provide a plan by default. Implement only explicitly requested migration work."
---

# Redesign an existing Flutter app

Work in the user's language. Use a supplied audit as a lead and verify it against current sources. An audit file or a second skill is never required. If source is missing, use the supplied structure and label unresolved assumptions. Do not edit the checkout for a design request.

## Choose the smallest useful change

1. Read applicable instructions, decisions, package and generation configuration, test helpers and entry points. Trace the proposed change through callers, state, data, navigation, dependency lifetimes and tests. Record current behavior, constraints and the pain the redesign must remove.
2. Compare keeping the current layout with a local boundary fix and a wider modular split. Evaluate both adding a sibling feature and extending an existing rule. Consider number of unrelated edits, ownership, discoverability, test isolation, build overhead and reversibility. Reject broad moves that only rename paths.
3. Preserve the existing state, routing and injection tools unless replacement addresses a demonstrated requirement. Keep simple screens simple. For complex workflows, prefer a coordinator that owns transitions, immutable inputs and explicit results. Keep validation and policy independently testable. Keep transport mapping at the data boundary.
4. Assign every shared concept an owner. Let consumers depend on a narrow public surface. Break a reverse edge with a typed result, callback, consumer-owned interface or application-level composition. For example, let a flow return a destination intent and let the shell select its tab. Trace back navigation and deep links. Avoid global event buses and miscellaneous shared folders.
5. Keep startup ordering, deferred dependencies, disposal, cache isolation and error reporting intact. Separate reusable infrastructure from app wiring. A selective export improves discovery but cannot enforce privacy alone. Add a boundary test when violations recur. Consider package extraction only with concrete reuse, team ownership or enforcement benefits that justify generation and dependency costs.

## Return a reviewable design

- State the constraint, preferred option, rejected alternative and tradeoff. Show current and proposed dependency arrows, a minimal tree for affected paths and a mapping of old owner to new owner, consumers and allowed imports.
- Walk one real user action through the target, including failure. Explain where a future rule and a sibling feature would be added.
- Propose small, independently reversible slices. Start with observable behavior tests, introduce the narrow seam, migrate callers, then remove obsolete paths. Specify touched areas, prerequisites, acceptance checks and rollback for each slice. Keep behavior changes separate.
- Where legacy violations exist, baseline specific edges, reject new violations and shrink the list as edges disappear. Do not weaken stricter existing rules. Measure the same scope before and after. A smaller file count alone is not success.

## If implementation was requested

Follow repository instructions and the requested scope. Preserve unrelated changes. Establish a baseline, add focused characterization tests, implement the approved slices and run relevant format, generation, analysis and test commands. Use flutter analyze and flutter test for standard apps, adapted to workspace tooling. Verify generated diffs and report failed or blocked checks separately from regressions. Do not publish or perform remote operations without authorization.
