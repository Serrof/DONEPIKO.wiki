October 22, 2018: v1.0

October 23, 2018: v1.0.1
  - merge of constants and parameters files into a single one, using dictionaries

October 24, 2018: v1.0.2
  - more precise values of constants and some more comments and small improvements

October 30, 2018: v1.0.3
  - more docstring and refactoring of numerical integration within solver and plotter

December 5, 2018: v1.0.4
 - fix of bugs with conversions between time and true anomaly plus simplifications in code of numerical indirect method

December 7, 2018: v1.0.5
 - default conf now in XML file and new possibility to edit it in the loop, plus recently introduced bug-fix

December 11, 2018: v1.0.6
 - introduction of Abstract Base Classes and of a "copy" method for various objects

December 23, 2018: v1.0.7
 - introduction of a "zero-gravity" dynamics and bug-fix for primer vector plot with numerical propagation

January 8, 2019: v1.0.8
 - plots can now be closed via the plotter or master and N-body dynamics inherit from a base class

January 23, 2019: v1.1
 - added possibility to load configuration file on the go and fixed two recently introduced bugs: one with trajectories
 around circular out-of-plane L1, 2 or 3; and one with numerical indirect approach about possible index out of range in
extraction of anomalies with unit norm for primer vector

March 7, 2019: v1.2
- a few formal changes to make the code compatible with Python 3

March 12, 2019: v1.2.1
- integrators have been slightly refactored. In particular, there is now an abstract class for schemes with step-size control. A new option, namely the Runge-Kutta-Felhberg 4(5) algorithm, is the only current inheritor.

March 19, 2019: v1.2.2
- fixed a setter and removed some unnecessary uses of numpy.array and math.pow

April 2, 2019: v1.2.3
- fixed a bug with integration tolerance for more than one state variable and introduced back-ward integration 

June 16, 2019: v1.2.4
- removed unnecessary computations at initialization of Burlish-Stoer integrator and other minor changes

June 22, 2019: v1.2.5
- now using errors instead of simple prints

July 7, 2019: v1.2.6
- code optimization, in particular using numpy

August 5, 2019: v1.2.7
- bug fix with evaluation of out-of-plane dynamics and some code simplifications

September 7, 2019: v1.2.8
- faster integrators thanks to pre-computed quantities

October 8, 2019: v1.3.0
- tolerance for relative error now accepted by integrators with adaptive step-size

October 28, 2019: v1.4.0
- introduced class methods, in particular for factories, hence some changes of calls

January 5, 2020: v1.4.1
- changed the name and default value of a configuration parameter

February 4, 2020: v1.4.2
- replaced fabs with abs

March 25, 2020: v1.4.3
- bunch of small code improvements

March 28, 2020: v1.4.4
- fix of new bug with an integrator (plus speed-up) and option now for all of them to not save the history of steps (better for memory, especially with vectorized integration)

April 13, 2020: v1.4.5
- improved use of built-in functions and now raising errors rather than returning them

April 20, 2020: v1.4.6
- improved doc-string and spacing

June 18, 2020: v1.4.67
- used better methods for system inversion and matrix multiplication

July 29, 2020: v1.5
- added more configuration parameters, allowed plots to be selected and fixed a rare bug when merging in- and out-of-plane controls

August 5, 2020: v1.5.1
- added a conversion from Keplerian elements to position-velocity vector and solved minor bug with Kepler equation's solver