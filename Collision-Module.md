The Collision module contains shapes and functions that operate on them. The module also contains a dynamic tree and broad-phase to acceleration collision processing of large systems.

# Shapes
Shape describes the collision shape of an object, and it does not move by itself. It needs to be attached to the Body with the help of Fxiture and its spatial position is transformed through the Body's transform.

Box3D shapes implement the b3Shape base class. The base class defines functions to:
* Compute the shape's AABB.
* Compute the mass properties of the shape.
In addition, each shape has a type member and a radius. This is used during collision detection.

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

# Broad-phase

When there are N shapes in the world, collision detection requires checking N*N/2 pairs. The time complexity is O(n^2), so in the physics engine, the collision detection phase is divided into two phases, broad-phase and narrow-phase. In the broad-phase, shapes are organized through a dynamic tree, so the event complexity can be reduced to O(logN). This will greatly reduce the number of collision pairs entering the narrow-phase.

Broad-phase is managed by b3World, so it does not interact directly with the user.

# Dynamic Tree
The dynamic tree in box3d organizes all the shapes in the world. In order to quickly filter out collision pairs that collide, only the axis-aligned bounding boxes(AABBs) of each shape are used without paying attention to the specific shape.

The dynamic tree is a hierarchical AABB tree. Each internal node in the tree has two children. A leaf node is a single user AABB. The tree uses rotations to keep the tree balanced, even in the case of degenerate input.

A region query uses the tree to find all leaf AABBs that overlap a query AABB. This is faster than a brute force approach because many shapes can be skipped.

# Pairwise Functions
The Collision module contains functions that take a pair of shapes and compute some results. These include:
* Overlap
* Contact manifolds

## Overlap

Use broad-phase and dynamic tree to detect whether two shapes overlap.
```
int32 proxy_id_a = fixture_a->m_proxies[index_a].m_proxy_id;
int32 proxy_id_b = fixture_b->m_proxies[index_b].m_proxy_id;
bool overlap = m_broad_phase.test_overlap(proxy_id_a, proxy_id_b);
```
When we create a fixture, it is automatically registered and gets its proxy id, so there is no need for users to set these things.

## Contact Manifolds

Box3d has functions to compute contact points for overlapping shapes. There are at most four collision points. These points share the same normal vector.

The b3Manifold structure holds a normal vector and contact points. All of points are in the local coordinates. And every point stores the normal and two tangential impulses.

If you want to use contact points in world coordinates, Box3d provides b3WorldManifold to transform b3Manifold to world coordinates.



