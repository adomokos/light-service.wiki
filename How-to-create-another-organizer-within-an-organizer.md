Sometimes an action may not make sense in the context of the main organizer.
It may help to turn that action into another organizer.

A sub-organizer is just includes both a `LightService::Action` and a `LightService::Organizer`
i.e. it uses `execute do |context| ... end` and within the block, it uses `with(context).reduce([...])`

```ruby
require 'light-service'

# an organizer
module Barista
  class MakesCappuccino 
    include LightService::Organizer

    def for_order(order)
      with(order: order).reduce(
        [
          MakesEspresso,
          MakesSteamedMilk,
          AddsCondiments,
          MixesIngredients
        ]
      )
    end
  end
end

# an action that can also take many steps
# but may not make sense putting in main organizer
module Barista
  class MakesEspresso
    include LightService::Action
    include LightService::Organizer

    executed do |context|
      order = context.fetch :order
      coffee_bean_type = order.coffee_bean_type

      espresso = with(coffee_bean_type: coffee_bean_type).reduce(
        [
          GrindsCoffee,
          BoilsWater,
          PressesCoffee
        ]
      )

      # don't forget to add back in context
      context[:espresso] = espresso
    end
  end
end
```
