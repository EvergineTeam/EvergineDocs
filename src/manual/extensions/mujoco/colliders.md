# Colliders

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/colliders_drop.mp4" type="video/mp4">
</video>

A **collider** gives a body its shape. Each one is a MuJoCo **geom**: it collides, and unless the body sets its `Mass` directly, its volume and `Density` give the body its mass and inertia. A collider belongs to the nearest [body](bodies.md) on its entity or its ancestors, and sits where its entity sits relative to that body, scale included. A collider with no body above it is static.

Colliders draw nothing. The entity shows whatever mesh it carries, and keeping the mesh and the collider the same size is up to you.

## Shapes

| Component | Shape | Size properties |
| --- | --- | --- |
| **MBoxCollider** | A box. | `Size`: the full size, default 1,1,1. |
| **MSphereCollider** | A sphere. | `Radius`, default 0.5. A non-uniform scale uses its largest component. |
| **MCapsuleCollider** | A capsule along the local Y axis, like `CapsuleMesh`. | `Radius`, default 0.5; `Height`, default 2, **both caps included**. |
| **MCylinderCollider** | A cylinder along the local Y axis, like `CylinderMesh`. | `Radius`, default 0.5; `Height`, default 1. |
| **MEllipsoidCollider** | An ellipsoid: a cheap, smooth fit for fruit, eggs and rounded tools. | `Radii`, default 0.5,0.5,0.5. |
| **MPlaneCollider** | An infinite plane facing the local Y axis: the cheapest and most robust floor there is. Static bodies only. | `Size` only says how much of it MuJoCo tools draw. |
| **MMeshCollider** | The convex hull of a mesh. See [below](#mmeshcollider). | `MaxHullVertices`, default 64. |

Every collider has an `Offset`, which moves the shape away from the entity in its local space, so a body can carry several shapes without a child entity for each:

```csharp
Entity pendulum = new Entity("pendulum")
    .AddComponent(new Transform3D { Position = new Vector3(0f, 1.9f, 0f) })
    .AddComponent(new MRigidBody())
    .AddComponent(new MHingeJoint { Axis = Vector3.UnitZ })
    .AddComponent(new MCapsuleCollider { Radius = 0.04f, Height = 0.8f, Offset = new Vector3(0f, -0.4f, 0f) })
    .AddComponent(new MSphereCollider { Radius = 0.12f, Offset = new Vector3(0f, -0.8f, 0f) });
```

## Contact Properties

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/collider_friction.mp4" type="video/mp4">
</video>

Three boxes on the same ramp, with a sliding friction of 0.15, 0.3 and 0.6: the first two slide, the third holds. The contact settings are MuJoCo's own and mean exactly what they mean there.

| Property | Default | Description |
| --- | --- | --- |
| **Friction** | 1, 0.005, 0.0001 | Sliding, torsional and rolling friction coefficients. |
| **ContactDimension** | 3 | MuJoCo's `condim`: 1 is frictionless, 3 adds sliding friction, 4 adds torsional friction and 6 adds rolling friction. A fingertip that has to hold an object without it spinning wants 4. |
| **SolverReference** | 0.02, 1 | MuJoCo's `solref`: the time constant and damping ratio of the contact. A smaller time constant makes the contact stiffer; keep it above twice the `Timestep`. |
| **SolverImpedance** | 0.9, 0.95, 0.001 | The first three values of MuJoCo's `solimp`: the impedance at zero and at full penetration, and the penetration width between them. |
| **Margin** | 0 | Contacts are detected this far before the shapes touch. |
| **Gap** | 0 | The part of `Margin` that is detected but not enforced. |
| **Priority** | 0 | In a contact, the collider with the higher priority decides the contact settings. |
| **Density** | 1000 | Kilograms per cubic meter, for the mass of the body. |
| **Mass** | 0 | The mass of this shape in kilograms. Zero computes it from `Density`. |
| **DebugColor** | grey | The color of the shape in a saved MJCF file and in MuJoCo tools. |

When two colliders with the same priority touch, their settings are mixed: the friction as the manager's [`FrictionMixing`](physics_manager.md#contact-settings) says (the larger one by default), the solver settings as its `SolverMixing` says.

```csharp
// A rubber fingertip: high friction, torsional friction so the object does not spin, and
// a priority so its settings win against whatever it touches.
new MBoxCollider
{
    Size = new Vector3(0.02f, 0.04f, 0.02f),
    Friction = new Vector3(1.5f, 0.02f, 0.001f),
    ContactDimension = 4,
    Priority = 1,
};
```

## Collision Filtering

Two colliders collide when the `ContactType` bits of either share a bit with the `ContactAffinity` bits of the other. Both are 1 by default, so everything collides with everything.

| Property | Default | Description |
| --- | --- | --- |
| **ContactType** | 1 | MuJoCo's `contype` bitmask. |
| **ContactAffinity** | 1 | MuJoCo's `conaffinity` bitmask. |

The usual use is to keep the parts of a robot from colliding with each other while they still collide with the world:

```csharp
// Robot parts are type 2 and keep affinity 1. Against the world (type 1, affinity 1) the world's
// type meets the part's affinity, 1 & 1; between two parts, 2 & 1 is 0 both ways.
collider.ContactType = 2;
```

> [!NOTE]
> MuJoCo never collides a body with its own parent, except when the parent is welded to the world. A robot bolted to the floor therefore needs this filtering to keep its first link from colliding with its base.

Setting both to 0 makes a purely decorative shape that adds mass and inertia but never touches anything.

## MMeshCollider

`MMeshCollider` collides as the **convex hull** of a mesh, which MuJoCo computes itself; the mass and inertia come from the volume of that hull. The vertices come from the model of the `MeshComponent` on the same entity, or from code:

```csharp
// The hull of the model drawn on this entity.
entity.AddComponent(new MMeshCollider { MaxHullVertices = 32 });

// Or the hull of vertices handed over from code, in the local space of the entity.
var collider = new MMeshCollider();
collider.SetGeometry(vertices);
entity.AddComponent(collider);
```

Reading vertices from a model requires its buffers to stay on the CPU, which the collider arranges for the model it is attached to. Fewer hull vertices collide faster: `MaxHullVertices` of 0 keeps them all.

> [!TIP]
> A concave object, a mug or a crate, is not one mesh collider: its hull would fill the inside. Build it from several mesh colliders, one per convex part, or from primitives. The crate in the [pick and place sample](samples.md) is a floor and four walls of box colliders.
