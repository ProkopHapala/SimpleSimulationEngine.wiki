Consider I have a spacial datastructure which divide space into some bounding boxes ( e.g. 3D grid, octree, bounding volume hierarchy ), in each box I have stored several objects (e.g. spherical balls). 

Now I would like to do these two operations:
 * shoot a ray from point `gun.pos` in direction `gun.dir` and execute `ball.some_procedure()` for all balls which colide with that ray.
 * execute `some_procedure(ball,test_ball)` for all balls which collide with a test ball

The straightforward code for this operations (without iterators) would look something like this:

ball-ball collision
```c
boxes = grid.getOverlapingBoxes( test_ball.pos, interaction_radius );
for( box : boxes ){
   for( ball : box.getObjects() ){
      if( test_ball.collide( ball ) )  some_procedure(ball,test_ball);
   }
}
``` 

ball-ray collision
```c
ray.init(gun.pos, gun.dir); 
grid.initRayCating( ray );
while( box = grid.nextBoxOnRay() ){
    objects = box.getObjects()
    objects.sortAlongDirection( ray.dir );
    for( ball : objects ){
        if( ball.collide( ray ) ) ball.some_procedure();
    }
}
``` 

#### Not nice things about this solutions:
* user have to write quite lot of code each time he wants to test for some collisions
* if `objects` or `boxes` are returned as some container (e.g. array). This could make several problems
  * user should take care about this containers ( either allocate/deallocate them, or keep them as some `static` temporaries )


  *  