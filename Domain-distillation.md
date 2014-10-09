The perfect place to keep an eye on what we learned during our SOR journey.
- - -

Our SOR will handle Stocks.

## Types of SOR
+ We distinguish two kind of Smart Order Routing system:
 + __Legacy SOR:__ receives orders to be executed as inputs (from human Traders, Order Management Systems, Hedging Systems), and splits them into several limit orders on various execution venues to ensure their best execution (via order execution strategies)
 + __Modern/Adaptive SOR:__ receives investment intentions (e.g. I want to sell all my apple stocks, but only if the price is above ...) as inputs, and translates them into orders that will be then executed through the best possible execution strategies. A Modern/Adaptive SOR must also provides audit trail for every execution in order to prove best execution if requested by the financial regulators (see. __[the MIFID directive](http://en.wikipedia.org/wiki/Markets_in_Financial_Instruments_Directive)__). 

+ Somehow, a SOR is like a broker (giving the illusion of a single execution venue to the investor(s), whatever the number of used execution venues.

## Various concepts that we must not confused
1. Investor's intentions / objectives
1. Execution constraints
1. Order Execution modalities (e.g. Immediate or Cancel-IOC, Fill or Kill-FOK)
1. Orders triggering conditions
1. Execution strategy algorithms. E.g. 
 + WAP: Weighted Average Price
 + T-WAP: execute one million every 5 minutes (cuz I want to execute 1M during the next 2 hours)
 + V-WAP: volume waited


## On the investor-side (e.g. OMS, Hedge, ...)
We have 
+ __[T/P (Take Profit) order](http://www.investopedia.com/terms/t/take-profitorder.asp)__
+ __[Stop Loss order](http://www.investopedia.com/terms/s/stop-lossorder.asp)__
+ __[OCO (One Cancels the Other Order)](http://www.investopedia.com/terms/o/oco.asp)__ : A combination of T/P order and a Stop loss order (but only one will be executed)
+ __Entry order__: A combination of an 'Entry' (limit) order and an OCO order. The OCO order will be executed only if the 'Entry' order is executed.
+ __Entry Loop__: An Entry Order which triggers the same Entry order when the previous has been executed

### About Risk
Important: the SOR must follow the risk related constraints chosen by the investor (that must be asked by the broker). e.g. Will you only accept full or partial execution?

- - -

## On the market-side
The various Markets aren't identical in their service offering, APIs, ...
For now, Markets will be limited to:
+ Various Order types
 + __Market orders__ (Immediate Or Cancel-IOC, Fill Or Kill-FOK)
 + __Limit Orders__ (indicating the price), with various modalities such as [Immediate Or Cancel-IOC](http://www.investopedia.com/terms/i/immediateorcancel.asp), or - [Good 'till Cancel-GTC](http://www.investopedia.com/terms/g/gtc.asp)

+ Variable Rounding rules for prices and quantities

+ Different Market opening hours

+ Other subtle differences in order lifecycle management (TBD)

A Limit Order is usually defined by:
+ A quantity
+ A price
+ The Instrument
+ The modalities (Running, ImmediateOrCancel?)

__Important for SOR:__ the investor-side lifecycle must be different from the market-side lifecycles (retry and Co).

## Orders Execution Strategies
The simplest ones:

1. __Simple Strategy:__ Targets one market only to execute related order(s)

1. __Sweep Strategy:__ Targets multiple markets to execute related order(s)
