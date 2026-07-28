---
linear_story_id: IOT-6
linear_story_identifier: IOT-6
linear_story_title: Accessibility audit followups — required-state naming + i18n Close/Clear labels
linear_story_url: https://linear.app/iotashan/issue/IOT-6/accessibility-audit-followups-required-state-naming-i18n-closeclear
linear_story_state: Backlog
linear_team: Iotashan, LLC (IOT)
linear_project: react-native-survey-library
---

## Why

The M6 6.3 accessibility audit confirmed 14 findings and shipped 11. The two that remain both need a decision rather than a mechanical fix: screen-reader users get no indication that a question is required, and two renderer-authored control labels ("Close", "Clear") are hardcoded English regardless of the survey locale.

Business context lives in [IOT-6](https://linear.app/iotashan/issue/IOT-6/accessibility-audit-followups-required-state-naming-i18n-closeclear).

## What Changes

- Add a renderer-owned accessible-name helper that appends a localized required indicator to the accessible name of required question inputs. React Native exposes no native required-state affordance on either platform, so an authored suffix is the only portable mechanism (see `design.md`).
- Add a small renderer-owned localized string table for strings the renderer authors itself and survey-core does not provide, with a host override hook and an English fallback chain.
- Localize `OverlayHost`'s "Close" label from the renderer string table.
- Localize `ListPicker`'s "Clear" label from survey-core's existing `clearCaption` locale key, so host locale customizations continue to win.
- The accessible name stays stable across validation; required-ness is announced as a property of the field, while validation failure continues to be announced by the existing error live region.

No breaking changes. Public API grows by one optional override hook.

## Capabilities

### New Capabilities
- `accessible-names`: how the renderer composes accessible names for question inputs, including required-state indication and its relationship to validation announcements.
- `renderer-localization`: how strings the renderer authors itself (not sourced from the survey model) resolve against the survey locale, including the host override and fallback chain.

### Modified Capabilities

None — `openspec/specs/` currently has no committed capabilities.

## Impact

- New shared helper module plus a renderer string table, both consumed by question input components.
- Touches `src/overlay/OverlayHost.tsx` (Close) and `src/overlay/ListPicker.tsx` (Clear).
- Touches question components that set `accessibilityLabel` for inputs; icon-only action labels already shipped in the audit are out of scope.
- Reads `survey.locale`, `question.isRequired`, and core's `clearCaption` through `src/core/facade.ts`. survey-core stays an unmodified peerDependency.
- Note: `question.requiredText` is deprecated in survey-core 2.x in favour of `requiredMark`; neither is used for the accessible name.
