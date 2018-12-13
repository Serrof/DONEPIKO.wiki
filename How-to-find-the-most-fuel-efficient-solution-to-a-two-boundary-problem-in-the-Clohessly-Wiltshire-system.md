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
