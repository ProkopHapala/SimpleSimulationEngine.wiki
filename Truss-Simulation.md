## Linearized Truss Elasticity

Normally we calculate spring force due to bond between two points as
```C++
   d  = p[j] - p[i];
   l  = length(d);
   h  = h/l; 
   dl = l-l0;
   f = h*(dl*k);  
```

There are several problem with this approach:
 1. **numerical stability** - the calculation of the length $l$ is numerically inaccurate because we subtract two large close number at two places.
    * `d=p[j]-p[i];` is numerically inaccurate when the points `{\vec p}_i` and `{\vec p}_j` are close to each other but far from the origin ${\vec p}_0=(0,0,0)$. This can happen easily e.g. for space-ship simulation which has short sticks with lengh $~1[m]$ at the distant end of girders $~10000[m]$ from the center. Here we immediaterly loose 4-orders of numerical precission.
    * `dl = l-l0` - is numerically inaccurate especially assuming that stick are rather stiff and usually cannot be strained more than $~1%$. 
      Then this inaccurate value is magnified by multiplication by stiffness $k$ which is typically very large. 