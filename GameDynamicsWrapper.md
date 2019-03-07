A helper class that wraps a dynamics class and a game class and provides helper methods for simulation.
The object associated with it can be created by specifying the game to be simulated along with the dynamics. Optional keyword arguments associated to the game and dynamics may be specified to over-ride the defaults.

For example:
```Python
s=GameDynamicsWrapper(HawkDove,Moran,dynamics_kwargs={'pop_size'=1000})
```
This class provides two simulation methods,
1. ```simulate```: Simulate the game for a given number of generations.
2. ```simulate_many```: Simulate the game for a given number of generations for multiple iterations.