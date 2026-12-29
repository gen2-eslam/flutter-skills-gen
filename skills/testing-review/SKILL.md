---
name: testing-review
description: Audit existing Flutter tests, diagnose flaky or brittle coverage, and redesign test cases or suite structure. Use for reviews, simplification, and refactoring of existing tests. Route new standalone test writing to testing.
---

# Review and redesign Flutter tests

Default to a read-only review with actionable redesign proposals. Implement changes to existing tests only when explicitly requested. A request for a redesign plan stays read-only. Work independently even when no other skill is installed.

## Map expected behavior to evidence

1. Establish the requested feature, failing test or suite boundary. Read repository guidance, test commands, relevant product code, fixtures, helpers and design requirements. Check what the runner actually discovers, including separate device suites and skipped cases.
2. Identify the public contract and the user-visible failure each case is meant to catch. Trace setup, action and assertions. Follow helpers before concluding a check is missing. Distinguish verified requirements, current behavior and assumptions.
3. For a large suite, start with critical workflows, recently changed behavior and reported flakes. State which files were sampled and which were excluded. File counts and line coverage alone cannot establish effectiveness.
4. If permitted, run the narrowest relevant command. For suspected flakiness compare isolated and grouped runs under controlled conditions. Bound retries and record outcomes. Respect read-only constraints, external side effects and device setup. Mark unexecuted findings as static analysis.

## Probe the existing tests

Use the checks relevant to the failure. Ask which plausible broken implementation would still pass, then which harmless refactor would fail.

| Area | Evidence to look for | Redesign option |
| --- | --- | --- |
| False confidence | Wrong localized text, missing precondition, ignored exceptions, mocks supplying the answer | Establish the initial state and verify the actual transition or external outcome |
| Brittle assertions | Private methods, tree indices, implementation flags, incidental calls or exact frame counts | Assert a public result, user action or meaningful side effect |
| Timing and isolation | Real sleeps, unsettled animations, unfinished futures, leaked timers, global state or view overrides | Control the clock and completion order, pump known frames and restore state |
| Layer choice | Repeated end-to-end setup for a pure rule, duplicated checks or a fully mocked integration | Move rule variants to units, retain a representative connected flow and any distinct platform checks |
| Layout fidelity | Presence or overflow checks alone, hard-coded sums of unrelated dimensions, minimum-only fixed gaps | Assert local geometry against independent bounds at representative constraints |
| Accessibility and localization | One direction, short text only, invisible or unreachable controls | Add relevant direction, scaling, semantics or tap-target scenarios |
| Visual baselines | Unreviewed goldens, unstable fonts, time, images or renderer | Stabilize the fixture and review the visual diff before accepting changes |
| Device flows | Real side effects, shared accounts, platform dialogs skipped, weak final assertion | Isolate data and verify a meaningful end state with a suitable runner |

For design reviews, take spacing requirements from an approved reference. Check fixed gaps with upper and lower bounds. For flexible rows, compare logical edges to the inner container at different widths and check separation. Reverse logical edges in RTL. For columns, compare neighboring bounds. Distinguish a text slot from painted glyphs. Verify the intended narrow-screen fallback. Do not require a particular layout widget.

## Propose the smallest redesign

- Group findings by impact and evidence. Prioritize missed critical failures and unreliable gates over style. Mark an unconfirmed product risk as a hypothesis.
- For each affected case choose keep, strengthen, simplify, split, merge, move or retire. Explain what remains protected. Retire a case only after identifying equivalent coverage for every distinct behavior and environment.
- Provide a before/after scenario and an acceptance check. Preserve useful fixtures, architecture and naming. Introduce shared helpers only for repeated semantics. Avoid mandatory coverage ratios or a new framework.
- Example: a test checks only that a label and value have a minimum gap. A fixed spacer passes at one width while the value drifts at another. Keep the gap check, add logical edge checks at two widths, and exercise RTL if supported. A correctly aligned implementation should survive a change from Spacer to spaceBetween.
- For missing independent cases, provide a writing brief containing target, precondition, action, expected outcome, relevant variants and suggested layer. The brief can be used directly or passed to testing.

## Apply only authorized refactors

Capture baseline results first where possible. Change a small group at a time. Preserve product behavior and unrelated edits. Do not weaken assertions, increase timeouts, skip failures or replace golden baselines just to get a pass. If the test exposes a product bug, report it separately. For a test-only task, leave application code untouched.

Run affected tests and the project's relevant gates after edits. Compare old and new coverage against the same scenarios. When feasible, demonstrate that a controlled bad fixture fails for the expected reason. Report blocked checks precisely.

## Deliver the review

Lead with the highest-impact finding. For each finding give location, evidence, escaping defect or false failure, recommended change and verification. Summarize what to keep, the order of changes, test execution and remaining uncertainty. If there are no confirmed issues, say so and identify the review limits.
