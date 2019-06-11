DyPy provides different graphing options including contour and 3D wire plots. Some are predetermined depending upon the type of simulation. 

While running any simulation, ``` graph ``` is an optional keyword that takes the form of a dictionary.

Key values, with examples :
* type: The type of graph to plot. Defaults to a 2D plot. The 3D options include '3d' (wire plot) and 'contour' (contour plot).
* lineArray=[(1, 2, 0, 5), (0, 100, 2, 0)] : Draws lines using the tuples as end points (xStart, xEnd, yStart, yEnd)
* normalize=5 : If a value is inputted the axis values will be normalized to that value.
* options=['area'] : these are turned on when included inside options. Possible values are: area, meanStratLine, modeStratLine, payoffLine, noLegend, smallFont (18), largeFont (36).

For example: ```s = GameDynamicsWrapper(PrisonersDilemma,WrightFisher)```

```s.simulate(num_gens=50000, graph=dict(lineArray=[(1, 2, 0, 5)], options=['meanStratLine', 'area']))```

The contour and 3D wire plots are mainly to be used while plotting the effect of varying 2 or more parameters in the simulation.

For example: ```s = VariedGame(PrisonersDilemma,WrightFisher)```

```s.vary_2params('R', (0, 10, 20), 'T', (0, 10, 20), num_iterations=50,num_gens=100, graph=dict(type='contour', lineArray=[(0, 10, 0, 10)]))```

Graph attributes like the color scheme, font sizes etc can be changed in the module 'plot.py' that takes care of plotting the data. Classes in the module 'results.py' prepare the results of the simulation for plotting.