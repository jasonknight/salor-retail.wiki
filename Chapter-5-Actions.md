Sometimes what you need to do with a product is both variable and based on some kind of conditions that are too complicated to be a general feature of Salor Retail. For this purpose, Actions are provided.

Actions take place when certain events are encountered, the most important being `add_to_order`. 

For ease of use, Actions have some common pre-programmed logic to them, like multiplying the price, or subtracting from it. 

For more complicated situations, you can use V8 JavaScript code that will be executed on the back end. A restricted API is provided to you for coding.

Here is an example of an action that gives a 10% rebate(discount) on a product when it is in a certain location.

![](https://raw.githubusercontent.com/jasonknight/salor-retail/master/salor-retail/public/images/screen_shots/screen_action_location_rebate.png)

As you can see, the code is very simple, and we suggest you always keep your actions simple. If you actually need something more complex, it may be a good idea to contact us to develop the feature for you, it may even be worthwhile to add it to the core code.

## Discount After Threshold

From the source code:

      # Welcome to one of the most complicated bits of code in the system.
      # The basic idea:

      # The action.value is a float from 0-1.0 That represents the amount of the
      # price to discount once the threshold action.value2 is met.

      # IF This action applies to a Category or a Location, then we need to get all the
      # order items present in that Category or Location, and Discount the LEAST expensive
      # item.