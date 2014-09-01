# #SORLunchBox Logbook

This logbook will only focus on the project from the moment the mob has been constituted. In other words, we won't describe here the first 2 sessions where Tomasz and Thomas were alone to bootstrap this project.

Also, keep in mind that __all those 'days' described are only 1:30 or 2 hours sessions each, of mob programming at lunch__.

- - -

## Day1
__Cyrille and Ozgur have just joined the initiative__ and both of them have business expertise related to the SOR: __they will be our domain experts!__. Like Tomasz, Ozgur is working for the FX business line (and working on a real SOR system). Cyrille is actually the head of the front-office technical architecture (i.e. he's Thomas' boss), but has lots of business expertise in that area (as in many other within the bank). 

Thomas & Tomasz introduced the project objectives to the 2 new joiners and we all brainstormed about it. The proper time to review what Tomasz & Thomas have been working on and to present ourselves (what we did before, and how we're connected to the SOR concept). __We decided to experience the [Mob programming](http://mobprogramming.org/hyper-teams/) way__ for the project.

- - -

## Day2
We met with the mob and discussed about the responsibilities of a SOR. __The proper time to clarify some terms and to start to build our [[Ubiquitous Language]]__. We identify 2 different business contexts: one on the investor-side, the other on the market-side. We also clarify lots of vocabulary in the context of our project: is an "order" the same concept whether we are investor/trader-side or market-side? what's a market? an investor? etc. 

We ended the session by cleaning all that have previously been done by Thomas and Tomasz and by restarting from scratch. __We started to work on our first acceptance test__ (and have a debate about it). Since one of our value is *low ceremony* (__[see our principles here](https://github.com/Lunch-box/SimpleOrderRouting/wiki#our-approach)__), we decided NOT to use Specflow for that, but to implement our acceptance tests as simple xUnit ones (for the moment). Our first user story and its first scenario are written our our wiki (the *gherkin* way), related code for this test is also written. Ding dong. End of the session.

- - -

## Day 3 (August 25th 2014)

__Without Ozgur, but with an exceptional guest this time: [@Cyriux](https://twitter.com/cyriux)__, we continued our explorations.

After a short debrief on what we were doing to our *guest-of-the-day*, __we made some domain distillation all together__ (using the always useful *reformulation* tool). Funny to see that __[Cyriux](https://twitter.com/cyriux)__ was asking pretty much the same questions as the one we asked ourselves the day before. E.g.:
+ "*You are talking about 'Orders'. Are the investor-side orders, similar to the market-side ones?*"
  + "No. But all the traders are using the same 'orders' terminology for both of them".
+ "*Can we talked about investor-orders and market-orders?*"
  + "No. A Market Order is already a specific kind of order (to conduct a transaction at the current market price)."
+ etc.

Enough said & enough sandwiches: time to code! 

Next step for the mob was to try to 'green' our very first acceptance test. Time for us to start digging below our acceptance test, to the unit-test level. Concretely speaking, it led us to work on our Market (mock) type. As of today, we needed this market to support 2 kind of orders for execution (i.e. market orders and limit orders). First unit tests for our Market mock/simulation, and green implementation for both of them quite easily.

While we were back on our first acceptance test that manages two Markets, __we debated about [CQS](https://gist.github.com/tjaskula/1101258816984cc64e64), [Hexagonal Architecture](http://tpierrain.blogspot.fr/2013/08/a-zoom-on-hexagonalcleanonion.html), but mostly on how to design our SOR API__:

In particular, we had to share the importance of a 2-steps order routing:

1. One step to create the identity of the *SmartOrder* & to be able to subscribe for further event notifications.
 
2. The second step to Concretely trigger the *SmartOrder* routing.

Crucial steps to prevent us from suffering from race conditions (e.g. if the OrderExecuted event is raised before we had the chance to subscribe on it).

Also, __should we raise the Executed events from the Market itself? from the corresponding Order proxies?__ 
*Ding-dong! end of our lunch session*.

- - -

## Day 4 (August 26th 2014)

After a short clarification about the boundaries of our SOR's hexagon (for now virtual, since it's only in our heads ;-), __we decided not to focus on [the ports and adapters](http://tpierrain.blogspot.fr/2013/08/a-zoom-on-hexagonalcleanonion.html) yet__ (e.g.: investor-side SOR external APIs), __but to focus on the domain code that will be hosted inside the SOR hexagon instead__. 

We also __continued to warm-up our mob programming efficiency__. Indeed, after 3 times 2 hours of collective work only, we still have to learn how to communicate / understand each others, and to share a single keyboard. __In other words, to build our team culture for the mob and the project__.

Following TDD and the YAGNI principle, we continued to work in order to make our first acceptance test pass. On our way, __we renamed the SmartOrder type to InvestorInstruction__. Should it be a simple value object or an entity object exposing events such as (Instruction)Executed? We finally picked the second option, cause we found no relevant other place for raising such events. 

To make this 1st acceptance test pass, we implemented the logic that tries to execute limit orders (on the markets) within the SmartOrderRouterEngine type, but this will more likely be migrated to the InvestorInstruction afterwards (or something else more cohesive and aggregated by the InvestorInstruction). Cause __we clearly have a *code smell* here, with the SmartOrderRouterEngine explicitly raising the InvestorInstruction's Executed event__).

After we *green* our 1st acceptance test and achieved a tiny related refactoring (RED, GREEN, REFACTOR), __we added then our second acceptance test__:  ShouldExecuteInstructionWhenThereIsEnoughLiquidityOnTheMarkets(). This test illustrates our capability to execute multiple limit orders on various markets in order to fully execute the initial InvestorInstruction. 

We started by adding the AllowPartialExecution option for orders and... *Ding dong!* End of the session.

## Day 5 (September 1st 2014)
Thomas being out today, Ozgur, Tomasz and myself started by a quick retrospective of previous work in order to decide what to do next. We discussed whether unit tests were necessary for our pseudo-market class, as they were not a significant output; but they are also critical to the design of the system, and TDD is an excellent method to build an API.

