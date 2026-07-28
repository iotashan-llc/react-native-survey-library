# Design — RTL slider mirroring

## Context

`SliderQuestion.tsx` positions its moving parts with absolute percentages at four sites: the thumb (`left: ${getPercent(value)}%`), the track fill (`left: getTrackPercentLeft()%` / `right: getTrackPercentRight()%`), a second thumb-position site, and the tick/value labels. Absolute `left`/`right` are physical, not logical, so React Native does not flip them under RTL — the slider renders unmirrored while everything around it mirrors.

`src/theme-rn/recipes/slider.ts` has no RTL branch at all, unlike the recipes that already take a `mode` argument.

The M6 audit fixed 7 of 8 RTL findings but deliberately left this one: mirroring the recipe margins alone would break LTR, because the component's physical percentages would no longer agree with the recipe's spacing.

## Goals

- Under RTL, increasing slider values progress in the reading direction.
- LTR output is byte-identical to today.
- Direction comes from the same signal as the rest of the renderer.

## Non-goals

- Changing the slider's value model, range semantics, or the underlying slider peer dependency.
- RTL work on other question types — the other audit findings already shipped.

## Decisions

### D1 — Mirror by swapping the physical edge, gated on `mode.rtl`

`mode.rtl` already exists on the theme context (`src/theme-rn/provider.tsx`), defaulting to `I18nManager.isRTL` and overridable by the host. It is a select-time input, which is exactly the right granularity: no new plumbing, and a host override is honoured.

For each position site, RTL emits the percentage against the opposite edge (`right` where LTR uses `left`, and vice versa for the track fill's two ends).

Considered and rejected: **logical `start`/`end` style properties**. They are the more idiomatic fix, but they resolve from `I18nManager.isRTL` — ambient process state — rather than from the renderer's own direction mode, so a host that overrides direction without flipping `I18nManager` would get a slider disagreeing with the rest of the survey. Percentage swapping keyed on `mode.rtl` keeps one source of truth.

### D2 — Component and recipe change together

The component owns the percentages and the recipe owns the directional margins. Both are gated on the same `mode.rtl` in the same change. The recipe gains the `mode` argument the other direction-aware recipes already take.

### D3 — Gestures mirror with the geometry

Position-to-value mapping must invert under RTL, or the thumb will fight the finger. This is the defect most likely to be missed, since it is invisible in a static render test: a drag toward the left edge under RTL must *increase* the value. Both drag and track-tap paths need it.

## Risks and trade-offs

- **Silent LTR regression** is the primary risk, which is why the LTR-unchanged guard is a spec scenario rather than an afterthought.
- **Range sliders** have two handles plus a segment between them; a partial mirror that flips handles but not the segment is an easy mistake.
- **The underlying slider peer dependency may do its own RTL handling**, which could double-flip. Check what `@react-native-community/slider` does under RTL before assuming the renderer owns all of it — if the peer already mirrors, the fix is narrower than it looks.
- **`I18nManager.isRTL` requires an app reload** to change on device, so manual verification needs a genuinely RTL-configured build or an explicit host override.

## Open questions

- Does the slider peer dependency mirror natively under RTL, and does that overlap with any of the four position sites?
- Are the tick labels positioned independently of the thumb, or do they share a helper that can be mirrored once?
