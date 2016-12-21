# v1.1 (2016-12-21) #

Added:
  * Functions zb2GetLinearVelocity(), zb2GetAngularVelocity(), zb2SetCollisionSensor(), zb2GetNextCollidedBody().

# v1.0 (2016-10-27) #

Fixed:
  * ZGE external library - int checged to xptr for objects; can now be compiled also for 64bit. 
  * Android building.

Changed:
  * Updated to Box2D GitHub master.
  * Improved Testbed ZGE project.
  * Improved Code::Block project.

Added:
  * VS 2015 project.
  * Missing files to git repo.

# v0.92 (2014-09-15) #

Changed:
  * Updated to Box2D v2.3.1.
  * Windows library distribution optimized for speed.

# v0.91 (2014-01-02) #

Added:
  * Changing of shapes of existing bodies; circle radius and edge points.
  * Creation of joints with world coordinates.
  * Settings of collision filtering flags; function zb2SetBodyFilteringFlags().

Changed:
  * Simplified signature of zb2RayCast() function.
  * Each function checks previous initialization of world.
  * Updated ZGEBox2D Testbed application:
    * added scene 4 - raycasting test,
    * GUI changed; added buttons, and
    * works also on Android.

# v0.9 (2013-12-24) #

Initial version with basic functionality of:
  * setting and changing the world,
  * creating bodies
  * getting and setting body properties
  * creating joints
  * collision detection,
  * geometric queries and ray casting.