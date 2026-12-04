# Level: function

Design one method. This is the course's base recipe (How to Design Functions); every other level reuses it for its leaves.

## Recipe at this level

1. **Purpose**: one line saying what the method returns, e.g. "the total price of the order in euro cents, including VAT".
2. **Signature**: parameter types → return type, all of them data definitions from the [data level](data.md).
3. **Stub**: the real name and parameters, returning a dummy of the return type (`0`, `""`, `[]`, a fixed example value), with a `# WISHLIST` comment.
4. **Examples**: at least one per case of the consumed type and per boundary. Write the expected value as the computation that produces it when that shows how to get there (`2 * 1500 + 300` instead of `3300`).
5. **Template and inventory**: copy the template of the type the method *consumes*, not the type it returns, and rename it. When the method works on a collection, template the body as an `Enumerable` call with a block: one result per element is `map`, keeping some is `select` or `reject`, combining into one value is `sum` or `reduce`. Derive what the block needs and wish for a method that does it. Inventory constants, other parameters, and existing methods, scopes and value objects that already return what a branch needs.
6. **Code the body**: fill each branch, one example at a time. Keep it to about five to ten lines; wish for the rest.
7. **Work the wish list**.

```ruby
# Total price of the order in euro cents, including VAT.
# @param order [Order]
# @return [Integer]
def total_cents(order)
  order.lines.sum { |line| line_total_cents(line) }
end

# Price of one order line in euro cents, including VAT.
# @param line [OrderLine]
# @return [Integer]
def line_total_cents(line)
  0 # WISHLIST
end
```

## When the data template does not fit

Some methods are shaped by control, not by the input data. Use these templates instead.

- **Function composition**: the method does two or more complete operations in sequence (`layout(sort_by_size(images))`, or a chain `images.then { sort_by_size(_1) }.then { layout(_1) }`). The body is the composition; wish for each part. Its tests only show that the parts are combined in the right order: choose an input that a version missing one step would get wrong (an unsorted list).
- **Generative recursion**: each recursive call works on newly generated data instead of a structural part (bisection, splitting a schedule). Template: if the problem is trivial, solve it directly; otherwise combine the results of recursing on the generated sub-problems. Write a three-part termination argument as a comment: the trivial case, the reduction step, and why repeated reduction reaches the trivial case.
- **Accumulator**: the method needs context that structural recursion loses (a running position, a result so far, a work list of nodes still to visit). State the accumulator's type and its invariant, then initialise it at the outer call, use it in the body, and preserve the invariant in every recursive call. In Ruby this is often `each_with_object` or `reduce` with a meaningful initial value.
- **Search**: the result is "the answer, or `nil`". Try each candidate in turn and return the first that succeeds (`candidates.lazy.filter_map { attempt(_1) }.first`); return `nil` when none remain.

## Abstraction from examples

During review, when two or more working methods came from the same template and differ only in a few places:

1. Put them side by side and find the points of variance; ignore differences in names only.
2. Copy one, give it a general name, and make each point of variance a parameter or a block.
3. Adapt the originals' tests to call the abstraction, and add a test that shows the block or argument is actually used.
4. Write the purpose, then the signature last.
5. Rewrite the originals as calls to the abstraction.
