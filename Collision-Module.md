The Collision module contains shapes and functions that operate on them. The module also contains a dynamic tree and broad-phase to acceleration collision processing of large systems.

# Shapes
Shapes describe collision geometry and may be used independently of physics simulation. At a minimum, you should understand how to create shapes that can be later attached to rigid bodies.

Box3D shapes implement the b3Shape base class. The base class defines functions to:
* Compute the shape's AABB.
* Compute the mass properties of the shape.
In addition, each shape has a type member and a radius. The radius even applies to polygons, as discussed below.

The Shape self should not be moved, the shape should be attached to the body using a Fixture, so the shape will follow the body.

## Sphere Shapes
Sphere shapes have radius. Spheres are solid. You cannot make a hollow sphere using the sphere shape.
```
b3SphereShape sphere;
sphere.set_as_sphere(1.f);
```

## Box Shapes

## Plane Shapes

# Pairwise Functions

## Overlap

## Contact Manifolds

# Dynamic Tree

# Broad-phase