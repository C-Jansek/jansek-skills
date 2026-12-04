# Level: system

Design a feature that spans several levels: data, modules, entry points and views working together. This level scales the course's domain analysis for interactive programs up to a whole feature. Its output is mostly a wish list for the other levels.

When no agreed specification exists, run the `specify` skill first and reuse its goal, interface and acceptance criteria here.

## Domain analysis

Write this in your working notes or response before the recipe:

1. **Sketch scenarios**: at least three end-to-end flows in words, diagrams or screen sketches: the main path, an alternative, and a failure. Use `give-me-a-feel` forms.
2. **Constant information**: what does not change while the feature runs: configuration, fixed rules, reference data.
3. **Changing information**: what the feature stores or tracks over time. This is the state to design at the data level.
4. **Triggers**: everything that starts behaviour: user actions, incoming requests, scheduled or queued jobs, webhooks and events from other systems. Each becomes an entry point: a controller action or an Active Job.

## Traceability

Every part of the design traces back to the analysis, and every item of the analysis lands in the design:

| Analysis item         | Becomes                                                               |
|-----------------------|-----------------------------------------------------------------------|
| constant information  | configuration, credentials, I18n and constants                        |
| changing information  | models, value objects and migrations ([data level](data.md))           |
| triggers              | controller actions and jobs ([API level](api.md)), views ([view level](view.md)) |
| behaviour per trigger | model methods, POROs and Concerns under the model ([module level](module.md)) |

## Recipe at this level

1. **Purpose**: the goal of the feature and the scenarios.
2. **Signature**: the data definitions for the changing information, and the list of entry points with their request and response types.
3. **Stub**: the wiring: routes, controller actions, jobs, views, migrations and model modules exist as stubs with `# WISHLIST` comments, connected to each other. The app boots and the feature can be reached, but does nothing useful yet.
4. **Examples**: one end-to-end example per scenario. When a specification exists, these are its acceptance criteria.
5. **Template and inventory**: the traceability table, filled in, with the existing parts of the codebase each row reuses.
6. **Code the body**: the system has no body of its own; it is the composition of its parts. Write one system spec or end-to-end request spec per scenario example at the agreed seam; each stays red until the wishes beneath it are designed.
7. **Work the wish list** top-down: entry points first, so the scenarios become runnable early, then the modules they call, then their functions.

The feature is done when every scenario example passes end to end and no `WISHLIST` remains.
