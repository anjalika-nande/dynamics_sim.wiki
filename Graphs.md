There are several different graphing options including 3D plots. Some are predetermined depending upon the type of simulation. 

While running any simulation, ``` graph ``` is an optional keyword that takes the form of a dictionary.

Key values, with examples :

* lineArray=[(1, 2, 0, 5), (0, 100, 2, 0)] : Draws lines using the tuples as end points (xStart, xEnd, yStart, yEnd)
* normalize=5 : If a value is inputted the axis values will be normalized to that value.
* options=['area'] : these are turned on when included inside options. Possible values are: area, meanStratLine, modeStratLine, payoffLine, noLegend, smallFont (18), largeFont (36).

For example: ```s.simulate(num_gens=50000, graph=dict(lineArray=[(1, 2, 0, 5)], options=['meanStratLine', 'area']))```
