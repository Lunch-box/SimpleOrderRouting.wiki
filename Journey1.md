# User stories

## User story #1
As an investor I want to be able to send an order for a quantity greater than is available on any individual venue. As an example, having market A with 125 stocks (for selling) @ $100, B with 55 @ $100 (for selling), I want to buy 150 @ $100. 

Markets can be static.

### scenario 1: 
 __Given__ market A: 150 @ $100, 
  market B: 55 @ $101 
 __When__ Investor wants to buy 125 stocks @ $100
 __Then__ SOR executes 125 stocks on market A


       => market A sends back confirmation

       => SOR confirms execs

    


