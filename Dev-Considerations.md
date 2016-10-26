### Besier triangles** 
- generated for triangle just from vertex and normal information (no topology / neighbor connectivity information is needed) http://www.gamasutra.com/view/feature/131389/b%C3%A9zier_triangles_and_npatches.php?print=1
- Intersection of BesierTerain with ray can be computer efficiently since it is quadratic  
http://stackoverflow.com/questions/22644594/intersect-line-vs-quadratic-bezier-triangle
- Box spline should help  ? https://en.wikipedia.org/wiki/Box_spline

### Subdivisions
rule is - for each edge create new vertex in the middle as linear combination of endpoints (3/8 weight) and opposite vertexes (1/8) weight
can be computed also analytically (4th-order polynominal http://www.dgp.toronto.edu/people/stam/reality/Research/pdf/loop.pdf )
https://www.ibiblio.org/e-notes/Splines/loop.html
http://persson.berkeley.edu/pub/persson06subdiv.pdf

http://www.dgp.toronto.edu/~stam/reality/Research/pub.html

Gamasutra - https://www.cs.unc.edu/~dm/UNC/COMP258/subdivision.html

http://462cmu.github.io/asst2_meshedit/

### fast Fluid Solvers
A Simple Fluid Solver Based on the FFT - Jos Stam (<1 page of C-code)
https://github.com/erich666/jgt-code/tree/master/Volume_06/Number_2/Stam2001


SIGGRAPH Source codes
https://github.com/erich666/jgt-code

### Height field ray-tracing
http://computergraphics.stackexchange.com/questions/1725/whats-the-current-state-of-the-art-algorithm-for-ray-tracing-height-fields
http://cvc.cs.sunysb.edu/Publications/2003/QQZKW03/184cgi03.pdf
http://www.iquilezles.org/www/articles/terrainmarching/terrainmarching.htm
Relaxed Cone-stepping
http://http.developer.nvidia.com/GPUGems3/gpugems3_ch18.html
