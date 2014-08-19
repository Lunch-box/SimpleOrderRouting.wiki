The perfect place to keep an eye on what we learned during our SOR journey.

## Types of SOR
+ There are two kind of Smart Order Routing system:
 + __Historical SOR:__ receives orders to be executed as inputs (from human Traders, Order Management Systems, Hedging Systems), and splits them into several limit orders on various execution venues to ensure their best execution (via order execution strategies)
 + __Modern/Adaptive SOR:__ receives investment intentions (e.g. I want to sell all my position for this security, but without selling under the price of ...) as inputs, and translates them into orders that will be then executed through the best possible execution strategies. A Modern/Adaptive SOR must also provides audit trail for every execution in order to prove best execution if requested by the financial regulators (see. [the MIFID directive](http://en.wikipedia.org/wiki/Markets_in_Financial_Instruments_Directive)). 

+ Somehow, a SOR is like a broker (giving the illusion of a single execution venue to the investor(s), whatever the number of used execution venues.

## Various concepts that we must not confused
1. Investor's intentions / objectives
1. Execution constraints
1. Orders triggering conditions
1. Execution strategy algorithms
