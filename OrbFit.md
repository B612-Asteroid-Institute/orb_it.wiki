# Introduction
OrbFit's (outdated) documentation can be found here, http://adams.dm.unipi.it/~orbmaint/orbfit/OrbFit/doc/help.html

## How to install OrbFit
The current install of OrbFit for Linux can be found here, http://adams.dm.unipi.it/~orbmaint/orbfit/. Detailed instructions on how to properly install OrbFit will be coming soon.

## How to run OrbFit with orb_it
First, you need to import it,
```
from orb_it.backend import ORBFIT
```
`ORBFIT()` class docstring,
```
OrbFit integrator backend for orb_it testing.

    Keyword Arguments
    -----------------
    orbfit_path : str, optional
        Local path to the location of OrbFit install. Defaults to `$HOME`.
    arc_limit : int, optional
        If the number of days in an arc exceed this limit, the first months worth of observations or first 8 observations are used for the initial fit 
        for Orbit Determination.
        Default is 31 days.

    Attributes
    ----------
    name : str
        Name of the integrator.
