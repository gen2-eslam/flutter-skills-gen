---
name: testing
description: Write new Flutter tests and add missing regression cases for Dart logic, widget behavior, layout fidelity, accessibility, and integrated user journeys. Use when translating a Flutter design or regression into testable expectations. Route audits and redesign of existing suites to testing-review.
---

# Flutter testing

If given a review, use its accepted gaps as inputs and check existing coverage before adding cases. Start with the defect the test should catch. Choose the smallest test that can observe it.

## Establish scope

- For a writing plan, return proposed cases only. For an audit or redesign of existing tests, use testing-review when available. For implementation, limit edits to the requested tests and necessary fixtures or helpers. Report product defects separately unless fixing them is in scope.
- Read applicable repository instructions, the target code, nearby tests, test documentation and dependency versions. Reuse the project's runner, app wrapper, fixtures, localization, fonts and fakes. Avoid imposing a state management library, folder structure or dependency.
- Derive expected behavior from an approved design, acceptance criteria, public contract or confirmed bug. Distinguish characterization of current behavior from a new requirement. State uncertainty when a missing decision affects the expected result.

## Select the test

| Observable risk | Smallest useful check |
| --- | --- |
| Incorrect calculation, parse, mapping, validation or state transition | Unit test the public operation with representative inputs and a relevant boundary or failure |
| Incorrect request or recovery from a failed response | Exercise the real serializer or client against a fake transport and assert the wire contract or resulting state |
| Wrong UI state, gesture, navigation, layout or semantics | Pump the real widget inside the smallest representative app shell |
| Regression in a stable visual component | Add a focused golden if a reviewed baseline and reproducible renderer are available |
| Broken wiring across screens | Run a flow with real routing and controlled dependencies when possible |
| Device plugin, native dialog or system interaction | Use the configured device runner with native support, such as Patrol, when required |

Prefer a few critical device journeys. Avoid duplicating the same assertion at each layer. Use a profile-mode benchmark on a representative device for a performance claim.

## Write a focused test

1. Name the condition and observable outcome. Arrange deterministic data, perform a user action or public call, and assert the meaningful result. Cover only applicable states, such as empty, loading, success, error and retry.
2. Fake external boundaries. Control time, random input, storage and network. For duplicate submission, keep the first call pending with a controlled future, submit again, verify one external call, complete the future and check recovery.
3. Scope finders to the component. Prefer accessible labels, localized strings or stable keys. Verify a positive precondition before an absence check. Avoid relying on widget order, private methods or incidental rebuild counts.
4. Pump the frame that exposes the state. Advance known durations for debounces and animations. Use pumpAndSettle only when the tree can settle. Dispose owned resources and restore view settings, semantics and global overrides after each case.
5. Extract a helper once repeated checks share the same meaning. Include the scenario, expected relation and measured values in failures. Skip pass-through tests with no independent behavior.

## Translate designs into checks

For each important relationship, record what stays fixed, what stretches, and what happens when content runs out of space. Use the approved design or tokens for dimensions. Treat a generated mockup as a proposal until accepted. If the reference only shows one width, document assumptions about other widths.

| Design intent | Assertion after layout |
| --- | --- |
| Icon and label form one group | Check the same line and a bounded gap. A minimum alone misses excessive whitespace |
| Label and value sit at opposite edges | Compare logical start and end to the inner content bounds at two widths. Check separation and vertical alignment if required |
| Repeated buttons or tiles | Compare widths and adjacent gaps independently. Check outer insets separately |
| Stacked sections | Measure the next top minus the previous bottom. Avoid summing unrelated heights |
| Long content | Verify the agreed wrapping, truncation or stacking behavior and that the primary action remains reachable |

Measure rendered geometry with tester.getRect after pumping. Choose the correct boundary. An Expanded text box may fill its slot even when the visible text is misplaced. When glyph position matters, measure selection boxes in global coordinates or use a focused visual check. Derive expected values independently of the implementation under test.

Example inside a widget test with unique finders for the inner content area and two tightly bounded children on one line. Supply minGap and tolerance from the scenario in logical pixels.

```dart
final area = tester.getRect(content);
final a = tester.getRect(label);
final b = tester.getRect(value);
final rtl = Directionality.of(tester.element(content)) == TextDirection.rtl;
final startInset = rtl ? area.right - a.right : a.left - area.left;
final endInset = rtl ? b.left - area.left : area.right - b.right;
final gap = rtl ? a.left - b.right : b.left - a.right;

expect(startInset, closeTo(0, tolerance), reason: 'Label at logical start');
expect(endInset, closeTo(0, tolerance), reason: 'Value at logical end');
expect(a.top < b.bottom && b.top < a.bottom, isTrue, reason: 'Same line');
expect(gap, greaterThanOrEqualTo(minGap), reason: 'Readable separation');
```

A fixed gap can accidentally pass at the design width. Repeat at a wider constraint while keeping the data unchanged. Accept any implementation that satisfies the relationship, including spaceBetween, Spacer or flexible children. For a stacked fallback, assert the vertical relationship instead.

## Select variations by risk

- Start at the reference size. Add a narrow constraint for overflow, a wide one for edge alignment, or a breakpoint on either side of a layout change. Use actual constraints and the app's scaling rules. Restore any modified test view.
- Exercise supported text directions, realistic long translations and increased text scale where relevant. Check actionable labels, platform tap targets and contrast with Flutter's semantics and accessibility matchers as applicable. Avoid a full Cartesian product for every component.
- For goldens, stabilize fonts, images, data, time, animation, viewport, pixel ratio, locale, theme and renderer. Review the initial image and each intentional change. Never regenerate expectations merely to turn a failure green.
- For device flows, confirm a safe environment, disposable data and authorization for side effects. Stop before unapproved live operations. Verify a meaningful final state and clean up test-owned data.

## Verify and report

Run the focused test first, then applicable project gates, typically flutter analyze and flutter test. Use the project's separate device command only when appropriate. For regressions, show that the case fails for the intended reason before the fix when feasible. Use an isolated fixture for a negative control if product edits are outside scope.

Report covered behavior, changed files, commands and observed outcomes, skipped checks with reasons, and unresolved assumptions. Separate setup failures from failing assertions. Never claim execution from inspection alone.
