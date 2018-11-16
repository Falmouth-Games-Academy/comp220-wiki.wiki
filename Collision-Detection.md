# Overview
Collision detection is the process of finding out if objects in the game are intersecting with each other. Often, collision detection will also involve correction of movement to simulate the effects of two objects colliding (Such as rebounding or stopping).

# Bounding Volumes
As objects in a game tend to be complex shapes, it is easier to create a simpler shape - referred to as a Bounding Volume or Collision Mesh - to represent the collision area of an object. These are often cubes or spheres (or squares and circles in 2D) and allow for less complex collision detection routines, although this is at the expense of accuracy, since these basic shapes will usually not match the object's mesh closely. A compromise for improving accuracy is to combine multiple primitive shapes to create collision meshes that better match the object 

![Multiple primitives](https://i.stack.imgur.com/hqZVk.jpg)

# Breakdown of Collision Detection

## Detection
Detection is the first and most ubiquitous step of collision detection. This involves looking at each game object that moves and checking if their new position overlaps with anything else. There are multiple methods to detect objects intersecting, but AABB is a quick and easy to understand method to start with.

Axis Aligned Bounding Boxes require a cuboid bounding volume that is aligned with the axes of the game. Once these are in place, collision can be detected by simply checking each axis for overlap with another object's axes. The largest downside of AABB is that the bounding box has to be recalculated whenever its object rotates

```C++
public static boolean checkCollision(ObjectBox a, ObjectBox b){
{
   //check the X axis
   if(Math.abs(a.getX() - b.getX()) < a.getSizeX() + b.getSizeX())
   {
      //check the Y axis
      if(Math.abs(a.getY() - b.getY()) < a.getSizeY() + b.getSizeY())
      {
          //check the Z axis
          if(Math.abs(a.getZ() - b.getZ()) < a.getSizeZ() + b.getSizeZ())
          {
             return true;
          }
      }
   }

   return false;
} 
```
[Source](https://gamedev.stackexchange.com/questions/60505/how-to-check-for-cube-collisions)  
Note: The above codes assumes positions are in the center of the cubes and that getSize returns half the size of the object (just divide by 2 otherwise).  


 
## Resolution
In the resolution stage, the effects of the collision are applied to the relevant objects. At a basic level, simply halting the object's movement can provide a rudimentary form of collision. More advanced forms will move the object slightly - in the opposite direction to its movement prior to collision - to ensure that it does not appear to clip into the object it collides with.

![Object clipping during collision](https://drewjewel.files.wordpress.com/2015/03/collisionnocollision3.png)

However, more advanced effects can be simulated, such as objects sliding along a wall or bouncing off, although these require more complex calculations. For more advanced collision systems, the collision events should also record information such as the position of the collision, the speed at which the objects collided, etc. This data can then be used to create more realistic physics simulations.

# Links
[Collision Detection - Kasper Fauerby](http://www.peroxide.dk/papers/collision/collision.pdf)  
[2D Collision with OpenGL](https://learnopengl.com/In-Practice/2D-Game/Collisions/Collision-detection)  
[3D Collision with OpenGL](http://nehe.gamedev.net/tutorial/collision_detection/17005/)  
[AABB Creation](http://www.gamasutra.com/view/feature/131833/when_two_hearts_collide_.php)  
[AABB Implementation](https://gamedev.stackexchange.com/questions/60505/how-to-check-for-cube-collisions)    