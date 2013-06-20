Here's how to use a `LightService::Action` as a `LightService::Organizer`:

Say you have an organizer for making cappuccino.

```ruby
require 'light-service'

# main organizer
module Barista
  class MakesCappuccino
    include LightService::Organizer
 
    def for_order(order)
      with(order: order).reduce([
        MakesEspresso,
        PreparesMilk,
        AddsCondiments
      ])    
    end
  end
end

# an action that may also contain a few steps i.e. a sub-organizer
module Barista
  class MakesEspresso
    include LightService::Action
    include LightService::Organizer
 
    executed do |context|
      order = context.fetch(:order)
      cofee_bean_type = order.coffee_bean_type

      espresso = with(coffee_bean_type: order.coffee_bean_type).reduce([
        GrindsCoffeeBeans,
        UsesCoffeePress
      ])
      
      context[:espresso] = espresso
    end
  end
end
```
