Orb_it has many different uses. It can load orbits from a local file, query orbits from JPL Horizons, and has python wrapper functions for the three integrators it supports.

It is recommended to use orb_it inside a Jupyter Notebook environment as the interactive viewing elements like the pandas dataframes and object classes would be obscured and clunky otherwise.


## Outline of orb_it's Functionality
* [runTest()](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Using-the-Tester#runtest)
* [Orbits Object (raiden)](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Handling-Orbits)
  * [loadOrb()](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Handling-Orbits#loadorb)
  * [getOrbHorizons()](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Handling-Orbits#getorbhorizons)
* [Backend Functions](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Backend-Functions#functions) (for individual supported integrator functionality see [Integrators](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Integrators))
  * [_propagateOrbits()](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Backend-Functions#backend_propagateorbits)
  * [_generateEphemeris()](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Backend-Functions#backend_generateephemeris)
  * [_orbitDetermination()](https://github.com/B612-Asteroid-Institute/orb_it/wiki/Backend-Functions#backend_orbitdetermination)