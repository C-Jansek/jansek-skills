---
name: systematic-program-design
description: "Derive code from intent with the Systematic Program Design recipe: purpose, signature, examples, template, wish list. Use when designing new code or types before implementing them, or when the user mentions SPD, a design recipe, or a wish list."
---

Requires the `tdd` skill from [mattpocock/skills](https://github.com/mattpocock/skills). If it is not installed, tell the user and do not continue until it is.

Derive the implementation from the intent instead of inventing it. Read [CONCEPT.md](CONCEPT.md) when you need the reasoning behind the recipe or have to explain it.

## Pick the level

Name what you are designing and read its level file. The level file says what each recipe step looks like there.

| Designing                                          | Level file                                 |
|----------------------------------------------------|--------------------------------------------|
| A data structure, type or database representation  | [levels/data.md](levels/data.md)           |
| A function or method                               | [levels/function.md](levels/function.md)   |
| A module of calculations or domain logic           | [levels/module.md](levels/module.md)       |
| A view, partial or ViewComponent                   | [levels/view.md](levels/view.md)           |
| A controller action, API endpoint or job           | [levels/api.md](levels/api.md)             |
| A system: a feature spanning several of the above  | [levels/system.md](levels/system.md)       |

Data comes first: when a step needs a type that does not exist yet, design that type at the data level before you continue.

## Ruby on Rails by default

Assume a Ruby on Rails application unless the project shows otherwise; the level files use Rails terms and Ruby examples.

- **Signatures**: write them in the project's type system when it has one (Sorbet `sig`, RBS). Otherwise write a YARD comment with `@param` and `@return` above the method, naming domain classes rather than `Hash` or `String`.
- **Stubs**: a method with the real name and parameters returning a dummy value, marked with a `# WISHLIST` comment.
- **Tests**: the project's framework (RSpec or Minitest), at the seams the `tdd` skill agrees on.

## The recipe

Run the steps in order: each artifact exists before the step that consumes it. Revisit an earlier step whenever a later one shows it was wrong; a boundary case you missed goes back into the purpose and the examples. Code written ahead of its purpose, signature and examples is discarded, not back-filled.

When an agreed specification exists, take the purpose, signatures and examples (from its acceptance criteria) from it.

1. **Purpose.** Say in one or two sentences what it produces or makes true, from the caller's point of view. Sketch it when the shape matters: a screen, a flow, a data layout (the `give-me-a-feel` skill has useful sketch forms). Write sketches in your working notes or response before any code.
   Done when the purpose names the output and contains no implementation steps.
2. **Signature.** Name the type of every input and of the output, including the failure cases.
   Done when every input and output type has a complete data definition (see the data level) and none is vague (a bare `Hash`, an `Object`, a `String` where a domain type belongs).
3. **Stub.** Write the definition with the real name and signature and a body that returns a dummy value of the output type. Put a `# WISHLIST` comment on it so it is findable.
   Done when the code loads (the app boots, the spec file runs) and callers can call it.
4. **Examples.** List concrete inputs with their expected outputs as a comment above the stub or in your working notes. Work each expected value out by hand from the purpose or from a source outside the code. Cover every case of the input's data definition and every boundary.
   Done when each case and boundary of the input types has at least one example.
5. **Template and inventory.** Write the skeleton of the body from the shape of the input data (the level file gives the rules), then list what else is available: parameters, constants, and existing methods, models and their POROs and Concerns, and partials in the codebase that already produce the data you need. Search the codebase for those before you plan anything new.
   Done when the skeleton replaces the stub's dummy body and the inventory lists what you will reuse.
6. **Code the body, one example at a time.** Use the `tdd` skill: for each example, write its test at an agreed seam and see it fail, then fill only the template branch that makes it pass. Use the purpose for what to produce and the wish list below for every part that is not trivial. When a test and the code disagree, find which step was wrong and fix it there.
   Done when every example passes, every line of the body is trivial or a call to existing code or a wish, and its `# WISHLIST` comment is removed.
7. **Work the wish list.** Take one `# WISHLIST` entry and run the recipe for it from step 4 at its own level: it already has its purpose, signature and stub. Repeat until none remain.
   Done when a search for `WISHLIST` finds nothing in the change.

Abstract or optimize only after everything passes, as part of review: see the abstraction rules in [levels/function.md](levels/function.md).

## Seams and pending wishes

Tests go only at the seams agreed under the `tdd` skill: the public interface of what you design. A wish behind such a seam still gets examples, which guide its design, but those examples become tests through the seam, not against the wish. A wish is a seam of its own only when it is public or shared with other modules.

A test whose body calls pending wishes stays red. Work its wishes depth-first; the enclosing test turning green closes that slice. Keep one slice open at a time.

## The wish list

Assume a function exists that hands you exactly the data that makes the current question trivial. Call it, then add it to the wish list: a name, a signature, a purpose and a stub with a `# WISHLIST` comment. Keep going on the current body; design the wish in step 7.

Make a wish when the body:

- does two or more complete operations in a row (function composition),
- needs an operation over a whole collection or nested structure inside the one it is processing,
- shifts to another knowledge domain (from sorting a list to comparing two invoices),
- refers to another designed type, which gets its own function,
- or grows past about ten lines.
