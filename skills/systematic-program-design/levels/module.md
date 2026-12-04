# Level: module

Design a module of domain logic: a cohesive set of calculations or decisions about one model. Domain logic lives in fat models, split into a plain old Ruby object (PORO) or a Concern namespaced under the host model, in `app/models/<host>/`. Name it after the domain topic (`Lease::EarlyTermination`), never after a role (`-Service`, `-Calculator`, `-er`).

## PORO or Concern

| The logic                                                                      | Use      | Public interface                                         |
|--------------------------------------------------------------------------------|----------|----------------------------------------------------------|
| computes or decides something about the record and only reads it (the default) | PORO     | a memoized noun accessor on the host: `lease.early_termination.allowed?` |
| changes the record itself: associations, callbacks, validations, attributes     | Concern  | methods flat on the host: `lease.insured?`               |

A PORO wraps the record:

```ruby
# app/models/lease/early_termination.rb
class Lease
  class EarlyTermination
    MIN_REMAINING_MONTHS = 6

    attr_reader :lease

    delegate :active?, :remaining_months, to: :lease

    def initialize(lease)
      @lease = lease
    end

    # Whether the lessee may end the lease before its term ends.
    # @return [Boolean]
    def allowed?
      active? && remaining_months > MIN_REMAINING_MONTHS
    end

    # Amount due when the lease ends today, in euro cents excluding VAT.
    # @return [Integer]
    def fee_cents
      0 # WISHLIST
    end
  end
end

# app/models/lease.rb
def early_termination
  @early_termination ||= Lease::EarlyTermination.new(self)
end
```

A Concern adds to the record and calls host methods directly:

```ruby
# app/models/lease/insurance.rb
class Lease
  module Insurance
    extend ActiveSupport::Concern

    included do
      has_many :insurance_policies, dependent: :restrict_with_error
      validate :insured_when_required # WISHLIST
    end

    # Whether an active policy covers the equipment today.
    # @return [Boolean]
    def insured?
      false # WISHLIST
    end
  end
end

# app/models/lease.rb
include Lease::Insurance
```

## Recipe at this level

1. **Purpose**: the domain topic the module answers questions about, in one or two sentences, and what it deliberately leaves to the host model and to other modules. Sketch who asks the questions: which models, controllers, jobs or views.
2. **Signature**: the public methods. Name decisions as questions (`allowed?`, `reject?`) and calculations as nouns (`fee_cents`). Each gets a signature built from [data level](data.md) definitions, including its failure cases as an itemization. Keep the public interface small and make the rest `private`. Choose PORO or Concern with the table above.
3. **Stub**: the PORO and its accessor on the host, or the Concern and its `include`, with every public method stubbed and marked `# WISHLIST`, so callers and tests can use it.
4. **Examples**: per public method, records → result pairs that read like domain rules ("an active lease with 3 months left may not end early"). Work the numbers out by hand or from a source outside the code, such as a spreadsheet the business uses. Build the records with the project's factories and traits.
5. **Template and inventory**: for each public method, pick the template: data-driven on the record's attributes and associations, or a function composition of other questions. List what the host and its neighbours already offer: attributes, scopes, predicates on the host, other POROs (reach them through their accessors, and `delegate` to them), shared mixins.
6. **Code the body**: write each public method as a short composition of host predicates, delegated methods and wished-for private methods, one example at a time. The public methods are the seams: test a PORO directly (`described_class.new(lease)`), and a Concern through the host model (`lease.insured?`). Private methods are tested through them.
7. **Work the wish list**: design each private method at the [function level](function.md). Memoize private methods that query the database; use `defined?(@x)` when `nil` or `false` is a valid result.

The design forms a tree: public questions at the top, data-driven helpers at the leaves. The module is done when every example passes through the public methods and no `WISHLIST` remains in it.
