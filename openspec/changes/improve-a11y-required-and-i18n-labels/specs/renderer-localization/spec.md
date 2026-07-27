## ADDED Requirements

### Requirement: Model-sourced strings resolve through survey-core

Strings that survey-core already owns SHALL be read from survey-core rather than re-authored by the renderer, so host locale customizations continue to apply. The `ListPicker` clear control SHALL take its accessible label from survey-core's `clearCaption` locale entry.

#### Scenario: Clear control in a non-English locale

- **WHEN** the survey locale is set to a locale survey-core translates and the list picker renders its clear control
- **THEN** the control's accessible label is survey-core's `clearCaption` for that locale

#### Scenario: Host customizes the clear caption

- **WHEN** a host overrides `clearCaption` through survey-core's localization API
- **THEN** the clear control's accessible label reflects the host's override

### Requirement: Renderer-authored strings resolve through a renderer string table

For strings the renderer authors itself and survey-core does not provide, the renderer SHALL resolve them through a single renderer-owned string table keyed by the active survey locale. The `OverlayHost` close control SHALL take its accessible label from this table, because survey-core exposes no equivalent entry.

The renderer MUST NOT substitute a semantically different core string (such as a cancel caption) for a missing entry.

#### Scenario: Close control with a translated locale

- **WHEN** the survey locale has a renderer string-table entry and the overlay renders its close control
- **THEN** the control's accessible label is the table's entry for that locale

#### Scenario: Locale with no renderer translation

- **WHEN** the survey locale has no entry in the renderer string table
- **THEN** the renderer falls back to its English entry rather than rendering an empty or missing label

### Requirement: Hosts can override renderer-authored strings

The renderer SHALL let a host supply its own values for renderer-authored strings, so a host using a locale the renderer does not translate is not stuck with English. Resolution order SHALL be: host override, then renderer string table for the active locale, then English.

#### Scenario: Host override supplied

- **WHEN** a host supplies an override for a renderer-authored string and that string is rendered
- **THEN** the host's value is used in preference to the renderer's table entry

#### Scenario: Host override is blank or not a string

- **WHEN** a host override resolves to an empty, blank, or non-string value
- **THEN** the renderer ignores it and continues down the fallback chain

### Requirement: Locale changes are reflected without remount

Renderer-authored strings SHALL resolve against the survey's current locale at render time, so a locale change during a session updates them.

#### Scenario: Locale changed at runtime

- **WHEN** the survey locale changes while the survey is mounted
- **THEN** subsequently rendered renderer-authored strings resolve against the new locale

### Requirement: Renderer string state is not shared globally between surveys

Renderer-authored string resolution SHALL be scoped per survey or renderer instance, so two surveys rendered simultaneously with different locales or different host overrides do not interfere.

#### Scenario: Two surveys with different locales

- **WHEN** two surveys with different locales are mounted at the same time
- **THEN** each resolves renderer-authored strings against its own locale and its own overrides
