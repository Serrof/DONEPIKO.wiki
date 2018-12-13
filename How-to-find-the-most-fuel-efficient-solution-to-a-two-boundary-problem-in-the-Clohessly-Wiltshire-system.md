Start with some imports:

`import utils`

`import random`

`import numpy`

`import math`

`import master`

`import plotter`

`import dynamics_factory`

Create the appropriate dynamics, for instance for an Earth orbit with a period of 2 hours:

`dyn = dynamics_factory.CircularRestricted2BodyProblemEarthFromPeriod(period=7200.0)`

Define some initial conditions:

`nu0 = 0.5 * math.pi`

`nuf = nu0 + 2.5 * math.pi`

`x0 = numpy.zeros(hd * 2)`

`x0[0] = 1000.0`

`xf = numpy.zeros(hd * 2)`

Put them in the right structure:

`BC = utils.BoundaryConditions(nu0, nuf, x0, xf)`

Define the features of the plots e.g. the Euclidean norm and the linear dynamics, analytically propagated as a function of the true anomaly:

`plr = plotter.Plotter(dyn, BC, p=2, anomaly=True, linearized=True, analytical=True)`

Choose the optimization approach e.g. indirect, then run and plot:

`master = master.Master(indirect=True, p=2, plr=plr)`

`master.solve()`

`master.plot()`

`master.show()`