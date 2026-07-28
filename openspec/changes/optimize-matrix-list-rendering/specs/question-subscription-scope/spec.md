## ADDED Requirements

### Requirement: Components subscribe only to the model state they render from

A question component SHALL subscribe to the narrowest set of model state elements that its rendered output depends on. Subscribing to a broader element than the component reads is a defect, because every notification on that element forces a re-render.

#### Scenario: Tagbox opener re-render scope

- **WHEN** a view-model property that the tagbox opener does not render from changes
- **THEN** the opener does not re-render

#### Scenario: Property the opener does render from

- **WHEN** a property the tagbox opener renders from changes
- **THEN** the opener re-renders

### Requirement: Narrowing subscriptions preserves existing reactivity guarantees

Narrowing SHALL NOT regress the reactivity behaviours the component already guarantees. For the tagbox this includes remaining reactive in select-render mode when a view model exists from a prior runtime flip.

#### Scenario: Select mode with a lingering view model

- **WHEN** the tagbox is in select render mode and a view model exists from an earlier flip, and that view model notifies a property the component renders from
- **THEN** the component still re-renders and does not go stale

#### Scenario: Select-mode mount builds no view model

- **WHEN** the tagbox mounts in select render mode and no view model has ever been created
- **THEN** no view model is constructed as a result of subscription setup, and placeholder reactivity rides the question's own notifications

### Requirement: Subscription setup is not a construction point

Resolving which state elements to subscribe SHALL read non-creating accessors only. It MUST NOT lazily construct a view model, because it runs during render and from commit lifecycles.

#### Scenario: Render purity

- **WHEN** the component resolves its state elements during render
- **THEN** no view model is constructed as a side effect
