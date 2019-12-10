The ```PayoffMatrix``` class encapsulates the notion of a set of payoff matrices for a game (one for each player). It provides convenience methods for the user to get the payoff for each player given a strategy set, as well as to calculate the expected payoff given a distribution of players playing each strategy.

Some important class methods are:
* ```get_expected_payoff``` :  Computes the expected payoff for a player playing a specific strategy given a state of the system. The user can also define a function that adds the effect of frequency dependent bias to the expected payoff. 

* ```compute_dominated_strategies```: This method computes strategies that are dominated by other strategies for each player.

**Add rest of the methods**