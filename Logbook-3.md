## Day 10 (October 8th 2014)

*A Logbook entry written by [@tpierrain](https://twitter.com/tpierrain)*

The mob got back to work today (but without Ozgur this time).

### Events or callbacks?
As I was out of the office the week before for a business trip (and still a little bit jet-lagged I guess ;-) I tried to resynch myself with the ongoing work. After this brief catch up for me, Mendel took the keyboard and we continued a previous refactoring initiated to make our code more coherent (by replacing every .NET events by callbacks transmitted as argument to methods). Indeed, part of the code was raising .NET events, other part was expecting callbacks. After few refactoring steps, __we realized that we were not all completely enthusiastic with this decision to replace .NET events with callbacks__ (the ones given to the IOrder.Route() method for instance).

Since we didn't have enough pros/cons arguments on that topic, __we then decided to postpone this design decision until we have enough information to take it__. We also started to instruct this design debate with pros/cons:

    # Events vs. callbacks transmitted to methods

    ## .NET Events pros
    + More visible / prominent part of the domain
    + Appropriated for fan-out notification (one to many)

    ## Callbacks pros
    + Forces the Registration (not optional like .NET event subscriptions)
    + Per-method-call registration; no need to rely on closure to match callback instance with the proper context

    TBC...

One of the pro-callback argument was also to be more aligned with the possible F# implementation of the SOR. But we finally agreed that __we rather go full F# or full C#__ (i.e. leveraging on C# concepts such as events) __rather than having a kind of lowest common denominator implementation for the SOR__.

As a consequence, we frozen our refactoring efforts, and __we temporary stick to the ol' .NET event option by exposing a new Failed event on the InvestorInstruction type__.

### Some Domain distillation in the process

Because __we also chat a while about the semantic of the InvestorInstruction__. Should we keep it or replace it with the notion of ExecutionStrategy that traders seem to refer also instead? Proper timing for "BA" Cyrille to join us, and to explain that every-time traders were talking about strategies, they were referencing to algorithms (e.g. __[WAP, T-WAP, V-WAP](https://github.com/Lunch-box/SimpleOrderRouting/wiki/Domain-distillation#various-concepts-that-we-must-not-confused)__).

Concretely speaking, __that means that our *Investor Instruction* is still a valuable name__ (e.g. as an investor, I intent to cut my position on ...), __but that we'll also have to add an execution strategy type as part of the Investor Instruction arguments__.


### Today we've chat a lot... and coded a few ;-)
Fortunately for us Mendel had the keyboard (cause he's blazzing fast with it ;-). Unfortunately for him, my default Resharper settings was set to Visual Studio scheme (not the Resharper 2.x/IntelliJ he was used to). I said unfortunately, because even when he changed the keyboard scheme for the session, it seemed that some of the short-cuts were still disabled (probably due to some collision with VS.NET existing short-cuts). Sad Panda...

#### ... another occasion for Tomasz to rant about Resharper ;-)
*"We shouldn't need such kind of tools... and NCrunch too BTW""* (smile)

I still don't know whether he's really serious or not with those statements... but that makes us tease ourselves gently and adds some fun to our sessions (from a personal point of view, I really enjoy running gags)


### Conclusion
We finished this short session by allowing partial executions to be specified at the investor level so that our *ShouldFaileWhenOrderExceedsAllMarketCapacityAndPartialExecutionNotAllowed* acceptance test finally passes, using this brand new Failed event.

From a personal point of view, I hope that I'll be more active/efficient next time. That's all folks!
