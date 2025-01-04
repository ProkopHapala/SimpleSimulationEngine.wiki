
See [SpaceCraft combat simulator project](https://github.com/users/ProkopHapala/projects/4)

## Numerical accuracy on GPU

   - Projective dynamics solver of linear system $A {\vec p}={\vec b}$ is not sufficiently stable on GPU in single precision `float`.
   - This is because we substract large similar numbers $\sum p_j k_{ij}$ 
   - we can solve this by searching just for displacement $\vec d = \vec p - \vec p_0$ from some reference position $\vec p_0$
   - This means solving system  $A \vec d = b - A {\vec p}_0 = {\vec r}_0$
   - We can simply calculate resudual right hand side ${\vec r}_0 = b - A {\vec p}_0$ on CPU in `double` precision
      - ${\vec r}_0$ as well as ${\vec d}$ are expected to be small
   - Then we solve $A {\vec d} = {\vec r}_0$ on GPU in single precision `float` arithmetis using some higly paralelizable solver such as **Jacobi** or **Gauss-Seidel**. 
      - We can accelerate both **Jacobi** and **Gauss-Seidel** by momentum (or Chebyshev) acceleration.
         - Momentum acceleration $x_k=y_k+\beta v_{k-1}$ where:
            - $y_k = J x_{k-1}$ is result of current Jacobi (or Gauss-Seidel) iteration ( i.e. matrix J represent the application of one Jacobi or Gauss-Seidel iteration step)
            - $v_k = x_k - x_{k-1}$ is momentum from the previous iteration  

## Better sliders 

- Current sliders seems to deform wheels (introducing considerable strain)
   - this seems to be bacause they are not placed accuractely enough respecting the wheel radius
      - This is perhaps also because the anchor points are in vertexes, rather than in the middle of edge
         - we should make popper anchor-points which are placed accurately and connected to the girder by sticks 

## Truss Generation

- Make generator of the parabolic antena or plazma nozzle
   - it should originate from tiangular (hexagonal) grid ( i.e. triangle-fan, where each triangle is patch of smaller trinagles )
- Make triangular plates with support truss, in varuous shapes
   - triangle
   - rhombus
   - trapezoid
   - hexagon
   - circle (or any other sooth curve (with cutted edged) 
- Build Girder-truss from simple skeleton rather than independend pieces welded together
   

 
