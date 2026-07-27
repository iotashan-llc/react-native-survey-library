---
linear_story_id: IOT-7
linear_story_identifier: IOT-7
linear_story_title: v1.0 release gates — native-compile e2e, on-device verification, theme screenshots, npm publish
linear_story_url: https://linear.app/iotashan/issue/IOT-7/v10-release-gates-native-compile-e2e-on-device-verification-theme
linear_story_state: Backlog
linear_team: Iotashan, LLC (IOT)
linear_project: react-native-survey-library
---

## Why

The project moved to continuous integration on `main` instead of discrete versioned releases, so the release housekeeping that was previously spread across per-milestone "Release vX" tasks has collapsed into one go/no-go gate. Nothing currently proves that a consumer installing the published tarball gets a working native build, and the capability-backed question types have only been verified in tests rather than on a device.

Business context lives in [IOT-7](https://linear.app/iotashan/issue/IOT-7/v10-release-gates-native-compile-e2e-on-device-verification-theme).

## What Changes

- Establish a repeatable tarball-install verification: pack the library, install it plus its capability peerDependencies into the example app, prebuild, and native-compile and launch on both iOS and Android. This is the A14 gate.
- Establish on-device verification for the capability-backed question types that unit tests cannot cover: matrix drag reorder, ranking drag, signature pad drawing, imagemap, slider, video, and file, plus RTL and accessibility checks.
- Produce theme screenshots across the 40 themes exported by survey-core for the README and as goldens.
- Establish the survey-core drift parity gate: zero unclassified drift against the doc-generator output.
- Record the outcome of each gate so the release decision is evidence-backed rather than assumed.

**Out of scope:** npm publishing itself. This change defines and runs the gates; the publish decision and action stay outside it.

## Capabilities

### New Capabilities
- `release-verification`: the gates that must pass before the library is considered publishable, what evidence each gate produces, and what constitutes a failure.

### Modified Capabilities

None — `openspec/specs/` currently has no committed capabilities.

## Impact

- Example app: needs capability peerDependencies installed and a prebuild; iOS device builds use personal team `3VPB4NZTQS`.
- Requires a working local toolchain (Xcode with an iOS simulator runtime, Android SDK). Long-running builds run in zellij panes per project convention.
- Screenshot goldens add binary assets to the repo; storage and review cost should be considered before committing all 40.
- No library source changes are expected. Any defect found by a gate should be fixed under its own change rather than folded in here.
- Note: this working copy currently has no `node_modules`, so dependency install is a prerequisite for every gate.
