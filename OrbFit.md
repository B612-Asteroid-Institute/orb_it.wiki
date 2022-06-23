OrbFit is a Fortran-based Orbit Integrator with connections to the [Minor Planet Center](https://www.minorplanetcenter.net/).
> OrbFit is a software system allowing one to compute the orbits of asteroids (soon also comets) starting from the observations, to propagate these orbits, and to compute predictions on the future (and past) position on the celestial sphere. It is a tool to be used to find a well known asteroid, to recover a lost one, to attribute a small group of observations, to identify two orbits with each other, to study the future (and/or past) close approaches to Earth, thus to assess the risk of an impact, and more.

-*OrbFit Documentation, [What is OrbFit?](http://adams.dm.unipi.it/~orbmaint/orbfit/OrbFit/doc/help.html#whatis)*

OrbFit's (outdated) documentation can be found here, http://adams.dm.unipi.it/~orbmaint/orbfit/OrbFit/doc/help.html

## Installation
The current install of OrbFit for Linux can be found here, http://adams.dm.unipi.it/~orbmaint/orbfit/. Detailed instructions on how to properly install OrbFit will be coming soon.

## Running with orb_it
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
