# Introduction to Find_Orb 
Find_Orb was created by Bill Gray as a personal project to track asteroids. You can find the documentation and software at Project Pluto's website, https://www.projectpluto.com/find_orb.htm.

## How to install Find_Orb

For most Find_Orb can be installed with `conda`. It can be found in the conda repo here, https://anaconda.org/conda-forge/findorb. It just requires a regular conda install.

## Running Find_Orb with orb_it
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

