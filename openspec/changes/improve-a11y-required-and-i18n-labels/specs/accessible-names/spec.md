## ADDED Requirements

### Requirement: Required questions announce required state in their accessible name

The renderer SHALL include a required indicator in the accessible name of a question input whose model reports `isRequired`. React Native exposes no native required-state affordance that VoiceOver or TalkBack announce, so the indicator MUST be carried in the accessible name rather than in `accessibilityState`, `accessibilityValue`, or `accessibilityHint`.

The indicator MUST NOT be derived from `requiredMark` / `requiredText` (a punctuation mark that screen readers announce literally, e.g. "asterisk"), and MUST NOT be derived from validation strings such as `requiredError`.

#### Scenario: Required question input

- **WHEN** a question with `isRequired: true` renders its input
- **THEN** the input's accessible name contains the question's semantic name followed by the resolved required indicator

#### Scenario: Optional question input

- **WHEN** a question with `isRequired: false` renders its input
- **THEN** the input's accessible name is the question's semantic name with no required indicator appended

#### Scenario: Required mark is not used as the indicator

- **WHEN** a required question resolves its accessible name and the survey's `requiredMark` is `"*"`
- **THEN** the accessible name contains the resolved required indicator and does not contain `"*"` as a result of required-state handling

#### Scenario: Required mark customized to empty

- **WHEN** a required question's `requiredMark` resolves to an empty string, so no visible marker is rendered
- **THEN** the accessible name still contains the required indicator

### Requirement: Accessible names are built from marker-free titles

The accessible name SHALL be composed from the question's semantic title, falling back to the question name when no title resolves. The renderer MUST NOT append the visible required marker into accessible text, and MUST NOT strip characters out of a host-authored title to remove a marker.

#### Scenario: Title present

- **WHEN** a question has a title
- **THEN** the accessible name is built from that title

#### Scenario: No title

- **WHEN** a question resolves no title
- **THEN** the accessible name is built from the question's name

#### Scenario: Title legitimately contains an asterisk

- **WHEN** a host-authored title contains an asterisk as part of its own text
- **THEN** that asterisk is preserved in the accessible name unchanged

### Requirement: Required state does not duplicate validation announcements

The accessible name SHALL remain stable when a question transitions between valid and invalid. Required state describes a standing property of the field; validation failure is announced separately by the existing error live region.

#### Scenario: Validation failure on a required question

- **WHEN** a required question fails validation and its error container announces the validation message
- **THEN** the input's accessible name is unchanged from before the failure, and the validation message is not appended to it

### Requirement: A single shared helper composes accessible names

The renderer SHALL expose one shared helper used by every question input that sets an accessible name, so required-state handling cannot drift between question types. The helper MUST be pure and MUST NOT mutate the question model.

#### Scenario: Consistency across question types

- **WHEN** any supported question type renders a required input
- **THEN** its accessible name is composed by the shared helper and follows the same required-indicator rules
