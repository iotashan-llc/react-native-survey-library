# Tasks — accessible required state and renderer-authored string localization

TDD throughout: each implementation task is preceded by its failing test, observed failing before the implementation lands.

## 1. Verify the design's blocking assumption

- [ ] 1.1 Install dependencies (`node_modules` is absent in this working copy) so RN typings and the test runner are available.
- [ ] 1.2 Confirm against the installed RN 0.86 `AccessibilityProps` typings that no `aria-required`, `accessibilityRequired`, or required-bearing `accessibilityState` key exists. Record the result in `design.md` D1.
- [ ] 1.3 If a native required prop does exist, stop and revise `design.md` D1 before writing any code — the suffix approach is contingent on this check.

## 2. Renderer string table and resolution

- [ ] 2.1 Write failing tests for the resolution chain: host override wins, then locale entry, then English fallback.
- [ ] 2.2 Write failing tests for a blank, whitespace-only, and non-string host override falling through to the next source.
- [ ] 2.3 Write a failing test that two concurrently mounted surveys with different locales and overrides resolve independently.
- [ ] 2.4 Write a failing test that a runtime `survey.locale` change is reflected without remount.
- [ ] 2.5 Implement the renderer string table and its resolver, scoped per survey/renderer instance with no global mutable state.
- [ ] 2.6 Decide and implement how the host override reaches question components (open question in `design.md`); document the chosen mechanism there.

## 3. Accessible-name helper

- [ ] 3.1 Write failing tests for the helper: required question gets the indicator appended, optional question does not.
- [ ] 3.2 Write failing tests for the title fallback chain (title present → title; no title → question name).
- [ ] 3.3 Write a failing test that a host title legitimately containing `*` keeps it verbatim.
- [ ] 3.4 Write failing tests that the indicator is not derived from `requiredMark`: `requiredMark` of `"*"` does not appear via required handling, and `requiredMark` of `""` still yields the indicator.
- [ ] 3.5 Write a failing test that the helper is pure and does not mutate the question model.
- [ ] 3.6 Implement the helper, resolving its indicator through the string table from task 2 and importing any survey-core types via `src/core/facade.ts`.

## 4. Validation-announcement interaction

- [ ] 4.1 Write a failing test that a required question's accessible name is identical before and after a validation failure.
- [ ] 4.2 Write a failing test that the validation message is not appended to the accessible name and the existing error live region still announces it.
- [ ] 4.3 Confirm the title renderer does not expose the visible required marker to accessible text; add a regression test if it currently can.

## 5. Adopt the helper across question inputs

- [ ] 5.1 Enumerate every question component that sets an `accessibilityLabel` for an input (as opposed to an icon-only action control) and record the list.
- [ ] 5.2 Write failing per-component tests asserting required-state naming for each input in that list.
- [ ] 5.3 Migrate each component to the shared helper, preserving its existing semantic title choice (`title` vs `processedTitle`) rather than normalizing it in this change.
- [ ] 5.4 Resolve the compound-question open question — group, each child, or both — and cover the chosen behavior with tests.

## 6. Localize the two hardcoded labels

- [ ] 6.1 Write a failing test that `ListPicker`'s clear control uses survey-core's `clearCaption` for a non-English locale.
- [ ] 6.2 Write a failing test that a host override of `clearCaption` through survey-core's localization API is reflected.
- [ ] 6.3 Replace the hardcoded `"Clear"` in `src/overlay/ListPicker.tsx` with the core-sourced caption.
- [ ] 6.4 Write a failing test that `OverlayHost`'s close control resolves from the renderer string table, including the English fallback for an untranslated locale.
- [ ] 6.5 Replace the hardcoded `"Close"` in `src/overlay/OverlayHost.tsx` with the table-sourced label.

## 7. Verify and validate

- [ ] 7.1 Run the full test suite and observe it green.
- [ ] 7.2 Run lint and confirm the facade-import rule is satisfied.
- [ ] 7.3 Run `openspec validate improve-a11y-required-and-i18n-labels --strict`.
- [ ] 7.4 Note in the change that real screen-reader speech verification is covered by the on-device pass in `v1-release-gates`, not by this suite.
