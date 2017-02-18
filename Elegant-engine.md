Goal is to make simple physical and rendering engine which is simple and fast, still enough general. Main focus is on physics. The main motivation is that I see that ad hoc approach to this topic with lot of specialized functions leads to unmanageable mess.

### Basic ideas
 - Core is physical scene graph traversed in` physics_update`, which evaluate all physical links and interactions between objects
 - rendering is done independently by taking global transform `gpos,grot` resulting from physics update. Rendering is usually just calling some mesh. Specialized render may be for terrain, clouds and other particle systems.
 - we use 3D objects for everything, 2D and 2.5D are emulated by 3D objects with custom controller.

### Parformance attempts
 - if possible, we want to use static functions (not virtual) for basic operations such as `update` and `draw`. There is many more physics `update` calls, therefore we should keep this overhead low.
 - for graphics it  


### class structure

```
class Point{
   Vec3d pos;
}
class PointBody{
   Vec3d pos,vel,force;
   double mass;
}
class Obj3D{
   Vec3d pos;  // global translation
   Mat3d rot;  // global rotation or just quaternion ?
   Vec3d span; // global size, bounding box, scaling along axis
   virtual update(double dt);
   virtual update(double dt);
}
class RigidBody : Obj3D{
   Quat4d qrot;
   double mass;
}
```


see problem here
http://www.cprogramming.com/tutorial/multiple_inheritance.html