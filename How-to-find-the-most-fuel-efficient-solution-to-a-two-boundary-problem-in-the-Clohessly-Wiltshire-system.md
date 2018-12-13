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
