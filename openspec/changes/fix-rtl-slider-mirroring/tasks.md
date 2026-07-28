# Tasks — RTL slider mirroring

TDD throughout: each implementation task is preceded by its failing test, observed failing before the implementation lands.

## 1. Establish what the renderer actually owns

- [ ] 1.1 Install dependencies (`node_modules` is absent in this working copy).
- [ ] 1.2 Determine whether `@react-native-community/slider` already mirrors under RTL, and which of the four position sites in `SliderQuestion.tsx` that overlaps. Record the finding in `design.md`.
- [ ] 1.3 If the peer mirrors natively, narrow the scope before implementing so the fix does not double-flip.
- [ ] 1.4 Confirm whether tick labels share a positioning helper with the thumb or position independently.

## 2. LTR regression guard first

- [ ] 2.1 Write tests pinning current LTR output for thumb position, track fill, tick/value label positions, and recipe spacing. These must pass before any change.
- [ ] 2.2 Confirm they stay green after every subsequent task in this change.

## 3. Mirrored geometry

- [ ] 3.1 Write a failing test that a value at 25% of range positions the thumb 25% from the right edge under RTL.
- [ ] 3.2 Write a failing test that the filled track segment extends from the right edge toward the thumb under RTL.
- [ ] 3.3 Write a failing test that tick and value labels align to the same mirrored coordinate as the values they label.
- [ ] 3.4 Write a failing test for a two-handle range slider: both handles and the segment between them mirror, with the lower-value handle nearer the right edge.
- [ ] 3.5 Implement mirroring at the four position sites in `src/questions/SliderQuestion.tsx`, gated on the theme context's `mode.rtl`.

## 4. Recipe direction awareness

- [ ] 4.1 Write a failing test that slider recipe margins mirror under RTL and are unchanged under LTR.
- [ ] 4.2 Add the `mode` argument to `src/theme-rn/recipes/slider.ts` following the convention already used by the direction-aware recipes, and branch its directional spacing.
- [ ] 4.3 Confirm component and recipe are consistent in both directions — neither mirrors alone.

## 5. Gesture mapping

- [ ] 5.1 Write a failing test that dragging toward the left edge under RTL increases the committed value.
- [ ] 5.2 Write a failing test that tapping a track position under RTL commits the value whose mirrored position is that point.
- [ ] 5.3 Write a failing test that LTR drag and tap mapping is unchanged.
- [ ] 5.4 Invert position-to-value mapping under RTL for both the drag and track-tap paths.

## 6. Host-controlled direction

- [ ] 6.1 Write a failing test that an explicit host direction override mirrors the slider even when the ambient platform direction differs.
- [ ] 6.2 Confirm the slider reads only `mode.rtl` and never `I18nManager.isRTL` directly at render time.

## 7. Verify and validate

- [ ] 7.1 Run the full test suite and observe it green, including the task 2 LTR guards.
- [ ] 7.2 Run lint.
- [ ] 7.3 Run `openspec validate fix-rtl-slider-mirroring --strict`.
- [ ] 7.4 Note that visual RTL confirmation on a real RTL build is covered by the on-device pass in `v1-release-gates`.
