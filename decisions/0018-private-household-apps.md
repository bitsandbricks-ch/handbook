# 0018 Personal and household apps may stay private

**Context:** [principles](../core/principles.md) say open source by default, and [GitHub](../core/github.md)
puts private experiments on the personal account. Fooddex is an app for one household, not a
product yet, and holds that household's stock, receipts and store locations.

**Decision:** an app built for the maintainer's own household may stay private on the personal
account for as long as it is not released. It follows the handbook like any other repo, except
where a rule only makes sense for a public product (marketplace, signed plugins, public docs site,
licence). When it goes public it moves to its own org and picks a licence ([0003](0003-licence-per-app.md)).

**Consequences:** [principles](../core/principles.md) name the exception. Fooddex (`reykimedev/fooddex`)
is the first such repo. No existing repo changes.
