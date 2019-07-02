Currently DyPy consists of three types of dynamics : WrightFisher (stochastic), Moran (stochastic) and Replicator (deterministic)

Optional key-word arguments along with their default values are:
* number_groups = 1 : Number of groups in the population. > 1 implies there is also group selection in addition to individual selection.
* pop_size = 100 : Total population size.
* rate = 0.01 : Rate of group selection, this plays a role only when number_groups > 1.
* stochastic = True : Whether the dynamics used are stochastic or deterministic.
* uniDist = False : Whether the initial population distribution of the stochastic game should be drawn from a uniform distribution normally it is drawn from a monomial which places a higher probability upon non-skewed population proportions. 
* fitness_func = None : A function that takes the pay-off and selection strength as an input and returns a value for the fitness. If None, it defaults to an exponential function mapping pay-offs to fitness for stochastic dynamics and a linear function for deterministic dynamics.
* selection_strengthI = 0.2 : The degree to which the pay-offs determine the next generation for individual level selection.
* selection_strengthG = 0.2 : The degree to which the pay-offs determine the next generation for group level selection.