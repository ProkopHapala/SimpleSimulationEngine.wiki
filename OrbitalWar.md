# SpaceCraft Editor

## Stand alone programs:
 
* [SolarSystemMap.cpp](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/SolarSystemMap.cpp) - Map od solar systems with many asteroides obtained from asteroid database (including realistic orbits and velocities)
* [test_OptContinuousThrust.cpp](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/test_OptContinuousThrust.cpp) - Otimization of orbital trajectory with propulsion engines with continuously variable thrust (e.e. ion engines). They are assumed to be limited by power (energy flow), the thrust can be increased at the cost of lower specific impulse (i.e. higher propelant consumption).
* [test_SpaceFlightODE.cpp](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/test_SpaceFlightODE.cpp) - simulates trajctory of space-craft by integration of equations of motion using [ adaptive runge kuttaODE integrator](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/common/dynamics/ODEintegrator.h). In particular it uses [Runge–Kutta–Fehlberg](https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta%E2%80%93Fehlberg_method).
* [spaceCraftDynamics.cpp](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/spaceCraftDynamics.cpp) - Simulates dynamics of spacecraft (e.g. when it is rotating or conducting other inner-manuevers)
* [spaceTactics.cpp](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/spaceTactics.cpp) - Example of using the engine to simulate a simple tactical sitiation where 

## Modules:

* [SpaceCraft.h](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/SpaceCraft.h)
* [SpaceBodies.h](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/SpaceBodies.h) - Utilities for simulation of planets and other objects orbiting in solar system.
* [RublePile.h](https://github.com/ProkopHapala/SimpleSimulationEngine/blob/master/cpp/apps/OrbitalWar/RublePile.h) - Generate and store structure of an astoriede in space.

