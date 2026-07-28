# Tasks — v1.0 release verification gates

Gates run cheapest-first so an expensive pass is not wasted behind a failure a cheap check would have caught. Every gate records outcome + evidence; a gate that cannot run is recorded as **not run** with its reason, never as passing.

**Out of scope: npm publish.** This change runs the gates only.

## 1. Environment

- [ ] 1.1 Install dependencies (`node_modules` is absent in this working copy).
- [ ] 1.2 Record the toolchain actually used: Node, package manager, Xcode + iOS runtime, Android SDK + emulator image.
- [ ] 1.3 Confirm the full unit suite is green on `main` before gating anything else.
- [ ] 1.4 Create the evidence record (outcome, platform, versions, artifact pointer, per gate).

## 2. Gate — survey-core drift parity

- [ ] 2.1 Determine whether a drift/parity runner already exists in the repo or must be built (open question in `design.md`).
- [ ] 2.2 Run the drift check against the tested survey-core version band.
- [ ] 2.3 Classify every entry as supported, explicitly unsupported per the won't-support list, or a recorded known gap.
- [ ] 2.4 Fail the gate if any entry is unclassified; record the result either way.

## 3. Gate — tarball native compile, iOS

- [ ] 3.1 `npm pack` the library and record the resulting tarball's file list.
- [ ] 3.2 Install the tarball plus all capability peerDependencies into the example app.
- [ ] 3.3 Prebuild and run a native iOS compile in a zellij pane (signing team `3VPB4NZTQS` for device builds).
- [ ] 3.4 Launch and confirm a survey renders.
- [ ] 3.5 Record outcome, build log pointer, and versions.

## 4. Gate — tarball native compile, Android

- [ ] 4.1 Install the same tarball plus capability peerDependencies into a clean example app state.
- [ ] 4.2 Prebuild and run a native Android compile in a zellij pane.
- [ ] 4.3 Launch and confirm a survey renders.
- [ ] 4.4 Record outcome, build log pointer, and versions.

## 5. Gate — missing peer dependency diagnostic

- [ ] 5.1 Build the example app with one capability peerDependency deliberately absent.
- [ ] 5.2 Confirm the failure is a clear diagnostic naming the missing peer, not an unexplained crash.
- [ ] 5.3 File any unclear diagnostic as its own change rather than fixing it here.

## 6. Gate — on-device capability verification

- [ ] 6.1 Define the verification matrix: which iOS and Android versions constitute minimum coverage (open question in `design.md`).
- [ ] 6.2 Verify gesture-driven types: matrix drag reorder and ranking drag, confirming reorder persists into survey data.
- [ ] 6.3 Verify drawing and media types: signature pad, video playback, file selection, imagemap, slider.
- [ ] 6.4 Verify long-matrix scroll and drag feel on-device (the behavior `optimize-matrix-list-rendering` targets).
- [ ] 6.5 Verify RTL layout on a genuinely RTL-configured build, including the slider (the behavior `fix-rtl-slider-mirroring` targets).
- [ ] 6.6 Verify accessible names with a real screen reader on both platforms, including required-state announcement (the behavior `improve-a11y-required-and-i18n-labels` targets).
- [ ] 6.7 Script what is scriptable via maestro/agent-device + SimCam; record a video or screenshot artifact for judgement-call paths.
- [ ] 6.8 Record which device/OS combinations were actually used — do not imply general device coverage.

## 7. Gate — theme screenshots

- [ ] 7.1 Generate a screenshot for every theme exported by survey-core's theme index.
- [ ] 7.2 Record any theme that fails to render as a failure against that theme rather than skipping it.
- [ ] 7.3 Measure the total asset size, then decide what is committed as goldens versus generated on demand (open question in `design.md`).
- [ ] 7.4 Wire the committed subset into the README.

## 8. Close out

- [ ] 8.1 Compile the evidence record into a single go/no-go summary listing every gate as passed, failed, or not run.
- [ ] 8.2 File each defect any gate surfaced as its own change, linked from the summary.
- [ ] 8.3 Run `openspec validate v1-release-gates --strict`.
- [ ] 8.4 Hand the summary to the user for the publish decision. Publishing is not part of this change.
