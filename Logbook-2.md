## Day 5 (September 1st 2014)
Thomas being out today, Ozgur, Tomasz and myself started by a quick retrospective of previous work in order to decide what to do next. We discussed whether unit tests were necessary for our pseudo-market class, as they were not a significant output; but they are also critical to the design of the system, and __TDD__ is an excellent method to build an API. Therefore we added a specific test for partial execution.

We then adjusted the smart routing engine algorithm to *green* the second scenario, which bring real added value to the system by ensuring the system sends an order on each market until we reached the target quantity.
