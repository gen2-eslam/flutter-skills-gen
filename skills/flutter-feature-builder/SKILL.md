---
name: flutter-feature-builder
description: "Plan or implement a new feature in an existing Flutter application using its current architecture, UI conventions and testing tools. Use for a new screen, workflow or capability. Excludes app-wide redesign and greenfield architecture selection."
---

# Build a feature that fits the existing Flutter app

Respond in the user's language. Match the requested mode. For a plan, return a change map without editing. For implementation, complete the feature through verification. If no repository or representative files are available, state what is missing and give a provisional plan instead of inventing project conventions.

## Discover conventions before writing

- Read applicable instructions, package manifests, build configuration, test guidance and relevant design decisions. Identify the owning package and inspect the working tree.
- Trace the nearest working feature with similar behavior from entry point through UI, state, data and tests. Check a second example when conventions conflict. Prefer maintained examples and documented boundaries over copying legacy exceptions.
- Record the patterns that matter including naming, paths, state and disposal, injection lifetime, routing, transport, mapping, failures, localization, design tokens, generation and test helpers. Cite the exemplar and justify any departure.
- Define user-visible acceptance criteria, inputs, permissions, data ownership and external contracts. Check available API schemas and fixtures. If a required contract is unknown, isolate the dependency, identify the gap and continue safe independent work. Never invent production endpoints or silently ship fake responses.

## Choose scope

Extend an existing feature when it owns the same rules and lifecycle. Add a sibling module for an independently navigable or owned capability. For a small static page, a view, localized resources, entry point and widget test may suffice. For a remote workflow, use the project's existing data boundary, mapping, state and UI conventions. Introduce a domain rule only where it adds meaning.

List new and modified paths and the intended dependency direction. Keep changes local. Use existing public contracts for other features. Return typed outcomes or use the app's coordinator when crossing modules. Do not import another feature's private state holder or transport implementation to avoid wiring.

## Implement a thin end-to-end slice when requested

1. Express acceptance criteria as the smallest meaningful tests using existing helpers. For a new business rule cover success and a boundary case. For remote data cover representative mapping and failure. Prefer deterministic fakes to live services.
2. Connect the real entry point, route arguments, back behavior, dependency registration and state lifetime. Keep lookups at the project's composition points. Avoid unrelated framework migrations and generic base classes.
3. Keep transport decoding and serialization out of widgets. Follow the app's error pipeline, preserve the original trace when transforming exceptions, report once at the designated boundary and avoid logging private data. Ensure a completed operation leaves loading. Address duplicate submission, stale results, disposal or session changes where applicable.
4. Render the relevant initial, loading, empty, success, failure and recovery states. Reuse components, spacing, typography and localization. Prefer UI UX Pro Max for UI/UX guidance when available and appropriate. Keep the existing product design and accessibility requirements authoritative. No additional tool is required.
5. Exercise the primary action and a realistic failure or edge case. Verify narrow layouts, text scaling and supported reading directions where relevant. Test visible relationships such as trailing action alignment and minimum spacing instead of asserting the exact Row or Spacer implementation. Add integration coverage when a risk crosses real app or platform boundaries.
6. Run repository-specific generation only when inputs changed. Format changed code, review the diff, run focused tests and applicable project gates such as flutter analyze and flutter test. Respect existing workspace wrappers. Preserve unrelated work and avoid production side effects.

## Handoff

Summarize the chosen exemplar, feature entry point, behavior, integration points and tests. State what passed, failed or could not run, including any unresolved external dependency. For a plan-only request give these as proposed changes and checks. Keep unrelated architecture concerns separate.
