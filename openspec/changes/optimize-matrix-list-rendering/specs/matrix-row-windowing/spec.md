## ADDED Requirements

### Requirement: Only rows near the viewport are rendered

The matrix grid SHALL render only the rows intersecting a viewport window plus a configurable overscan margin, instead of rendering every row eagerly. Rows outside the window MUST NOT be mounted.

#### Scenario: Long matrix scrolled to the top

- **WHEN** a matrixdynamic question with far more rows than fit on screen renders at scroll offset zero
- **THEN** only the rows within the viewport window and its overscan margin are mounted

#### Scenario: Scrolled into the middle

- **WHEN** the survey is scrolled so that a middle band of matrix rows is on screen
- **THEN** the rows in that band are mounted and rows far above and below are not

#### Scenario: Short matrix

- **WHEN** a matrix has few enough rows to fit within the viewport window
- **THEN** every row is rendered, identically to eager rendering

### Requirement: Total scroll height is preserved

Windowing SHALL NOT change the grid's overall scroll extent. Space for unrendered rows MUST be reserved so the scrollbar, scroll position, and content below the matrix behave as they do with eager rendering.

#### Scenario: Scroll extent with unrendered rows

- **WHEN** a long matrix renders with rows outside the window unmounted
- **THEN** the grid's total height matches the height it would have with all rows rendered, within the tolerance of the row-height estimate

#### Scenario: Content after the matrix

- **WHEN** a question follows a long windowed matrix in the same survey page
- **THEN** that question's position does not shift as the matrix is scrolled through

### Requirement: Windowing does not use a nested VirtualizedList

The grid SHALL remain compatible with the survey's single outer vertical scroll container. The implementation MUST NOT nest a `VirtualizedList`-family component inside that container in the same orientation.

#### Scenario: No nesting warning

- **WHEN** a survey containing a matrix question renders
- **THEN** React Native emits no nested-VirtualizedList warning

### Requirement: Row reactivity is preserved for rendered rows

Each rendered row SHALL remain individually subscribed to its model state element, so in-place model writes such as visibility or ghost-row flips still re-render exactly that row.

#### Scenario: In-place row mutation inside the window

- **WHEN** the model mutates a rendered row's state in place
- **THEN** that row band re-renders and other rows do not

#### Scenario: Row scrolled into view after mutation

- **WHEN** a row is mutated while outside the window and is then scrolled into view
- **THEN** it renders with the mutated state

### Requirement: Windowing applies to both grid layouts

Windowing SHALL apply to the wide horizontal-scroll grid and to the mobile stacked-card layout.

#### Scenario: Mobile card layout

- **WHEN** a long matrix renders in mobile card mode
- **THEN** only cards near the viewport are mounted and total height is preserved

### Requirement: Interaction correctness across the window boundary

Row-level interactions SHALL remain correct when rows enter or leave the window. Drag reorder, row removal, and detail-row expansion MUST operate on the correct model rows regardless of which rows are currently mounted.

#### Scenario: Detail row expanded then scrolled away and back

- **WHEN** a row's detail panel is expanded, scrolled out of the window, and scrolled back
- **THEN** the detail panel is still expanded and bound to the same model row

#### Scenario: Row removed while others are unrendered

- **WHEN** a row is removed from a long windowed matrix
- **THEN** the correct model row is removed and the remaining rows render in the correct order
