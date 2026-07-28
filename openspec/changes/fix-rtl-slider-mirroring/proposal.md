---
linear_story_id: IOT-8
linear_story_identifier: IOT-8
linear_story_title: "RTL: slider question doesn't mirror thumb/track position"
linear_story_url: https://linear.app/iotashan/issue/IOT-8/rtl-slider-question-doesnt-mirror-thumbtrack-position
linear_story_state: Backlog
linear_team: Iotashan, LLC (IOT)
linear_project: react-native-survey-library
---

## Why

The M6 RTL audit confirmed 8 findings and shipped 7. The remaining one is a real rendering bug: the slider positions its thumb, filled track, and value labels with absolute `left`/`right` percentages, which do not mirror under RTL. In an RTL locale the slider reads backwards — the thumb sits on the wrong side relative to the value.

Business context lives in [IOT-8](https://linear.app/iotashan/issue/IOT-8/rtl-slider-question-doesnt-mirror-thumbtrack-position).

## What Changes

- Mirror the slider's thumb position, track fill, and tick/value label positions when the theme context reports RTL.
- Coordinate the component and its style recipe in one change: `SliderQuestion.tsx` owns the percentage positions and `theme-rn/recipes/slider.ts` owns the directional margins. Changing only the recipe would break LTR, which is why the audit did not ship an isolated fix.
- Gate all mirroring on the existing select-time `mode.rtl` from the theme context, consistent with how the rest of the renderer resolves direction.
- LTR rendering is unchanged.

No breaking changes.

## Capabilities

### New Capabilities
- `rtl-mirroring`: which visual elements must mirror under RTL and which must not, and that direction resolves from the theme context's select-time mode rather than from ambient platform state read at render time.

### Modified Capabilities

None — `openspec/specs/` currently has no committed capabilities.

## Impact

- `src/questions/SliderQuestion.tsx`: the four position sites currently emitting `left`/`right` percentages.
- `src/theme-rn/recipes/slider.ts`: directional margins, which today have no RTL branch.
- Depends on `mode.rtl` already supplied by `src/theme-rn/provider.tsx`; no new plumbing expected.
- Interacts with drag/gesture handling — a mirrored track must also map gesture position back to the correct value.
