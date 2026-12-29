---
name: flutter-structure-audit
description: "Review an existing Flutter app or package for maintainability, dependency cycles, feature isolation, readability and growth risks. Use for evidence-based architecture audits. Read-only. Excludes redesign, implementation and new-app selection."
---

# Audit an existing Flutter structure

Deliver a diagnosis in the user's language. Keep the repository unchanged. Never install packages, generate code or run commands that write into the checkout during a read-only review. Use an isolated copy for checks that may write if practical. Report skipped checks.

## Establish what exists

1. Read applicable repository instructions, architecture decisions, manifests, build configuration and test conventions. Identify app and package roots, SDK constraints, entry points, generated sources, routing, composition, state management and feature boundaries. Record the revision and scope. If only snippets are supplied, limit conclusions to those snippets.
2. Identify the actual organization, including hybrids. Map an ordinary feature and a high-change flow from UI event through state, rules, repository and external boundary back to rendering. Include failure, cancellation and disposal. For a narrow request, trace only the requested slice.
3. Ask two concrete change questions. What must change to add a sibling feature? What must change to extend an existing feature with a new rule or provider? Count unrelated edits separately from expected registration, tests and generated output. Distinguish client maintainability from backend throughput.

## Check the evidence

- Prefer an existing analyzer or dependency tool. Resolve relative and package URIs against the owning package. Include exports, conditional imports and re-exports. Attribute parts to their library. Separate generated wiring, test code and external dependencies from handwritten production edges. State omissions for textual scans.
- Group edges by the project's real module boundaries. Report direct mutual pairs separately from strongly connected groups and give one reproducible path per relevant cycle. A module cycle alone does not establish recursive execution. Verify representative imports manually. Use counts only with a stated denominator and method.
- Look for a widget parsing transport payloads, reading storage, or coordinating retries. Distinguish resolving dependencies in a provider factory from hidden lookups during a business operation. Check if domain rules depend on UI or transport details and whether infrastructure imports a concrete feature unnecessarily.
- Inspect large files by reasons to change. A collection of related value types can be cohesive. A state holder combining input lifecycle, policy, serialization and persistence is a candidate for separation. Identify duplicated rules and abstractions that only relay calls.
- Compare documented behavior with implementation and tests where relevant. Check session changes, stale responses, locale-sensitive cache keys, navigation back stacks, error ownership and trace preservation. Label untested failure scenarios as hypotheses. Do not infer a defect from naming or line count.
- Check which boundaries are already protected by tests and which important user behaviors could regress. Preserve intentional tradeoffs.

## Deliver

Open with the most consequential finding and one design choice worth keeping. For each finding give priority, confidence, file and symbol or line, observed dependency or behavior, change cost or user impact, smallest corrective direction and a falsifiable check. Prioritize reproducible correctness problems above speculative future complexity. Separate verified findings, hypotheses and missing evidence.

Finish with the smallest useful next investigation or change, checks run and limitations. A clean review is valid. Avoid arbitrary scores, universal folder requirements, sensitive payloads and broad migration plans.
