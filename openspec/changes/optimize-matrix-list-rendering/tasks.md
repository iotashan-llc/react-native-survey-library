# Tasks — matrix row windowing and tagbox subscription scope

TDD throughout: each implementation task is preceded by its failing test, observed failing before the implementation lands.

## 1. Baseline

- [ ] 1.1 Install dependencies (`node_modules` is absent in this working copy).
- [ ] 1.2 Capture a baseline render-cost measurement for a long `matrixdynamic` (mount count and render time at a fixed row count) so the change can be shown to improve it.
- [ ] 1.3 Confirm the existing matrix test suite is green before touching anything.

## 2. Window computation as a pure function

- [ ] 2.1 Write failing tests for the window calculator: given scroll offset, viewport height, overscan, and row heights, it returns the visible row index range plus leading and trailing spacer heights.
- [ ] 2.2 Write failing tests for the edges — offset zero, offset past the last row, a matrix shorter than the viewport, and a single row taller than the viewport.
- [ ] 2.3 Write failing tests for height correction: estimated heights replaced by measured heights change the range and spacers accordingly.
- [ ] 2.4 Implement the calculator as a pure module with no React or RN imports.

## 3. Scroll-offset plumbing

- [ ] 3.1 Decide how scroll offset reaches the grid (open question in `design.md`) and record the decision there.
- [ ] 3.2 Write a failing test that scroll updates do not trigger a survey-wide re-render and do not flow through model reactivity.
- [ ] 3.3 Implement the plumbing with throttling, keeping the survey scroll container as the sole owner of scroll state.

## 4. Wide grid windowing

- [ ] 4.1 Write a failing test that a long matrix mounts only rows within the window plus overscan.
- [ ] 4.2 Write a failing test that a short matrix renders every row, identical to current eager output.
- [ ] 4.3 Write a failing test that total grid height is preserved when rows are unmounted.
- [ ] 4.4 Write a failing test that React Native emits no nested-VirtualizedList warning for a survey containing a matrix.
- [ ] 4.5 Implement windowing in the wide path of `MatrixGrid.tsx`, leaving the resolved grid contract and the width allocator untouched.
- [ ] 4.6 Write a failing test that an in-place row mutation re-renders only that row band, then confirm `MatrixGridRowSubscriber` behavior is unchanged for rendered rows.
- [ ] 4.7 Write a failing test that a row mutated while outside the window renders with the mutated state once scrolled in.

## 5. Mobile card windowing

- [ ] 5.1 Write failing tests mirroring 4.1–4.3 for the stacked-card path.
- [ ] 5.2 Implement windowing in `renderCards()`, reusing the calculator with a card-specific height estimate.

## 6. Interaction correctness across the window boundary

- [ ] 6.1 Write a failing test that an expanded detail row scrolled out and back is still expanded and bound to the same model row.
- [ ] 6.2 Write a failing test that removing a row from a long windowed matrix removes the correct model row and leaves the remainder ordered.
- [ ] 6.3 Write a failing test that drag reorder resolves drop targets against model rows rather than mounted views.
- [ ] 6.4 Fix whatever 6.1–6.3 surface; ensure detail rows and ghost rows contribute their real height once measured.

## 7. Tagbox subscription scope

- [ ] 7.1 Write a failing test that a view-model notification the opener does not render from causes no opener re-render.
- [ ] 7.2 Write a failing test that a property the opener does render from still re-renders it.
- [ ] 7.3 Write a failing test that select-render mode with a lingering view model stays reactive.
- [ ] 7.4 Write a failing test that a select-mode mount constructs no view model, and that state-element resolution during render is not a construction point.
- [ ] 7.5 Narrow `getStateElements()` in `src/questions/TagboxQuestion.tsx`, keeping the non-creating `dropdownListModelValue` read.

## 8. Verify and validate

- [ ] 8.1 Re-run the baseline measurement from 1.2 and record the improvement.
- [ ] 8.2 Run the full test suite and observe it green.
- [ ] 8.3 Run lint.
- [ ] 8.4 Run `openspec validate optimize-matrix-list-rendering --strict`.
- [ ] 8.5 Note that scroll smoothness and drag feel on a long matrix are verified on-device under `v1-release-gates`, not here.
