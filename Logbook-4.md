## Day 13 (October 20th 2014)

*A Logbook entry written by [@tpierrain](https://twitter.com/tpierrain)*

Like the previous time, we started to discuss with Cyrille, and code after with Mendel.

Topic of the day was:

### Let's hexagonal our SOR!

Hexadecimal?!? No. Hexagonal? for sure! For those that needed a recap on  __what the Hexagonal -or port and adapters- architecture is  => click [ HERE](http://tpierrain.blogspot.fr/2013/08/a-zoom-on-hexagonalcleanonion.html)__(beware: shameless bragging!!!)

Ok then: let's get back to our mob thing:

After having whiteboard-ed our hexagon, we identified its 3 ports and adapters:

1. *SmartOrderRouting* API (investor-side)

1. *MarketDataFeed* API (markets-side)

1. *OrderRouting* API (markets-side)

We were trying then to figure out the form of the third one: the *OrderRouting* port/adapter. Should it be a protocol or an OO API as we started to implement since the beginning? Should we introduce a kind of common layer upon all the various kind of markets to handle and protect from race conditions in the way we received the notifications/information? ... Wait a minute! Did you just said "race condition"?!? (you may ask "why" here).

Yes, you should... (in fact it will help me if you do it right now...)

 \- "Why?!?"

#### Because Markets are *functional race conditions* kingdoms!
What does it mean? Cyrille illustrated that to us through the whiteboard:

![MarketsRaceConditions](https://raw.githubusercontent.com/Lunch-box/SimpleOrderRouting/master/images/MarketsRaceConditions.jpg)

Every time a client (like our SOR) is sending an *Order* to a *Market*, there are many steps involved on the Market side:

+ The *Order book* of the *Market* is updated, and that triggers a potential *Execution* via the *Market's Matching Engine*

+ This *Order(s)* matching will then send an *Order(s)Updated* message (__Message 1 on the diagram__) to the *OrderRouting* Market API used by our SOR.

+ Depending on the *Market*, an optional *Execution* notification message (__Message 1bis__) may also be sent to the *OrderRouting* Market API used by our SOR.

+ In every case, this *Order* matching will also lead to a *Trade* generation on the market side (next step after the *Execution*). To do so, the *Market* have to collect some needed extra data to be sent as part of the *TradeInfo* message (__Message 2__). This *TradeInfo* message is sent to the connected *OrderRouting* Market API of the involved *Market* client  (i.e. our SOR).

+ On the Market (data) *Feed* side of the considered *Market*, this new execution may lead to a *LastExecutedPrice* update notification (__Message 3__) forwarded to every *MarketFeed* API connected to this *Market* (i.e. not via the *OrderRouting* API this time).

+ But this new trade will impact more deeply the *FeedEngine* of the *Market*, that will also send a *FeedUpdated* notification (__Message 4__) to every connected APIs (once this new execution will have impacted all related prices, available quantities/depths for this *Instrument*, etc).

Sounds logical right? But in reality

#### There is no guarantee regarding the reception order of these 4 various kind of messages.
For a given *Market* you may receive messages 1, 2, 3, 4, with another *Market* you will receive 1, 1bis, 3, 4, 2 ... etc. It is also worth-noting that __our SOR solver is mainly interested by 3 and 4__.

Anyway. __Our SOR must somehow be able to cope with those *Market* discrepancies__. The question Cyrille, Mendel and I have been asking was:

+ WHERE to handle those functional race conditions?

And our answer so far:

+ Somewhere part of our business logic, and not embedded in a kind of Market APIs wrapper.

#### 'Cause we don't want a *leaky abstraction* layer hiding from us some of the good *Markets* information and capabilities...

Ok. Cyrille left us, and Mendel and I started to code.


### Building our first port and adapter (on the investor-side)

Funny thing: so far we were talking about the *OrderRouting* and *MarketFeed* APIs, but in fact we started to work on the *SmartOrderRouting* public API on the *Investor* side.

Indeed, we started to build a C# raw (i.e. without any middleware nor HTTP involved) port, and an adapter to translate from a flat __[DTO](http://en.wikipedia.org/wiki/Data_transfer_object)__ world ... to our internal business logic (OO world).

We continued to build it in TDD mode, but we've been asking tons of questions during the elaboration of this new public API for the SOR: how to expose our events in a non-OO world? How to do it without creating functional race conditions (where you post an investor instruction, and the corresponding answers/events are raised before you had the opportunity to subscribe to them, etc.).

As of today, you can have a look at:
+ Our new __[service/API interface](https://github.com/Lunch-box/SimpleOrderRouting/blob/master/CSharp/SimpleOrderRouting.Interfaces/SmartOrderRouting/Investor/ISmartOrderRoutingService.cs)__ (BTW, we created a new project for SOR interfaces)

but also to
+ __[The test that lead us to it](https://github.com/Lunch-box/SimpleOrderRouting/blob/master/CSharp/SimpleOrderRouting.Tests/SmartOrderRoutingServiceTests.cs)__.

Note: We didn't have much time to work on it (lot's of talking before, even if it was necessary). So don't be cruel with us ;-)

Well guys... I think this is enough for today's Logbook entry. Next session, with (almost) the entire crew will be much more interesting regarding this SOR *hexagonalization* topic.

To be continued thus...
