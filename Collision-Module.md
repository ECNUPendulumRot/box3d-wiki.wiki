The Collision module contains shapes and functions that operate on them. The module also contains a dynamic tree and broad-phase to acceleration collision processing of large systems.

# Shapes
Shapes describe collision geometry and may be used independently of physics simulation. At a minimum, you should understand how to create shapes that can be later attached to rigid bodies.

Box3D shapes implement the b3Shape base class. The base class defines functions to:
* Compute the shape's AABB.
* Compute the mass properties of the shape.
In addition, each shape has a type member and a radius.

The Shape self should not be moved, the shape should be attached to the body using a Fixture, so the shape will follow the body.

## Sphere Shapes
Sphere shapes have centroid(default is (0, 0, 0)) and radius. Spheres are solid. You cannot make a hollow sphere using the sphere shape.
```
b3SphereShape sphere;
sphere.set_as_sphere(1.f);
```
## Box Shapes
The box shape also has a center of mass (default is (0, 0, 0)) and a radius. It also includes vertices, as well as the indices of the edges and faces, the direction of the face normals, etc. Although this information is somewhat redundant, it is more convenient when solving collision points later.
```
b3CubeShape cube;
cube.set_as_box(1.f, 1.f, 1.f);
```
The above code creates a cube with a side length of 2.

## Plane Shapes

Plane shape defines a 2D plane, so it contains 4 vertices and half length and width.
```
b3PlaneShape plane;
plane.set_as_plane(10.f, 10.f);
```
The above code creates a 10x10 plane. Its normal is in the z-axis direction. If you need to adjust its direction, you need to set a transform on its body.

# Dynamic Tree
The b3DynamicTree class is used by Box3D to organize large numbers of shapes efficiently. The class does not know about shapes. Instead it operates on axis-aligned bounding boxes(AABBs).

The dynamic tree is a hierarchical AABB tree. Each internal node in the tree has two children. A leaf node is a single user AABB. The tree uses rotations to keep the tree balanced, even in the case of degenerate input.

A region query uses the tree to find all leaf AABBs that overlap a query AABB. This is faster than a brute force approach because many shapes can be skipped.

# Broad-phase

Collision processing in a physics step can be divided into narrow-phase and broad-phase. In the narrow-phase we compute contact points between pairs of shapes. Imagine we have N shapes. Using brute force, we would need to perform the narrow-phase for N*N/2 pairs.

The b3BroadPhase class reduces this load by using a dynamic tree for pair management. This greatly reduces the number of narrow-phase calls.

Normally you do not interact with the broad-phase directly. Instead, Box3D creates and manages a broad-phase internally. Also, b3BoradPhase is designed with Box3D's simulation loop in mind, so it is likely not suited for other use cases.

# Pairwise Functions
The Collision module contains functions that take a pair of shapes and compute some results. These include:
* Overlap
* Contact manifolds

## Overlap

## Contact Manifolds



