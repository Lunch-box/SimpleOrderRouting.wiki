# The #SORLunchBox project

Is a prototype of a Smart Order Routing (financial) system. The opportunity for a mob of Lunch-boxers, to explore -at noon- various technical approaches in reactive programming (__[Sequencer](https://dupdob.wordpress.com/tag/sequencer/)__ as [presented at DEVOXX](https://dupdob.wordpress.com/2014/08/19/our-devoxx-2014-talk/), __[LMAX Disruptor](http://lmax-exchange.github.io/disruptor/)__, RX, ...), but probably also Event sourcing, Hexagonal Architecture, etc.

Our exploration will be mostly based on Object Oriented language like C# because it's widely used and known by the .Net developers community. However, there will be a functional version with F# which will focus on highlighting the way of solving issues in a functional way. The choice of architectural approaches to solve problems might slightly be different. Let see what the future will bring...

## This wiki hosts all information about this project, but mostly the result of our iterative __domain distillation__ (DDD).

This wiki hosts all information about this project, but mostly the result of our iterative __domain distillation__ (see. DDD). In particular:
+ __[SOR in a nutshell](SOR-in-a-nutshell)__
+ __[The ubiquitous language](Ubiquitous-Language)__ of the project (including SOR definition)
+ The result of our iterative __[Domain Distillation](Domain-distillation)__

##What's the point with this spike project?

Our goal is NOT to implement nor open source SOR (business) algorithms (and thus to be fired by our employer for confidentiality disclosure ;-).

__Our goal is to spike and compare various ways of implementing a reactive application__ with a given level of complexity (various input and output types, latency constrained, ...). 

By the way, we just pick one of the most complicated financial system to implement ;-) => the Smart Order Routing system to illustrate our explorations (with market data, order operations, execution reports, etc).

The analysis criteria will be __readability & maintainability on one hand__, and __performance (latency/throughput) on the other hand__.

Our approach
------------
Even if this is a spike, we will try to implement it following some principles:
+ __Test Driven__: Every new feature is added following the TDD principles (testing behaviours) __and targeting 100% Test coverage__
+ __Domain Driven (DDD)__: by using the __[The ubiquitous language](Ubiquitous-Language)__ within our code, distilling the domain iteratively with the domain experts, relying on bounded contexts, etc.
+ __[YAGNI](http://en.wikipedia.org/wiki/You_aren't_gonna_need_it)__: following this XP practice, we don't add any functionality until deemed necessary
+ __[Clean Architecture](http://blog.8thlight.com/uncle-bob/2011/11/22/Clean-Architecture.html)__: every architecture choice is motivated, and allows us to defer critical decisions for the project
+ __"Don't guess; measure"__: we stick to this rule in order to avoid any kind of confirmation bias and *Premature optimization* (cause remember: "it's the root of all evil" ;-)
+ __Low ceremony__: we focus on efficiency (to deliver software) in our spike iterations. Normal, if we consider the fact that we work on that project mostly at __Lunch time__ (indeed, __we meet at noon__ to build stuff).

![XP design](https://raw.githubusercontent.com/Lunch-box/SimpleOrderRouting/master/images/XPDesign.jpg)

Our code conventions
--------------------
+ We follow __[the 7 rules of a great git commit message](http://chris.beams.io/posts/git-commit/)__. In particular, every git commit subject line should always be able to complete the sentence: __If applied, this commit will__ {subject line here}
+ We follow the default full set of StyleCop rules (with few exception for the test projects)

Our journeys
------------
More than just sharing code, we will try to sum up and share our findings during our various journeys.

+ __Journey0__: Scoping of the various contexts related to the SOR (e.g. investors, markets, etc) + APIs related (market-side, investor-side), listing of the SOR responsibilities

+ ![You are here](https://raw.githubusercontent.com/Lunch-box/SimpleOrderRouting/master/images/You-Are-Here.jpg)__Journey1__: our goal for this first journey is to familiarize ourselves with the main concepts of SOR, and to implement a first and very simple SOR (mono-threaded, capable to cope with one execution strategy simultaneously, with everything located within the same .dll, etc.)

+ __Journey2__: (TBD; but probably to make the SOR vertically scalable, allowing it to cope with multiple execution strategies simultaneously and with a proper performance test harness)

##A mob thing?
Yes, this spike is done in best effort iteratively at lunch-time (we are all working in different teams within the same corporate & investment bank in Paris). We work collectively with sandwiches, but following the __[Mob Programming](http://mobprogramming.org/)__ style.

Sor far, the mob programmers are (in alphabetical order):
 + __Ozgur DEVELIOGLU ([@Zgurrr](https://twitter.com/Zgurrr))__: developer, but also domain expert
 + __Cyrille DUPUYDAUBY ([@Cyrdup](https://twitter.com/Cyrdup))__: developer, but also domain expert
 + __Tomasz JASKULA ([@tjaskula](https://twitter.com/tjaskula))__: developer and F# tweaker
 + __Mendel MONTEIRO-BECKERMAN ([@MendelMonteiro](https://twitter.com/MendelMonteiro))__: developer
 + __Thomas PIERRAIN ([@tpierrain](https://twitter.com/tpierrain))__: developer

## Wanna follow us?
You can do it through the __[#SORLunchBox](https://twitter.com/hashtag/SORLunchBox?src=hash)__ hashtag on twitter, or directly via our logbook entries:
 + __[LogBook](Logbook)__ (day 1 - day 4)

 + __[LogBook2](LogBook-2)__ (day 5 - day 9)

 + __[LogBook3](LogBook-3)__ (day 10 - day 12)

 + __[LogBook4](LogBook-4)__ (day 13 - 15 => all about the *Hexagonal Architecture* thing)

 + __[LogBook5](LogBook-5)__ (day 16 - day 17)

 + __[LogBook6](LogBook-6)__ (day 18 - ...)

Disclaimer
----------
Since we are doing mob programming, the identity of the commiter is not relevant (XP code collective ownership).