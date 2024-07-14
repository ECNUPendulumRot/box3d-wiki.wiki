In this section, we will explain step by step how to create a simple simulation scene.
# Create a World
In Box3D, simulation begins with creating the world. We first need to create a bWorld object as the stage for the simulation. b3World provides functions such as memory management, object creation, and simulation.

The process of creating a b3World object is very simple. You can create a b3World object by only setting gravity.

```
b3Vec3r gravity(0.0f, 0.0f, -10.0f);

b3World world(gravity);
```