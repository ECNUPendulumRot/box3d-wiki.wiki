The Dynamics module is the module we need to deal with frequently because all the dynamics parts of the engine are included in it. It contains bodies, fixtures, contacts and world.
# Bodies
Bodies are the main actors in our simulation "show", representing movement through speed and position. Bodies can also be acted upon by forces, torques, and impulses. We will introduce some important concepts around the creation and use of body.

## Body Definition
Before creating an body, you need to create a body definition. The creation of the body will initialize the body's properties according to the settings in the definition. Body definition is reusable, which means that multiple bodies can be created based on the same definition. This helps us batch generate a large number of bodies in a loop.

We will introduce some of the more important parts of the body definition.
## BodyType
Depending on whether they are affected by forces, we divide bodies into two types: static and dynamic. Here is the way of how to set the body type:
```
b3BodyDef body_def;
body_def.m_type = b3BodyType::b3_dynamic_body;
```
And here are the definitions of these two types:
### b3_static_body
Static bodies always maintain their original motion state in the simulation and are considered to have infinite mass, so we generally set bodies such as the ground or walls as static types. If users have special scene requirements, they can also set a non-zero speed for static bodies, which will cause the static bodies to move, but the movement of static bodies will not be affected by other bodies. Static bodies will not collide with each other.
### b3_dynamic_body
Dynamic bodies are the most common type of bodies in the scene and can collide with all types of bodies. Dynamic bodies have finite mass and will change their motion state due to forces and collisions. Users can also set their initial velocities.
## Position and Angle
When we define an object, we can set its initial position and angle. Position refers to the position of the object in the world coordinate system. You can imagine that the object itself maintains a local coordinate system, and the position of its origin is set by this method. The angle is similar, indicating the angle transformation of the object's local coordinate system relative to the world coordinate system. In Box3D, the angle of an object is represented by a quaternion.
## Create Bodies
## State Information
# Fixtures
# Contacts
# World