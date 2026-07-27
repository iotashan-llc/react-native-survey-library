# Design — v1.0 release verification gates

## Context

The project integrates continuously on `main` rather than cutting discrete versioned releases, so the per-milestone "Release vX" tasks collapsed into one go/no-go gate. What is missing is not code but *evidence*: the library has never been verified as a consumer receives it, and the capability-backed question types have only been exercised in jest, which cannot drive gestures, drawing, camera, or media playback.

This change defines and runs the gates. Publishing is deliberately outside its scope.

## Goals

- Prove the packed tarball produces a working native build on both platforms.
- Exercise the capability-backed question types on a real device or emulator.
- Capture theme rendering across the exported themes.
- Leave a durable record of what passed, what failed, and what was not run.

## Non-goals

- **npm publish.** Excluded entirely; the publish decision and action stay outside OpenSpec.
- Fixing defects the gates surface. A gate that finds a bug files it as its own change — folding fixes in here would make the gate results untraceable.
- Building new e2e infrastructure beyond what the gates need.

## Decisions

### D1 — Verify the tarball, not the workspace

The A14 gate is specifically about what a consumer installs. `npm pack`, install the tarball plus capability peerDependencies into the example app, prebuild, then native-compile and launch. A workspace build passing proves nothing about packaged output — wrong `files`, a missing export, or a dependency that only resolves via workspace hoisting all survive a workspace build and break a consumer.

### D2 — Device verification is scripted where it can be, manual where it cannot

Maestro/agent-device flows plus SimCam cover the scriptable paths. Some paths — signature drawing quality, video playback, screen-reader speech — are judgement calls that need a human or a recorded artifact. Both are acceptable; what is not acceptable is recording an unrun gate as passing.

### D3 — Gate results are recorded as evidence

Each gate records outcome, platform, versions, and a pointer to its artifact (build log, screenshot, recording). "Not run" is a first-class outcome with a reason. This exists because the previous tracker's status drifted stale enough that completion had to be reconstructed from `git log` during the Notion migration — the same failure mode is what this gate is meant to avoid.

### D4 — Screenshots are generated per theme, committed selectively

A screenshot for every exported theme is generated, but committing all 40 as binary goldens has real repo-weight and review cost. Generate all; decide what to commit when the size is known.

## Risks and trade-offs

- **Environment is the main blocker.** This working copy has no `node_modules`, so dependency install precedes every gate. iOS device builds need signing team `3VPB4NZTQS`; simulator builds need a matching Xcode and runtime.
- **Long-running builds** must run in zellij panes per project convention, never blind-backgrounded.
- **Gates are slow and serial by nature**, so a failure late in the sequence is expensive. Order them cheapest-first: drift parity, then tarball compile, then device, then screenshots.
- **Device coverage is inherently sampled** — one iOS version and one Android version is not "all devices", and the record should say which were used rather than implying general coverage.

## Open questions

- Which iOS and Android versions constitute the minimum verification matrix?
- Are all 40 theme screenshots committed as goldens, or a representative subset with the rest generated on demand?
- Does the drift parity gate have an existing runner in the repo, or does it need one built as part of this change?
