---
name: flutter-error-handling
description: Design, review, or extend a Flutter or Dart error handler. Use for typed failures, repository guards, original stack traces, duplicate crash reports, or errors introduced by a new package or operation.
---

# Flutter error handling

## Start with one operation

Respect the requested mode. For design or review, return a proposed flow, gaps and tests without editing files. For implementation, change only the affected paths. Follow local instructions and preserve existing public contracts, state management, dependency injection and reporting choices.

Trace one successful call and one failure from the SDK or service to the UI. Identify where the error first becomes observable, who translates it, who reports it, and how the caller finishes loading. Inspect existing recovery, cleanup and retry behavior before replacing a catch block.

For a new handler, begin with a typed failure, one conversion path and a result boundary. Add an adapter only when an external contract needs translation. Add a reporter only when diagnostics are in scope. Avoid a class per status code or a new package for each responsibility.

## Choose a single path

| Responsibility | Decision |
| --- | --- |
| Adapter | Interpret SDK-specific types and codes near the operation. Keep transport and plugin objects out of domain state. |
| Handler | Coordinate classification and the reporting decision. Reuse a top-level function, static method or injected service. Use injection when dependencies vary. |
| Failure mapping | Use one pure factory or mapper. Preserve safe field errors, stable codes and retry hints. Keep extensions narrow and free of logging. |
| Repository | Await work inside one guard and return the existing result type on success or failure. Keep meaningful fallback and cleanup. |
| Presentation | Use localized, actionable messages. Finish loading on success, failure and cancellation. Preserve form input and support safe retries. |

Do not require every layer to catch the same error. A direct operation outside a repository can use the same handler. Handle stream errors at the subscription or transformation boundary. A guard around stream creation cannot catch later events.

Model distinct recovery decisions. For example, field validation needs inline feedback, an unavailable network may allow retry, and a malformed response may require investigation. Treat unknown errors as unexpected. Classify decoding failures only in a verified decoding context. Avoid assuming every TypeError came from the server.

## Preserve the first useful trace

Capture the caught object and trace together. Use rethrow for an unchanged exception. When converting a thrown error, attach the original trace to the replacement. When returning a failure directly, pass the trace to the mapper.

Example adapter pattern, with placeholder names for the application's own types and functions:

```dart
try {
  return await readValue();
} on AppException {
  rethrow;
} on Object catch (error, stack) {
  final mapped = normalizeAndReportIfNeeded(
    error, stack, operation: 'Storage.read',
  );
  Error.throwWithStackTrace(mapped, stack);
}
```

Use this pattern only where the adapter must throw a normalized exception. If the repository already handles the raw error correctly, let it do so. When a wrapper exposes a verified earlier cause and trace, preserve that pair. Never replace a captured trace with StackTrace.current.

Keep the original trace and stable operation accessible on caught failures or their diagnostic context. A business rejection created without a throw can have no trace. Exclude diagnostic-only fields from UI equality. Preserve existing semantic equality and avoid retaining raw SDK payloads.

## Assign reporting ownership

Choose one owner for each raw error, normally the first boundary that converts it. Make the normalized path explicit so that later guards and screens never report the same event again. Check existing ownership before assuming an application exception was already reported. Keep global handlers for uncaught errors and preserve existing framework callbacks.

- Treat expected validation, ordinary cancellation and documented missing values according to the operation contract. Usually skip crash reports for these outcomes.
- For eligible unexpected errors, pass a safe description, the original trace and a stable operation to the existing reporter. Use per-event metadata. Keep handled errors non-fatal.
- Exclude credentials, identifiers, user input, local paths, payloads, raw exception text and sensitive URLs. Check formatting and metadata as well as logs.
- Isolate synchronous and asynchronous reporter failures. A broken reporter must not mask the original result, hang the caller or recursively report itself.

## Extend for a dependency

When a dependency changes or a new method is used, inspect the actual calls even if the version stayed fixed.

1. Resolve the selected version, overrides and platform implementation from the lockfile, package configuration and installed source. For public packages, search version-matched official docs, release notes, source and tests. Keep private package details local. If offline, state what remains unverified.
2. Follow the wrapper to the signal the app receives. Check thrown objects, Future failures, stream events, documented null or false values, cancellation and platform codes. Scope codes to the plugin and operation. Avoid message matching and invented codes.
3. For each relevant gap record the operation, version/platform, evidence location, signal, recovery, mapping, report owner and test. Reuse existing coverage. Add a failure type only when it changes behavior or policy.

For storage, distinguish an absent key from a failed read. A failed read must not silently erase data or end a session. Check write outcomes before claiming success. For a timed-out non-idempotent write, verify the outcome before retrying. Avoid destructive recovery without explicit authorization.

## Verify and hand off

For implementation, run focused tests with fake adapters and a fake reporter, then the project's analysis and test commands. Typical Flutter gates are `flutter analyze` and `flutter test`. Avoid production calls and live crash reports.

- Exercise success, expected rejection, unknown failure and each new signal. Verify recovery and terminal UI state.
- Throw from a named test helper. Confirm its frame survives translation in both the failure and the captured report. Compare meaningful frames rather than trace object identity.
- Assert one report for an eligible error across all layers and zero for expected outcomes. Simulate reporter failure and check that safe output excludes sentinel secrets.
- Recheck adjacent behavior, such as existing validation after adding storage. Test stream errors, cancellation or uncertain writes when applicable.

Summarize the resulting flow, evidence, changed or proposed mappings, tests actually run and remaining uncertainty. Never infer live delivery from a fake sink.
