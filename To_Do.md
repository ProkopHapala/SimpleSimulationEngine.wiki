# C++ stand alone

### Algorithm and data structures

 * implement own HashSet by open indexing where bucket identifier is value of pointer
 * implement own ordered set with as something between [SkipList](https://en.wikipedia.org/wiki/Skip_list) and [B-tree](https://en.wikipedia.org/wiki/B-tree); The nodes should be 


### Simulations
 * 2D N-body simulations with tiles (active, and converged tiles) using `HashMap2D` with fast finite radius pair interaction force given as `r2=dx*dx + dy*dy; fr = (1-r2)^2; (fx,fy)=fr*(dx,dy)`  

### Games
 * SpaceShip similator - Build your spaceship and fight with it, using proper physics, realistic materials and technologies in Solar System.
 * AirCraft Simulator where you can build aircraft and try to fly and fight it. All according to proper physics (RigidBody dynamics, aerodynamics, proper damage model, ... )
 * Ship simulator
   * Sail Ship
   * BattleShip
 * Castel Build and Figth - easy creastion of castle ( from Convex polygons in `HashMap2d`, of from discrete tiles on `GridMap2D` ). Inspired by Stronghold.
 * Tactical TotalWar like formation battles from top-view where formations of soldiers are abstracted by soft-bodies ( like rect/quad/triangle/line ) or particles instead actual 3D modesl of individual soldiers. May use also grid based fields by FFT. 

# Python ( + ctypes C++ libs )

* KosmoSuite - simulation enviroment for various space problems
  * Atomic bomb explosion simulator
  * Particle in electromagnetic field 
  * NBody dynamics
  * SoftBody dynamics
* ChemSuite
  * solution of chemical equations


# Technical

### networking
* https://www.youtube.com/watch?v=LNSqqxIKX_k
* http://content.gpwiki.org/SDL:Tutorial:Using_SDL_net
* http://www.sdltutorials.com/sdl-net-part-1-user-tutorial
* http://headerphile.com/sdl2/sdl2-part-12-multiplayer/
* http://beej.us/guide/bgnet/output/html/multipage/index.html
* working UDP example in my dropbox 
   * https://www.dropbox.com/sh/1h88trqs93cfd25/AACrg5VyAQcCrAfHUVG19hbLa?dl=0
   * /dropbox/mydevsw/ccko/SDL2/SDL2_net/UDP

### serialization
* http://stackoverflow.com/questions/8513202/c-how-to-send-structures-over-socket
* http://stackoverflow.com/questions/1577161/passing-a-structure-through-sockets-in-c
* https://developers.google.com/protocol-buffers/?csw=1
* http://www.boost.org/doc/libs/1_36_0/libs/serialization/example/demo.cpp
* https://github.com/google/protobuf/blob/master/examples/add_person.cc