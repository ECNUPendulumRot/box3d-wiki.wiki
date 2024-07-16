The Dynamics module is the module we need to deal with frequently because all the dynamics parts of the engine are included in it. It contains bodies, fixtures, contacts and world.
# Bodies
Bodies are the main actors in our simulation "show", representing movement through speed and position. Bodies can also be acted upon by forces, torques, and impulses. Depending on whether they are affected by forces, we divide bodies into two types: static and dynamic. Here are the definitions of these two types.
## BodyType
### b3_static_body
Static bodies always maintain their original motion state in the simulation and are considered to have infinite mass, so we generally set bodies such as the ground or walls as static types. If users have special scene requirements, they can also set a non-zero speed for static bodies, which will cause the static bodies to move, but the movement of static bodies will not be affected by other bodies. Static bodies will not collide with each other.
### b3_dynamic_body
Dynamic bodies are the most common type of bodies in the scene and can collide with all types of bodies. Dynamic bodies have finite mass and will change their motion state due to forces and collisions. Users can also set their initial velocities.
## Body Definition

## Position and Angle
## Create Bodies
## State Information
# Fixtures
# Contacts
# World