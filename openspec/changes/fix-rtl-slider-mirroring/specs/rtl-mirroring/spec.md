## ADDED Requirements

### Requirement: Slider geometry mirrors under RTL

When the theme context reports RTL, the slider SHALL mirror its horizontal geometry: the thumb, the filled track segment, and any tick or value labels MUST be positioned from the trailing edge so that increasing values progress in the reading direction.

#### Scenario: Thumb position under RTL

- **WHEN** a slider with a value at 25% of its range renders in an RTL context
- **THEN** the thumb is positioned 25% from the right edge of the track

#### Scenario: Thumb position under LTR is unchanged

- **WHEN** a slider with a value at 25% of its range renders in an LTR context
- **THEN** the thumb is positioned 25% from the left edge of the track, unchanged from current behaviour

#### Scenario: Filled track segment under RTL

- **WHEN** a slider renders in an RTL context
- **THEN** the filled segment extends from the right edge toward the thumb

#### Scenario: Range slider under RTL

- **WHEN** a slider with two handles renders in an RTL context
- **THEN** both handles and the segment between them mirror, and the lower-value handle is nearer the right edge

#### Scenario: Value labels under RTL

- **WHEN** a slider renders tick or value labels in an RTL context
- **THEN** each label is positioned against the same mirrored coordinate as the value it labels

### Requirement: Component and recipe mirror together

Directional positions owned by the component and directional spacing owned by the style recipe SHALL be mirrored in the same change and gated on the same direction signal. A recipe-only or component-only mirroring MUST NOT be shipped, because either alone breaks the other direction.

#### Scenario: LTR regression guard

- **WHEN** the slider renders in an LTR context after mirroring is implemented
- **THEN** thumb position, track fill, label positions, and spacing are identical to the pre-change LTR rendering

### Requirement: Direction resolves from the theme context

Mirroring SHALL be gated on the theme context's select-time RTL mode, consistent with the rest of the renderer. The slider MUST NOT read ambient platform direction state directly at render time.

#### Scenario: Host overrides direction

- **WHEN** a host explicitly sets the renderer's direction rather than relying on the platform default
- **THEN** the slider mirrors according to the host's setting

### Requirement: Gestures map to values in the mirrored coordinate space

Drag and tap interactions SHALL produce the value that corresponds to the touched position in the mirrored layout, so a gesture toward the leading edge under RTL decreases the value in the same way it does under LTR.

#### Scenario: Drag under RTL

- **WHEN** the user drags the thumb toward the left edge in an RTL context
- **THEN** the committed value increases, matching the mirrored visual position under the touch point

#### Scenario: Tap on the track under RTL

- **WHEN** the user taps a point on the track in an RTL context
- **THEN** the committed value is the value whose mirrored position is that point
