Classes are used for fitting a linear a quadratic trend on O-C diagram caused by mass
transfer. It is also possible to calculate O-C values from observed times of minima (_O ≡
tO_). The class FitLinear could also be used for removing linear trend in the data and
then fit only quadratic trend, see Example.

Functions and parameters of the both classes are nearly identical. In the case, that
some function is only in one function, it is highlighted.

## Initialization
### ``OCFit.FitLinear(t, t0, P, oc = [ ], err = [ ])``
### ``OCFit.FitQuad(t, t0, P, oc = [ ], err = [ ])``
For initialization these classes, it is necessary to give observed times of minima (O)
and linear ephemeris of minima, i. e. time of reference minimum and period. If the values
of O-C are already calculated, they could be given as the next parameter. If not, they
will be automatically calculated from given times. These values could be immediately
used in other calculations, they are stored in variable ``oc``. It is also possible to give errors
or uncertainties of times of minima (and also O-Cs). Eventually, if there are given only
weights of individual points, it is possible to enter error as an invert value of weight.

**Parameters**:

**t**: numpy.array or list

Observed times of minima (O).

**t0**: float

Time of reference minimum.

**P**: float

Period of the system.

**oc**: numpy.array or list, optional

Calculated values of O-Cs in days.

**err**: numpy.array or list, optional

Errors of O-C values or times O.

## Available functions
### FitLinear
### ``OCFit.FitLinear.FitLinear()``
The basic function for fitting linear trend in O-C diagram. **This function is only
available in a class FitLinear.** New values of linear ephemeris are written to variable ``params``; 
their uncertainties are in variable ``params_err``. The new times (C) are also
calculated stored in variable ``tC`` and new values of O-C stored in variable new ``oc``.

**Output**: numpy.array

New values of O-C calculated on the basis of new linear ephemeris in days.
***

### FitQuad
### ``OCFit.FitQuad.FitQuad()``
The basic function for fitting quadratic trend in O-C diagram. **This function is
only available in a class FitQuad.** New values of Q and linear ephemeris are written
to variable ``params``; their uncertainties are in variable ``params_err``. The new times (C) are
also calculated stored in variable ``tC`` and new values of O-C stored in variable new ``oc``.

**Output**: numpy.array

New values of O-C for calculated Q and linear ephemeris in days.
***
### FitRobust
### ``OCFit.FitLinear.FitRobust(n iter = 10)``
### ``OCFit.FitQuad.FitRobust(n iter = 10)``
The function for fitting linear / quadratic trend in O-C diagrams using robust regression. 
It is suitable to use this function in cases if there are a lot of outlier points in the
data. New values of fitted parameters are written to variable ``params``; their uncertainties
are in variable ``params_err``. The new times (C) are also calculated stored in variable ``tC``
and new values of O-C stored in variable new ``oc``.

**Parameters**:

**n iter**: integer, optional

Number of iterations.

**Output**: numpy.array

New values of O-C.
***
