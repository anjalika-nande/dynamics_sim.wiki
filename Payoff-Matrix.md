The ```PayoffMatrix``` class encapsulates the notion of a set of payoff matrices for a game (one for each player).  The payoff matrices themselves are defined while creating the ``` Game ```. For an n player game, they should be n-dimensional matrices which vary player 1's strategies at the first level, then player 2's strategies at the second level etc. The ```PayoffMatrix``` class provides convenience methods for the user to get the payoff for each player given a strategy set, as well as to calculate the expected payoffs given a distribution of players playing each strategy.

Some important class methods that the user may need to redefine depending upon their game of interest :

* ```get_expected_payoff``` :  Computes the expected payoff for a player playing a specific strategy given a state of the system. Users may want to redefine the function that adds the effect of frequency dependent bias to the expected payoff. 

* ```compute_dominated_strategies```: This method computes strategies that are dominated by other strategies for each player and can be used to analyze complicated payoff matrices.
