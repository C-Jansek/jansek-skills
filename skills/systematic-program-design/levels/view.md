# Level: view

Design a view: a page, a partial or a ViewComponent, with its Hotwire behaviour. This level follows the course's recipe for interactive programs (How to Design Worlds), where a picture of the running program comes before any code.

## Domain analysis

Write this in your working notes or response before the recipe:

1. **Sketch scenarios**: at least three states of the view: empty, a typical state, and an edge case (an error, a long list, a validation failure). Use `give-me-a-feel` forms such as a tree of partials.
2. **Constant information**: what is the same in every sketch (labels, layout, fixed options). These become static markup and I18n keys.
3. **Changing information**: what differs between the sketches. This becomes the data the view receives: the locals of a partial or the arguments of a component's `initialize`.
4. **Events**: what the user or the system can do that changes the view (follow a link, submit a form, a Turbo Stream broadcast arrives, a Stimulus action fires). Each becomes a controller action, a Turbo Stream response or a Stimulus action.

Every static element, local and event traces back to a sketch. When a later step needs something no sketch shows, add a sketch first.

## Recipe at this level

1. **Purpose**: what the user can see and do here, plus the sketches.
2. **Signature**: the changing information as a [data level](data.md) definition: the locals or `initialize` arguments, preferably one presenter or value object rather than loose instance variables. For each event: the request it sends and the response it expects (a redirect, a re-render with errors, a Turbo Stream).
3. **Stub**: the partial or component rendering a placeholder, with links and forms pointing at stubbed actions, each with a `# WISHLIST` comment (`<%# WISHLIST %>` in ERB).
4. **Examples**: one per sketch: given this data, the view shows that. Add one per event: given this state and this action, the result is that page or that Turbo Stream.
5. **Template**: derive the partial tree from the shape of the data.
   - compound data → one section per attribute that matters,
   - collection → a partial or component for one item, rendered with `render collection:`,
   - itemization (empty / loaded / error) → one branch per case,
   - reference to another designed type → that type's own partial or component.
6. **Code the body**: fill each branch, one example at a time, with tests at the view's public seam: component or view specs for rendered output, request or system specs for events. Child partials and actions you need are wishes.
7. **Work the wish list**: each child partial or component goes through this level again, starting from its own sketches; actions go through the [API level](api.md), and Stimulus controllers through the [function level](function.md).

The view is done when every sketch and event example passes and no `WISHLIST` remains in it.
