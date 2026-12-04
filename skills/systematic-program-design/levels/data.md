# Level: data

Design a type, a data structure or its database representation. The shape of the data decides the template of every method that processes it.

## Recipe at this level

1. **Purpose**: the information in the domain this data represents, in domain words. Sketch a few real instances.
2. **Signature**: pick the form from the table below and write the class or type definition with its interpretation.
3. **Stub**: the definition from step 2 is its own stub.
4. **Examples**: named example values, at least one per case, reused later as test fixtures.
5. **Template**: the skeleton of a method that consumes one value of this type, using the template rules below. Keep it as a comment next to the definition; every method on this type starts from a copy of it.
6. **Code the body**: does not apply; a data definition has no body.
7. **Work the wish list**: design each type this one refers to that does not exist yet.

A data definition is complete when it has four parts:

- the **type**: how values are formed,
- the **interpretation**: what a value means in the domain (`amount_cents` is in euro cents, excluding VAT),
- the **examples**,
- the **template**.

## Choose the form

| The information is                                   | Form                      | Ruby / Rails representation                                              |
|------------------------------------------------------|---------------------------|--------------------------------------------------------------------------|
| a single value                                       | atomic                    | `Integer`, `String`, `true`/`false`, `Date`, `BigDecimal`                |
| a number within a range                              | interval                  | a number with a validation (`validates :months, inclusion: { in: 12..72 }`)|
| one of a fixed set of distinct values                | enumeration               | symbols, a frozen constant list, or an ActiveRecord `enum`               |
| one of several cases, not all of them single values  | itemization               | `nil` or a value; several `Data` classes, one per case                   |
| several values that belong together                  | compound                  | `Data.define`, a plain Ruby class, an ActiveRecord model                 |
| made of parts that are designed types themselves     | reference                 | an attribute holding another value object; `belongs_to`, `has_one`       |
| of arbitrary size                                    | self- or mutual reference | an `Array`, `has_many`, a tree of nodes                                  |

Watch for disguised forms: an integer where zero means "none left" is an itemization, and a nullable attribute is a two-case itemization.

## Template rules

Start from the parameter's type and apply the rule for its form. Apply the rules again inside each branch.

| Form             | Template                                                                                                    |
|------------------|-------------------------------------------------------------------------------------------------------------|
| atomic, interval | use the value: `... months`                                                                                 |
| enumeration      | `case status` with a `when` per value, plus `else raise ArgumentError` so a new value fails loudly; for large sets such as Turbo Stream actions, a `when` only for the values the method cares about, plus `else` |
| itemization      | `case value` with an `in` per case (`in nil`, `in Paid`, `in Overdue[days:]`), class checks before value checks; the last branch may be `else` |
| compound         | read every attribute: `... lease.months ... lease.amount_cents`                                             |
| reference        | call the referred type's own method on the attribute: `price_for(invoice.line)` or `invoice.line.price`     |
| self-reference   | a base case, plus the natural recursion on the self-referring part, plus a combination step                 |
| collection       | a method for one element, combined with `map`, `select` or `sum`/`reduce` over the collection                |
| mutual reference | template every type in the cycle together; each calls the others' methods                                   |

A `case ... in` without a matching branch and without `else` raises `NoMatchingPatternError`, which makes a missing case show up in the first test that reaches it.

## Database representation

This section goes beyond the course. When the data is persisted, design the in-memory definition first, then derive the migration and model from it:

- The interpretation becomes column names (with units: `amount_cents`, `duration_months`) and column comments.
- The form becomes constraints, both in the migration and as model validations: enumerations become an ActiveRecord `enum` backed by a string or integer column with a check constraint, intervals become a check constraint plus `validates ... inclusion:`, itemizations become nullable columns or a type column, references become `belongs_to` with a foreign key, collections become `has_many` with a child table.
- Write the invariants the database must keep (`null: false`, unique indexes, ranges) as examples of rejected records.

## Examples

- One example per case; for an interval, both boundaries and a middle value.
- For self-referential data: the base case first, and an instance at least two deep.
- Name the examples so tests of every method on this type can reuse them: constants on a test helper (`EMPTY_ORDER`), FactoryBot factories and traits (`create(:order, :with_two_lines)`), or fixtures (`orders(:with_two_lines)`), whichever the project uses.

```ruby
# A lease amount the customer pays per month.
# interp. amount_cents is in euro cents, excluding VAT; months is the term, 12 to 72.
MonthlyPayment = Data.define(:amount_cents, :months)

# Template:
# def fn_for_monthly_payment(payment)
#   ... payment.amount_cents ... payment.months
# end
```
