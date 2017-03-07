### Multi-Component simulation in Eulerian picture
 - Eulerian picture is more efficient since it is simple array, does not need nearest-neihbor search. The problem is that boundaries between non-mixing fluids are smeared out
 - *face-volumes* - each face has it's own compartment (like if it is a pipe) which is connected to two ends (nodes with pressure). Each pipe contains two liquids separated by boundary.  See `Dropbox/KnowDev/EulerianMultiLiquid.odp`
 
https://image.slidesharecdn.com/lcs-151013013708-lva1-app6891/95/finding-lagrangian-coherent-structures-using-community-detection-9-638.jpg?cb=1444885992

http://scicomp.stackexchange.com/questions/26326/avoid-component-mixing-in-eulerian-simulation-of-plastic-deformation-of-solid