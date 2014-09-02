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

Today's session was without Ozgur (unfortunately tied to production troubleshooting), and started with a very short catch-up for me since I have missed the day before. Very short indeed, thanks to the corresponding logbook entry written by Cyrille yesterday.

Anyway, we started this session by deciding what to do as the next step. Like *Raylan GIVENS* used to do with the bandits, we were left to ourselves 2 options:

1. To continue on the functional path, by adding a new feature in order to force us __to introduce Market Data as inputs for our SOR__ (the ultimate missing integration point if you remember [the diagram drawn at the beginning](https://raw.githubusercontent.com/Lunch-box/SimpleOrderRouting/master/images/SOR-bigPicture.jpg))

1. To start building an acceptance test tool (including performance runs), that will allow us to start measuring our SOR. Ok, our SOR doesn't do much a thing today, but the idea here was to start building iteratively our measurement and tests tools

After a tiny debate, __we decided to follow the functional path in order to have all integration points ready before we automate our stubs (for markets, for investors, etc)__. 

We wanted to add Market Data support -sure- but we needed a real use case that *Justified* this introduction. This is where Cyrille suggested to add a test showing that the SOR is able to weight average execution on the various markets offering the expected price. Functionaly speaking, this allows the SOR to weight average the odds for execution (it won't put all its eggs on the same *market* - where we may face difficulties for execution).

Ok then: __we added this 3rd acceptance test__ (RED) and updated the SOR implementation to make it GREEN. Time for the Route() method of the SOR engine to:
1. Capture/snapshot all available quantities for the requested price (or better) across all the markets.
1. Split the investor instruction into sub-Limit Orders created on the various markets
1. Raise the Executed event once all sub orders are executed

