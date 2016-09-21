# Day 20 (May 9th 2016)

__*A Logbook entry written by [@tpierrain](https://twitter.com/tpierrain)*__

## My refactoring journey towards Hexagonal Architecture
After [few debates on twitter](https://twitter.com/Alex_Victoor/status/723171620043513856) and __[a blog post to clarify why Hexagonal Architecture != Layers](http://tpierrain.blogspot.fr/2016/04/hexagonal-layers.html)__ (in my opinion), I decided to show an example of code to the community in order to continue the discussion. Since I'm not allowed to push some code outside my company, I started to reawaken the __[#SORLunchBox pet project](./Home)__ to make it hexagonal.

I took me few days (of delay) since I could only work on it during the transports (metro, train,...) and few early mornings. The most important task for me those days was to externalize our *[Market](https://github.com/Lunch-box/SimpleOrderRouting/blob/master/CSharp/OtherTeam.StandardizedMarketGatewayAPI/ApiMarketGateway.cs)* naive implementation from the Domain (because of the previous YAGNI) to another *third party* infrastructure project.

To help you to grasp what the Smart Routing System (SOR) is and how its Hexagonal Architecture articulates for it, I also draw __[some sketches](SOR-in-a-nutshell)__.

And before someone is telling me: 


![xkcd](https://raw.githubusercontent.com/Lunch-box/SimpleOrderRouting/master/images/duty_calls.png)

I'd like to add few...

## Disclaimers:
+ The #SORlunchbox project is quite young and immature implementation (it's just a beginning). As of today:
 + It support 1 financial instrument only (implicit within the code ;-(
 + Even if it's event driven, the code is synchronous today ;-( This is because we are still on the [Journey 1](https://github.com/Lunch-box/SimpleOrderRouting/wiki#our-journeys). The goal of this pet project is to compare various reactive programming approaches in a second step (see [Journey2](https://github.com/Lunch-box/SimpleOrderRouting/wiki#our-journeys))
 + There are many missing opportunities to use proper 'DDD' Value types (i.e. to replace all the *decimal prices* (primitive obsession) with an Amount *Value type* embedding the currency for instance)
 + ...

+ Watch only the CSharp code since the FSharp version is even younger

## The code

Ok. That being said, we can now have a look at the code. To focus on the hexagonal architecture specificity, I recommend you to start by watching:

+ __[SorAcceptanceTests](https://github.com/Lunch-box/SimpleOrderRouting/blob/master/CSharp/SimpleOrderRouting.Tests/SorAcceptanceTests.cs)__
+ __[CompositionRootHelper](https://github.com/Lunch-box/SimpleOrderRouting/blob/master/CSharp/SimpleOrderRouting.Infra/CompositionRootHelper.cs)__
+ __[and the number of projects within the solution](https://github.com/Lunch-box/SimpleOrderRouting/tree/master/CSharp)__ (__Domain, Infra, Tests__, Console & fake thirdparty for market connection)

![SOR5](https://raw.githubusercontent.com/Lunch-box/SimpleOrderRouting/master/images/5feet.jpg)

Hope this will clarify what Hexagonal Architecture is and how it articulates.

