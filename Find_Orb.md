
Find_Orb was created by Bill Gray as a personal project to track asteroids. 


> Inquiring Minds are sometimes curious about the entire "black art" of turning astrometric data into orbital elements. This was my main motivation for writing Find_Orb. (And it's turned out to be useful for instructional purposes; I occasionally hear from people using Find_Orb as part of their coursework.) You can find out what effect Jupiter has on the orbit of an object of interest, or how certain observations worked to change the knowledge of the orbit.

-*Bill Gray on why [Find_Orb exists](https://www.projectpluto.com/find_orb.htm#Why_Find_Orb)*

You can find the documentation and software at Project Pluto's website, https://www.projectpluto.com/find_orb.htm.

## Installation

For most Find_Orb can be installed with `conda`. It can be found in the conda repo here, https://anaconda.org/conda-forge/findorb. It just requires a regular conda install.

## Running with orb_it
First, you have to import it into your program,
```
from orb_it.backend import FINDORB
```
`FINDORB()`class docstring,
```
Find_Orb integrator backend for orb_it testing.

    Keyword Arguments
    -----------------
    config_file : str, optional
        Path to Find_Orb's configuration file.

    Attributes
    ----------
    name : str
        Name of the integrator.
```

