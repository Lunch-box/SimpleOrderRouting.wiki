## Day 5 (September 1st 2014)
Thomas being out today, Ozgur, Tomasz and myself started by a quick retrospective of previous work in order to decide what to do next. We discussed whether unit tests were necessary for our pseudo-market class, as they were not a significant output; but they are also critical to the design of the system, and __TDD__ is an excellent method to build an API. Therefore we added a specific test for partial execution.

We then adjusted the smart routing engine algorithm to *green* the second scenario, which bring real added value to the system by ensuring the system sends an order on each market until we reached the target quantity.

Once implemented, the test started _red_, as expected. We changed the algorithm to enable partial execution.

**Alas** the new scenario remained solidly _red_, getting a _NulRefException_ when checking that we did execute the expected quantity; a clear sign that something was amiss, with no execution happening at all. Meanwhile, the first test remained insolently _green_, demonstrating no regression.

We unanimously decided **against debugging the test** and focused on code review. A couple of minutes later, I realized that a notification condition needed to be relaxed as a consequence of the change.

**Still red!!**. But no _NulRefException_ this time.[NFluent](http://www.n-fluent.net/) clearly showed the executed quantity was *above* our target. This time analysis was easy: our algorithm was looking for the full quantity on every market. This one was expected, as we did a dummy implementation.

But something bothered us as well: the first test was still _green_. But we were positively sure to have introduced regression.

This time, it was Ozgur who realized the conditions of the first test were slightly different, as the price on market B was above the desired target. Once the conditions were made similar, both tests were _red_.

As they, don't trust a test you have not seen _red_ :+1: 

Once the proper quantity decrementation logic was in place, our test was finaly _green_.
**Which means we have delivered value to our customer**. 


Therefore, we are contemplating adding boilerplate code on top of that so we can have a scenario runner. This approach would allow us to describe a benchmark scenario in some file format, and have it run through the system. Tomasz rightfully pointed out this would help us **track our progress**.

To be continued...
- - -
## Day 6 (September 2nd 2014)

Today's session was without Ozgur (unfortunately tied to production troubleshooting), and started with a very short catch-up for me (since I have missed the session of the day before). Very short indeed, thanks to the previous logbook entry written by Cyrille yesterday.

Anyway, we started this session by deciding what to do as the next step. Like *Raylan GIVENS* used to do with the bandits, we left ourselves 2 options:

1. To continue on the functional path, by adding a new feature to force us __to introduce Market Data as inputs for our SOR__ (the ultimate missing *integration point* if you remember [the diagram drawn at the beginning](https://raw.githubusercontent.com/Lunch-box/SimpleOrderRouting/master/images/SOR-bigPicture.jpg))

1. To start building an acceptance test tool (including performance runs), that will allow us to start measuring our SOR, and to run the same way whatever the technical implementation we will put "inside" for comparisons (e.g.: F#, C#-the-LMAX-way, C#- [the-Michonne-way](https://github.com/tpierrain/Michonne), etc.). Ok, our SOR doesn't do much a thing today, but the idea here is to start building iteratively our measurement and tests tools

After a short discussion, __we decided to follow the functional path in order to have all integration points ready before we automate our stubs (for markets, for investors, etc)__ & we implement various technical strategies. 

We wanted to add Market Data support -sure- but we needed a real use case that *Justified* this introduction. This is where Cyrille suggested to add a test showing that the SOR is able to weight average execution on the various markets that offer the expected price. Functionally speaking, __this feature allows the SOR to weight average the odds for execution by not putting all its execution eggs on the same *market*__ (useful if we face difficulties to execute on that market).

Ok then: __we added this 3rd acceptance test__ (RED as expected) and updated the SOR implementation to make it GREEN. Our SOR.Route() method was now:

1. Capturing/snapshoting all available quantities for the requested price (or better) across all the markets to infer a weight average ratio for every market.

1. Splitting the original investor instruction into sub-Limit Orders (a kind of order book) routed on the various markets (following our computed ratio)

1. Raising the *Executed* event once all sub Limit Orders are executed

We implemented that 3-steps strategy within the Route() method, __but our test was still RED__ (all our tests in fact). We tried to figure the reasons why. We all felt that it was a rounding or casting issue, but it was very difficult for us to confirm those intuitions. And none of our changes within the code lead the tests to GREEN...

Exasperated, Cyrille left the room ... (just kidding, he had another meeting to attend ;-)

Which let Tomasz and I with 3 options: 

1. To read the code and to find why (i.e. to debug in our heads)

1. To debug one of our acceptance test

1. To extract our routing strategy and to unit test it separately

__Since we only had 10 minutes left, we finally decided to debug__ and find the explanation of our problem very shortly: the ratio we computed to determine which quantity per market for Limit Orders creation was computed *the rookie way*: ok we had declared a decimal ratio, but by we simply divided 2 integers to compute it. Sad Panda...

Just enough time to fix all our acceptance tests in one move, and *Ding Dong!*. End of the session.

Today we __RED__ -ed and we __GREEN__ -ed. Next session will probably start with the __REFACTOR__ -ing of our SOR.Route() method (with lots of *code smells* inside).

After that refactoring, we will be ready to initiate our (performance) acceptance test harness, and to start digging asynchronous implementation & various technical strategies. 

But let's discover what the future holds for us in other sessions.

- - - 

