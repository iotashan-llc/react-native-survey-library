# Design — accessible required state and renderer-authored string localization

## Context

Two audit followups share one root cause: the renderer sometimes has to author text that survey-core does not provide, and it currently has no mechanism for that. Required state has no core string at all, and `OverlayHost`'s "Close" has no core equivalent, so both are hardcoded English today.

The required-state half was paired with an external peer (Codex `gpt-5.6-sol` at max effort, two rounds; Gemini was unavailable on this machine) because the Linear issue flagged it as needing a UX decision. The findings below are the reconciled outcome.

## Goals

- Screen-reader users can tell a question is required before attempting to submit.
- Renderer-authored strings follow the survey locale.
- Host locale customizations continue to win wherever survey-core owns the string.
- One mechanism, not two, for renderer-authored strings.

## Non-goals

- Shipping renderer translations for all 40+ locales survey-core supports. The renderer ships English and a host override; broad translation is a later decision.
- Re-labelling the icon-only action controls the audit already shipped.
- Any change to survey-core, including its locale tables.

## Decisions

### D1 — Required state is carried in the accessible name, not in accessibility props

React Native offers no prop that makes VoiceOver or TalkBack announce required state:

- `accessibilityState` supports only `disabled`, `selected`, `checked`, `busy`, `expanded`. Unknown keys create no native semantics.
- `aria-required` is a react-native-web concept. RN's native `aria-*` aliases cover busy/checked/disabled/expanded/selected, label/labelledby, hidden/live/modal, and the value props — not `required`.
- iOS `UIAccessibilityTraits` has no required trait.
- Android's `AccessibilityNodeInfo` gained a field-required API in a recent API level, but RN 0.86 exposes no prop for it.

`accessibilityHint` was rejected as the carrier: hints are user-disableable in VoiceOver settings, so required state would silently vanish for some users. `accessibilityValue` was rejected because it misrepresents required-ness as the field's value and can displace the real value.

**Decision:** append a localized indicator to the accessible name. This is the only portable option.

**Verify before implementing:** confirm against the installed RN 0.86 typings that neither `aria-required` nor an `accessibilityRequired`-style prop exists. If one does, prefer it and drop the suffix — this decision is contingent on that check. The exact Android API level was not confirmed and does not affect the outcome, since RN exposes nothing either way.

### D2 — The indicator is a renderer-owned string, not derived from the model

Rejected alternatives:

- **`requiredMark` / `requiredText`** (the visible marker, default `"*"`): screen readers announce it literally as "asterisk". It is also configurable to empty, and `requiredText` is deprecated in survey-core 2.x in favour of `requiredMark`. Either way it is a visual marker, not an announcement.
- **Deriving a word from `requiredError`** ("Response required."): sentence structure varies across locales, so a substring extraction is not portable, and it couples a standing field property to validation copy.

### D3 — No marker stripping; the model already keeps them separate

`processedTitle` and `locTitle` do **not** embed the required marker. survey-core exposes the marker separately through `requiredMark` plus the `isRequireTextOnStart` / `isRequireTextBeforeTitle` / `isRequireTextAfterTitle` flags, and the view layer composes the visible title from them.

So there is no double-announcement risk from the model side, and no need to parse asterisks out of titles — which would have been unsafe anyway, since a host title may legitimately contain one. The requirement this places on the renderer is narrow: the title renderer must keep its visual marker out of accessible text.

### D4 — Accessible names stay stable across validation

Required-ness is a standing property of the field, announced on focus. Validation failure is a discrete event already announced by `QuestionErrors`' `role="alert"` + assertive live region. Mutating the accessible name on validation would fire a second announcement competing with the alert, so the name does not change.

### D5 — One string table, two consumers, with a defined fallback chain

Resolution order for renderer-authored strings: **host override → renderer table entry for the active locale → English**. A blank or non-string override falls through rather than rendering empty.

"Clear" is *not* in this table — survey-core has `clearCaption`, so `ListPicker` reads it from core and host customizations keep working. Reusing `modalCancelButtonText` for "Close" was rejected: it is localized everywhere for free, but dismissing an overlay is not cancelling, and shipping a knowingly wrong word is worse than an untranslated correct one.

### D6 — Resolution is per-survey, not global module state

Two surveys can be mounted at once with different locales and different overrides. Strings resolve at render time against the active survey's locale, so a runtime locale change is picked up without a remount.

## Risks and trade-offs

- **English fallback in untranslated locales.** A survey in a locale the renderer does not translate announces an English "required". Mitigated by the host override. The alternative — shipping and maintaining 40+ renderer translations — is deliberately rejected as premature.
- **Suffix ordering assumes a grammar.** `"<name>, required"` reads naturally in English and many languages but not all. Deliberately not solved with a full name-formatting template; if a supported locale needs it, the override hook is the escape hatch, and the table's shape should not foreclose moving to a formatter later.
- **Compound questions.** Whether required state belongs on the group, each focusable child, or both is unresolved — see open questions. Announcing it on every child of a multi-input question would be repetitive.
- **Tests cannot prove speech.** Jest and RNTL verify the props that are rendered, not what VoiceOver or TalkBack actually say. Real screen-reader verification belongs to the on-device pass in the release-gates change.

## Open questions

- Should required state be announced on the group, on each focusable child, or both, for multi-input question types?
- Where should the host override live — a `<Survey>` prop, the theme provider, or a dedicated localization prop — given it must be reachable from every question component without global mutable state?
- Should the renderer ship a small set of common-locale translations rather than English only, and if so which locales?
