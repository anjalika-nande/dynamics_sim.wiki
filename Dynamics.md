Currently DyPy consists of three types of dynamics : WrightFisher (stochastic), Moran (stochastic) and Replicator (deterministic). Users can also define their own dynamics by subclassing the DynamicsSimulator class in dynamics.py.

Optional key-word arguments along with their default values are:
* ```number_groups``` = 1 : Number of groups in the population. > 1 implies there is also group selection in addition to individual selection.
* ```pop_size = 100``` : Total population size.
* ```rate``` = 0.01``` : Rate of group selection, this plays a role only when number_groups > 1.
* ```stochastic = True``` : Whether the dynamics used are stochastic or deterministic.
* ```uniDist = False``` : Whether the initial population distribution of the stochastic game should be drawn from a uniform distribution normally it is drawn from a monomial which places a higher probability upon non-skewed population proportions. 
* ```fitness_func = None``` : A function that takes the pay-off and selection strength as an input and returns a value for the fitness. If None, it defaults to an exponential function mapping pay-offs to fitness for stochastic dynamics and a linear function for deterministic dynamics.
* ```selection_strengthI = 0.8``` : The degree to which the pay-offs determine the next generation for individual level selection.
* ```selection_strengthG = 0.8``` : The degree to which the pay-offs determine the next generation for group level selection.

## Replicator Dynamics
In evolutionary game theory, the Replicator equation is used as a **deterministic** game dynamics where strategies evolve proportional to their fitness in the absence of mutations.

Key-word arguments specific to the Replicator Dynamics:
* ```generation_skip = 1``` : To be interpreted as the amount of time increment per generation. Larger value leads to faster dynamics.

## Moran
The Moran model is a **stochastic** process that is used to model evolution in finite population sizes. At each time-step an individual is chosen proportional to their fitness (as given by the pay-offs) to reproduce and they replace a randomly chosen individual in order to keep the population size fixed. This process therefore leads to overlapping generations.

### Moran with group selection
At each time-step either individual or group-level selection occurs. One individual is chosen proportional to their fitness from the entire population to reproduce at each time-step for individual-level dynamics. Whereas, for group-level dynamics a group is chosen to reproduce proportional to it's average fitness. Both the population size (total and in each group) and the number of groups is kept fixed.

Key-word arguments specific to the Moran Dynamics:
* ```mu = 0.0``` (Default): Mutation rate per reproduction event. User can input either a global mutation rate in the form of a float or can specify a mutation matrix which is a list of n lists where n is the number of player types. Each list has the length equal to the number of strategies of that player. i.e. we give the possibility that each strategy can have its own mutation rate.

## Wright-Fisher
The Wright-Fisher process is also a **stochastic** process that is used to model evolution in finite population sizes. At each generation, all individuals reproduce proportional to their fitness (as given by the pay-offs) and the next generation is obtained by randomly sampling from this pool of off-spring keeping the population size fixed. This process corresponds to non-overlapping generations.

### Wright-Fisher with group selection
At each time-step either individual or group-level selection occurs. During individual (group) level selection, all individuals (groups) in the population reproduce proportional to their fitness keeping the population size in each group as well as the number of groups fixed.

Key-word arguments specific to the Wright-Fisher process:
* ```mu = 0.0``` (Default): Mutation rate per generation. User can input either a global mutation rate in the form of a float or can specify a mutation matrix which is a list of n lists where n is the number of player types. Each list has the length equal to the number of strategies of that player. i.e. we give the possibility that each strategy can have its own mutation rate.