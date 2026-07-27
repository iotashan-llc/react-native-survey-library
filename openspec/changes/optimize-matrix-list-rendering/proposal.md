---
linear_story_id: IOT-5
linear_story_identifier: IOT-5
linear_story_title: Performance pass — matrix/list virtualization + tagbox VM scope
linear_story_url: https://linear.app/iotashan/issue/IOT-5/performance-pass-matrixlist-virtualization-tagbox-vm-scope
linear_story_state: Backlog
linear_team: Iotashan, LLC (IOT)
linear_project: react-native-survey-library
---

## Why

The M6 6.2 performance audit confirmed 5 findings and shipped 1. The largest remaining cost is that `MatrixGrid` renders every `matrixdynamic` row eagerly, so a survey with an unbounded row count pays full mount and layout cost for rows that are nowhere near the viewport.

Business context lives in [IOT-5](https://linear.app/iotashan/issue/IOT-5/performance-pass-matrixlist-virtualization-tagbox-vm-scope).

## What Changes

- Render only the matrix rows intersecting a viewport window, with spacer views preserving total scroll height above and below the window.
- Keep the existing `ScrollView`-based grid. The survey's single outer vertical `ScrollView` makes a nested `VirtualizedList` invalid, so windowing is computed from scroll position and row geometry rather than delegated to `FlatList`.
- Preserve the existing grid contract exactly: the owner still resolves column widths and hands `MatrixGrid` a fully-resolved contract, and per-row reactivity through `MatrixGridRowSubscriber` is unchanged for rendered rows.
- Apply windowing to both the wide grid path and the mobile stacked-card path.
- Narrow `TagboxQuestion`'s opener view-model subscription so opener renders are not driven by unrelated view-model notifications.
- Windowing stays behaviour-preserving: with few enough rows to fit the window, output is identical to today.

No breaking changes, no host API changes.

## Capabilities

### New Capabilities
- `matrix-row-windowing`: which matrix rows are rendered for a given viewport, how total scroll height is preserved, and what must remain behaviourally identical to eager rendering.
- `question-subscription-scope`: which model notifications a question component is allowed to re-render on, so reactivity stays correct while over-subscription is treated as a defect.

### Modified Capabilities

None — `openspec/specs/` currently has no committed capabilities.

## Impact

- `src/components/matrix/MatrixGrid.tsx` gains windowing; the grid contract and `src/layout/matrix-column-widths.ts` are unchanged.
- Requires viewport/scroll-offset information to reach the grid, which is a new coordination point between the survey scroll container and matrix questions.
- `src/questions/TagboxQuestion.tsx` subscription scope only; its non-creating `dropdownListModelValue` backing-field discipline must be preserved.
- Risk area: measurement of variable row heights, and correctness of drag reorder and detail-row expansion for rows outside the window.
