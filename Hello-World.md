In this section, we will explain step by step how to create a simple simulation scene.
# Create a World
In Box3D, simulation begins with creating the world. We first need to create a b3World object as the stage for the simulation. b3World provides functions such as memory management, object creation, and simulation.

The process of creating a b3World object is very simple. You can create a b3World object by only setting gravity.

```
b3Vec3r gravity(0.0f, 0.0f, -10.0f);

b3World world(gravity);
```
Once we have created the world, we can add various bodies to it.
# Creating a Ground Body
First, we will create a static object to serve as the ground for the world.

Bodies are built using the following steps:

1. Define a body with position, damping, etc.
2. Use the world object to create the body.
3. Define fixtures with a shape, friction, density, etc.
4. Create fixtures on the body.

According to step 1, we need to define a body definition of the ground body. In this definition, we define the initial position and rotation of the ground body and set its type to a static object, to ensure that the ground will not move when interacting with other objects.
```
b3BodyDef body_def;
body_def.set_init_pose(b3Vec3r(0.0f, 0.0f, 0.0f),b3Vec3r(0.0f, 0.0f, 0.0f));
body_def.m_type = b3BodyType::b3_static_body;
```
For step 2, We need to create corresponding objects in this world through body definition.
```
b3Body* ground = world.create_body(body_def);
```
For step 3, we create the shape of the ground. The most common and simplest ground shape is a plane, so we create a plane shape. To create a plane, we need to provide length and width in meters.
```
b3PlaneShape plane_shape;
plane_shape.set_as_plane(100, 100);
```
Finally, in step 4, we create the shape fixture and and attach it to the ground body. Just as body definition is required before creating a body, adding a fixture also requires fixture definition first. In the fixture definition, we can set the body's shape, friction, restitution coefficient and other properties.
```
b3FixtureDef fixture_def;
fixture_def.m_shape = &plane_shape;
fixture_def.m_density = 0.0f;
```