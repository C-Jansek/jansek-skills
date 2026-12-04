# Systematic Program Design: the concept

Background for the `systematic-program-design` skill: why the recipe works, how it maps onto building features with agents, and where it departs from the course.

## The idea in short

Most of the "how" of a program is already decided by the "what". If you know what a piece of code should produce, what types it consumes and produces, and what a few concrete cases look like, the shape of the implementation follows from the shape of the input data. The recipe writes those decisions down in an order where each step consumes the previous one, so the implementation is derived rather than invented.

So the intent goes in and the implementation emerges, and each intermediate artifact (purpose, types, examples, template) can be checked on its own. You do not have to tell an agent how to build something when the recipe tells it how to find the how.

## The recipe as a chain

| Step                | Produces                                     | Consumed by                                   |
|---------------------|----------------------------------------------|-----------------------------------------------|
| Purpose             | what it produces, in words or sketches       | examples, body                                |
| Signature           | the types going in and out                   | stub, template, examples                      |
| Stub                | a runnable placeholder                       | tests, callers                                |
| Examples            | concrete cases with expected outcomes        | tests, body                                   |
| Template, inventory | the parts available to build the body from   | body                                          |
| Tests and body      | one failing test per example, then the code that passes it | the wish list's next round      |

The template tells you what you have to work with; the examples tell you what to do with it.

## Outside in, through wishes

The recipe works top-down. You design the outermost piece first and assume every smaller piece exists that gives you exactly the data you need, so the question in front of you becomes trivial. Each assumption is a wish: a name, a signature, a purpose and a stub. Then you design the wishes the same way, one level down. The stubs keep everything runnable, so tests run from the start.

That is the same recipe at every level of abstraction. A system wishes for entry points, modules and data; an entry point wishes for a question on a model; a module wishes for functions; a function wishes for helpers and consumes data. Only the meaning of each step changes per level, which is what the level files describe.

Data is the exception to "outside in": types are designed as soon as something needs them, because the template of every function comes from the type it consumes.

## Mapping from the original notes

| Original note                                                  | In the skill                                   |
|----------------------------------------------------------------|------------------------------------------------|
| 1. Specify in words, diagrams, sketches                        | Purpose (and domain analysis for views/systems) |
| 2. Information in and out through types                        | Signature, data level                          |
| 3. Examples of full behaviour (tests)                          | Examples, each becoming a test in the body step |
| 4. What you already have (inventory, template)                 | Template and inventory                         |
| 5. Derive the how from rules, purpose and examples             | Code the body, one example at a time           |
| 6. Debug and optimize                                          | Fix the wrong step when a test fails; abstraction in review |
| "Assume the smaller methods exist that answer it trivially"    | The wish list                                  |

## Choices made in this skill

- **Examples first, tests one at a time.** The course writes all examples before the body. The `tdd` skill forbids writing all tests up front. The skill keeps both: examples are listed as a design artifact in step 4 and become tests one red → green cycle at a time while coding the body.
- **Tests only at agreed seams.** The course tests every helper. The `tdd` skill tests only at public, agreed seams, so a wish's examples guide its design but are tested through the seam above it, unless the wish is itself public.
- **Seven steps instead of five.** The course's first step (signature, purpose and stub) is split into three, and its last two (code the body; test and debug) are merged into one test-first step. The wish list is a step of its own.
- **`# WISHLIST` as the wish marker.** The course uses `!!!`; the skill uses `# WISHLIST`, with a space after `#` to satisfy RuboCop, so a search for `WISHLIST` finds the open wishes.
- **Ruby on Rails as the default environment.** The course uses Racket; the template rules and examples are restated in Ruby and Rails terms.
- **Refactoring and abstraction after green**, in line with the `tdd` skill, which places refactoring in review.
- **Levels beyond the course.** The course has functions, data and interactive programs ("worlds"). Module, API and system levels, and the database representation in the data level, are extrapolations: the world recipe's domain analysis and its traceability between analysis and code are reused for views and systems.
- **Advanced recipes kept short.** Generative recursion, accumulators and search are summarised in the function level; they are rarely the main shape of feature work. Left out: abstraction from type comments (deriving a fold from a template), template blending, and the cross-product table for functions that consume two one-of types.

## Skills that do not exist yet

The original idea pairs recipe steps with dedicated skills. These do not exist yet; the recipe covers them inline for now.

- **Type hardening**, for the signature and data steps: tightening vague types into domain types.
- **Reuse or templating**, for the inventory step: finding existing code that already provides the needed data.
- **Debugging**, for the test-and-debug step: a diagnosis loop when a test fails for an unclear reason.

## Sources

- SPD1x "Design Recipes" reference page (UBCx, Gregor Kiczales), publicly readable: https://courses.edx.org/courses/course-v1:UBCx+SPD1x+2T2015/77860a93562d40bda45e452ea064998b/
- How to Design Programs, 2nd edition: https://htdp.org/2023-8-14/Book/
- UBC CPSC 110 design recipes, the course's current version: https://cs110.students.cs.ubc.ca/reference/design-recipes.html
