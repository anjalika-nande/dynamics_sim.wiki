The user can define the game to be modeled by subclassing the ```Game``` class. This involves defining the number of players and strategies used, along with the pay-off matrix and equilibria.

Example of a Hawk-Dove game:

```python
from games.game import Game

class HawkDove(Game):
    DEFAULT_PARAMS = dict(v=30, c=60)
    STRATEGY_LABELS = ('Hawk', 'Dove')
    PLAYER_LABELS = ('Player 1', 'Player 2')
    EQUILIBRIA_LABELS = ('All_Hawk', 'All_Dove', 'Hawk_Dove', 'Dove_Hawk')

    def __init__(self, v, c, equilibrium_tolerance=0.1):
        payoff_matrix = (( (v - c) / 2.0, v),
                         (0, v / 2.0))

        player_dist = (1/2, 1/2)
        super(HawkDove, self).__init__(payoff_matrices=payoff_matrix, player_frequencies=player_dist,
equilibrium_tolerance=equilibrium_tolerance)

    @classmethod
    def classify(cls, params, state, tolerance):
        p = params
        threshold = 1-tolerance
    
        if state[0][0] >= threshold:
            return 0
        elif state[1][1] >= threshold:
            return 1
        elif state[1][0] >= threshold:
            return 2
        elif state[0][1] >= threshold:
           return 3
       else:
           return super(HawkDove, cls).classify(params, state, tolerance)
```
General Procedure:
1. Determine which game you wish to model and subclass the game class. If the game being modeled is symmetric i.e. all players choose from the same strategy set then you can subclass the SymmetricNPlayerGame class instead for convenience (see below). 
2. Define default values and parameters.
3. Prepare the payoff matrices for each of the n players. They should be n-dimensional matrices which vary player 1's strategies at the first level, then player 2's strategies at the second level etc.
4. Call the super class method with the matrices, player distributions, and equilibria.
5. Override class method 'classify' in order to define when particular equilibria of interest are achieved. The first index of the variable 'state' corresponds to the player, and the second index their strategy.

## ```SymmetricNPlayerGame``` ##

A convenience class that provides the logic for an N player game where each player chooses from the same strategy set. The Hawk-Dove game defined above is a symmetric 2 player game and can be created using this class instead. For example,

```python
from games.game import SymmetricNPlayerGame

class HawkDove(SymmetricNPlayerGame):
    DEFAULT_PARAMS = dict(v=30, c=100)
    STRATEGY_LABELS = ('Hawk', 'Dove')
    EQUILIBRIA_LABELS = ('All_Hawk', 'All_Dove', 'Hawk_Dove', 'Dove_Hawk')

    def __init__(self, v, c, equilibrium_tolerance=0.1):
        payoff_matrix = (((v - c) / 2.0, v),
                         (0, v / 2.0))

        super(HawkDove, self).__init__(payoff_matrix=payoff_matrix, n=2, equilibrium_tolerance=equilibrium_tolerance)

    @classmethod
    def classify(cls, params, state, tolerance):
        p = params
        threshold = 1-tolerance

        return super(HawkDove, cls).classify(params, state, tolerance)
```
