## ADDED Requirements

### Requirement: The published tarball compiles natively on both platforms

A release candidate SHALL be verified by packing the library, installing that tarball plus its capability peerDependencies into the example app, prebuilding, and completing a native compile and launch on both iOS and Android. Verifying only the in-repo workspace build does not satisfy this gate, because it does not exercise what a consumer installs.

#### Scenario: iOS native compile from tarball

- **WHEN** the packed tarball is installed into the example app and an iOS native build is run
- **THEN** the build completes and the example app launches and renders a survey

#### Scenario: Android native compile from tarball

- **WHEN** the packed tarball is installed into the example app and an Android native build is run
- **THEN** the build completes and the example app launches and renders a survey

#### Scenario: Missing peer dependency is reported, not crashed

- **WHEN** the example app is built without one of the capability peerDependencies installed
- **THEN** the failure is a clear diagnostic about the missing peer rather than an unexplained crash

### Requirement: Capability-backed question types are verified on a device

Question types whose behaviour depends on native capabilities SHALL be exercised on a real device or emulator, because unit tests cannot cover gesture, camera, drawing, or media playback paths. Coverage MUST include matrix drag reorder, ranking drag, signature pad drawing, imagemap, slider, video, and file selection.

#### Scenario: Gesture-driven types

- **WHEN** matrix drag reorder and ranking drag are exercised on a device
- **THEN** the reordering is applied to the survey data and persists

#### Scenario: Drawing and media types

- **WHEN** signature pad drawing, video playback, and file selection are exercised on a device
- **THEN** each produces the expected survey value without crashing

#### Scenario: RTL and accessibility on device

- **WHEN** the example app is run in an RTL locale and with a screen reader enabled
- **THEN** layout mirrors correctly and interactive elements expose accessible names

### Requirement: Theme rendering is captured across all exported themes

Screenshots SHALL be produced for the themes exported by survey-core, to support the README and to serve as visual goldens.

#### Scenario: Screenshot per theme

- **WHEN** the screenshot pass runs
- **THEN** a screenshot exists for every theme exported by survey-core's theme index

#### Scenario: Theme fails to render

- **WHEN** a theme produces a rendering failure during the pass
- **THEN** the failure is recorded against that theme rather than silently skipped

### Requirement: survey-core drift is fully classified

The release SHALL be gated on zero unclassified drift between survey-core's surface and the renderer's coverage. Every drift entry MUST be either supported, explicitly unsupported per the won't-support list, or recorded as a known gap.

#### Scenario: Unclassified drift present

- **WHEN** the drift parity check reports an entry that is neither supported nor classified
- **THEN** the gate fails

### Requirement: Gate outcomes are recorded as evidence

Each gate SHALL record its outcome and the evidence behind it, so the release decision rests on observed results rather than assumption. A gate that was not run MUST be reported as not run rather than assumed passing.

#### Scenario: Gate skipped for lack of toolchain

- **WHEN** a gate cannot run because a required toolchain or device is unavailable
- **THEN** it is recorded as not run with the reason, and the release is not reported as fully verified

#### Scenario: Defect found by a gate

- **WHEN** a gate surfaces a library defect
- **THEN** the defect is tracked as its own change rather than fixed as part of the verification pass
