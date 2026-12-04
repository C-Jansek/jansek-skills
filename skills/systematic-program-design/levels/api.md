# Level: API endpoint or controller

Design a controller action, API endpoint, job or other entry point that translates between the outside world and a module. Its body is almost always a function composition, so the work is in the types.

## Recipe at this level

1. **Purpose**: what a client can achieve through this entry point, and who that client is.
2. **Signature**: the request as a [data level](data.md) definition (the permitted params, or the job's arguments), and the response as an itemization: one case per outcome (success, each validation failure, not found, not allowed). Name the status (`:created`, `:unprocessable_entity`, `:not_found`) and the body or redirect for each case.
3. **Stub**: the route and action returning a fixed, valid example response, with a `# WISHLIST` comment.
4. **Examples**: request → response pairs, at least one per response case. Use the named examples, factories or fixtures of the request and response types.
5. **Template and inventory**: the composition every entry point shares:
   1. parse and permit the input into the request type (`params.require(...).permit(...)`, or a form object),
   2. authorize (with the project's authorization library or `before_action`),
   3. call the model that does the work: save it, or ask its [module](module.md) a question,
   4. map the result, case by case, onto the response itemization.

   Inventory the existing form objects, authorization policies, model methods and serializers before wishing for new ones.
6. **Code the body**: write the composition, one example at a time, with request specs or integration tests through the public route. When a branch needs domain knowledge, wish for a question on the model that answers it; keep the controller thin.
7. **Work the wish list**: form objects and serializers at the [function level](function.md), domain logic at the [module level](module.md).

```ruby
def create
  lease = Lease.find(params[:lease_id])
  authorize lease, :terminate_early?

  if lease.early_termination.allowed? && lease.terminate_early # WISHLIST
    redirect_to lease, status: :see_other
  else
    render :new, locals: { lease: }, status: :unprocessable_entity
  end
end
```

The entry point is done when every example passes through the route and no `WISHLIST` remains in it.
