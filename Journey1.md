# User stories

## User story #1
As an investor I want to be able to send an order for a quantity greater than is available on any individual venue.

Note: Markets can be static.

### scenario 1: 
    GIVEN market A: 150 stocks at $100, 
    market B: 55 stocks at $101 
    WHEN Investor wants to buy 125 stocks at $100
    THEN SOR executes 125 stocks at $100

### Hey I can edit this ! Another, more literate version (and step 1 & 2 use the same stepdef)
    Given Market A has 150 stocks at $100
    And Market B has 55 stocks at $101
    When an investor wants to buy 125 stocks at $100
    Then SOR executes 125 stocks at $100


