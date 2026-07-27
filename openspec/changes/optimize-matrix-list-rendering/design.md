# Design — matrix row windowing and tagbox subscription scope

## Context

`MatrixGrid.render()` maps every contract row into a `MatrixGridRowSubscriber`, for both the wide grid path and the mobile card path. For `matrixdynamic` with an unbounded row count this mounts every row, every cell, and every cell's question component regardless of visibility.

The obvious fix — swap the map for a `FlatList` — is not available. The survey renders inside one outer vertical `ScrollView`, and nesting a same-orientation `VirtualizedList` inside it trips React Native's nested-VirtualizedList warning and breaks scroll delegation. The grid's own `ScrollView` is *horizontal*, so it cannot virtualize vertical rows either.

## Goals

- Bounded mount cost for long matrices.
- No change to the resolved grid contract, the width allocator, or per-row reactivity.
- Behaviour-identical output for matrices short enough to fit the window.

## Non-goals

- Virtualizing the survey page itself, or restructuring the outer scroll container.
- Sticky first column (still a deferred enhancement).
- Horizontal (column) virtualization — column counts are bounded in practice.

## Decisions

### D1 — Manual windowing, not FlatList

Render only rows intersecting `[scrollOffset - overscan, scrollOffset + viewportHeight + overscan]`, with a spacer `View` above and below carrying the summed height of the omitted rows. This keeps a plain `ScrollView`, so no nesting warning and no scroll-delegation change.

Rejected alternatives:

- **`FlatList` with `nestedScrollEnabled`** — the drop-in the issue explicitly rules out; keeps the warning and degrades scrolling.
- **Threshold + "show more" paging** — much simpler, but changes the UX of long matrices and is not virtualization; it only defers the cost.

### D2 — Viewport information is pushed in, not measured by the grid

The grid holds no layout state today and resolves nothing — the owner measures and hands it a resolved contract. Windowing must not break that. The grid receives the current window as part of its input rather than subscribing to scroll events itself, so the survey scroll container remains the single owner of scroll state.

This is the main new coordination point in the change, and the part most likely to need iteration: the scroll offset must reach the grid without causing a survey-wide re-render on every scroll frame. Whatever carries it must be throttled and must not flow through the model reactivity path.

### D3 — Row height estimation with progressive correction

Rows are variable height (a cell can wrap, a detail row can expand). Start from an estimate per row kind, correct it with measured heights as rows are mounted, and recompute spacer heights from the corrected values. Total scroll extent is therefore approximate until a row has been measured once, which is the accepted trade-off of manual windowing.

Expanded detail rows and ghost rows must contribute their real height once known, since they are much taller than a data row.

### D4 — Same mechanism for both layout paths

The mobile card path has the same unbounded-row problem and gets the same treatment. Cards are taller than grid rows, so the estimate differs per path but the mechanism does not.

### D5 — Tagbox subscription narrowing is independent

`TagboxQuestion.getStateElements()` returns the question plus the whole dropdown list view model, so any view-model notification re-renders the opener. Narrow it to what the opener actually renders from.

Two existing constraints must hold: it must keep reading the non-creating `dropdownListModelValue` backing field so resolution never constructs a view model during render, and it must stay reactive in select-render mode when a view model lingers from a runtime flip.

## Risks and trade-offs

- **Scroll-offset plumbing is the risky part.** Done badly it causes a re-render per scroll frame, which would cost more than the eager rendering it replaces. Measure before and after.
- **Interaction across the window boundary.** Drag reorder is the sharpest case: a drag that scrolls past unmounted rows must still resolve drop targets against model rows, not mounted views. Detail-row expansion state must survive unmounting.
- **Estimate error causes scroll drift.** Visible as a small jump when a mounted row's real height differs from its estimate. Bounded by correcting estimates as rows are measured.
- **Test coverage of a viewport is awkward** in RNTL — window computation should be a pure function tested directly, separate from component tests.

## Open questions

- What carries scroll offset to the grid, and how is it throttled?
- Should overscan be fixed, or proportional to viewport height?
- Is there an existing row-count threshold below which windowing should not engage at all, to keep the common short-matrix case on the current code path?
