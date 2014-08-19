# The 'SOR' #LunchBox project

Is a prototype of a Smart Order Routing (financial system). The opportunity for a mob of Lunch-boxers, to explore various technical approaches in reactive programming (__[Sequencer](https://dupdob.wordpress.com/tag/sequencer/)__ as [presented at DEVOXX](https://dupdob.wordpress.com/2014/08/19/our-devoxx-2014-talk/), __[LMAX Disruptor](http://lmax-exchange.github.io/disruptor/)__, RX, ...), but also probably Event sourcing, Hexagonal Architecture, etc.

This wiki hosts all information about this project, but mostly the result of our iterative __domain distillation__ (see. DDD).

##What's the point with this spike project?

Our goal is NOT to implement nor open source SOR (business) algorithms (and thus to be fired by our employer for confidentiality disclosure ;-).

__Our goal is to spike and compare various ways of implementing a reactive application__ with a given level of complexity (various input and output types, latency constrained, ...). 

By the way, we just pick one of the most complicated financial system to implement ;-) => the Smart Order Routing system to illustrate our explorations (with market data, order operations, execution reports, etc).

The analysis criteria will be __readability & maintainability on one hand__, and __performance (latency/throughput) on the other hand__.

##A mob thing?
Yes. This spike is done iteratively at noon (we are all currently working for the same corporate & investment bank in Paris), where we work with sandwiches, following the __[Mob Programming](http://mobprogramming.org/)__ style.

The mob programmers are (alphabetical order):
 + __Ozgur DEVELIOGLU ([@Zgurrr](https://twitter.com/Zgurrr))__: developer, but also domain expert
 + __Cyrille DUPUYDAUBY ([@Cyrdup](https://twitter.com/Cyrdup))__: developer, but also domain expert
 + __Tomasz JASKULA ([@tjaskula](https://twitter.com/tjaskula))__: developer
 + __Thomas PIERRAIN ([@tpierrain](https://twitter.com/tpierrain))__: developer

Disclaimer
----------
Since we are doing mob programming, the identity of the commiter is not relevant.
