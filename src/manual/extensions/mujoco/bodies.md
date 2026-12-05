# Bodies

---

A **body** turns an entity into something MuJoCo simulates. There are two: `MRigidBody`, which moves, and `MStaticBody`, which never does. A body owns the [colliders](colliders.md), [sites and sensors](sensors.md) on its own entity and on every descendant entity that has no body of its own, so a body made of several shapes is just a hierarchy.

## The Kinematic Tree

![Entity hierarchy and MuJoCo kinematic tree](images/mujoco_kinematic_tree.png)

MuJoCo simulates bodies in a **tree**: every body hangs from a parent body and moves relative to it through its joints, and the bodies at the top hang from the world. The extension reads that tree from the entity hierarchy:

* The parent of an `MRigidBody` is the **nearest ancestor entity with an `MRigidBody`**, or the world when there is none.
* How it moves relative to that parent is decided by the [joint components](joints.md) on its **own** entity: a hinge, a slider, a ball joint, or none at all.
* A body with no joint is **welded** to its parent, except at the top of the tree, where it gets a **free joint** instead: the six degrees of freedom of an object lying around.

So a box dropped on the floor is an `MRigidBody` with no joint, and a robot arm is a chain of entities, each with an `MRigidBody` and the `MHingeJoint` it turns on. Because the joints are part of the tree rather than constraints between free bodies, a MuJoCo arm never drifts apart at its joints, however stiff its servos or heavy its load.

## MRigidBody

```csharp
Entity crate = new Entity("crate")
    .AddComponent(new Transform3D { Position = new Vector3(0f, 1f, 0f) })
    .AddComponent(new MRigidBody { Mass = 5f })
    .AddComponent(new MBoxCollider { Size = new Vector3(0.4f, 0.3f, 0.3f) });
```

| Property | Default | Description |
| --- | --- | --- |
| **Mass** | 0 | The mass in kilograms. Zero computes it from the volume and `Density` of the colliders, together with the inertia. |
| **IsKinematic** | false | Code moves the body rather than the simulation. See [Kinematic bodies](#kinematic-bodies). |
| **GravityCompensation** | 0 | The fraction of the body's weight that is cancelled, from 0 to 1. Robot links usually set 1, so the servos only track positions instead of also holding the arm up. |

### Reading the simulated state

| Property | Description |
| --- | --- |
| **Position**, **Orientation** | The simulated world pose of the body frame. |
| **CenterOfMass** | The world position of the center of mass. |
| **ActualMass** | The mass the compiled model gives the body, computed or set. |
| **LinearVelocity**, **AngularVelocity** | The world velocity of the body. Both can be set on a free body. |

The `Transform3D` of the entity is updated from the simulation once per frame, so most code just reads the transform. The properties above read the simulation directly, which is what code that runs inside a step needs.

### Applying forces

Forces apply during the next step only, so a continuous force is applied again on every step, from `PhysicsStepStarting`:

```csharp
physics.PhysicsStepStarting += (sender, timestep) =>
{
    // A thruster under the body, pushing up at a point off its center.
    body.ApplyForceAtPosition(new Vector3(0f, 30f, 0f), body.Position + new Vector3(0.1f, 0f, 0f));
};
```

| Method | Description |
| --- | --- |
| **ApplyForce(force)** | A force at the center of mass, in newtons. |
| **ApplyForceAtPosition(force, position)** | A force at a world point, which also applies the torque of its offset from the center of mass. |
| **ApplyTorque(torque)** | A torque, in newton-meters. |

## Kinematic Bodies

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/kinematic_body.mp4" type="video/mp4">
</video>

A kinematic body is moved by code, through its entity's transform, and pushes whatever it touches as if its mass were infinite. It is a MuJoCo **mocap body**: the pose of the entity is written into the simulation before every step, without compiling anything.

```csharp
Entity paddle = new Entity("paddle")
    .AddComponent(new Transform3D())
    .AddComponent(new MRigidBody { IsKinematic = true })
    .AddComponent(new MBoxCollider { Size = new Vector3(0.2f, 0.4f, 1.6f) });

physics.PhysicsStepStarting += (sender, timestep) =>
{
    float t = (float)physics.Time;
    paddle.FindComponent<Transform3D>().Position = new Vector3(-1.4f + (1.3f * (1f - MathF.Cos(t * 0.9f))), 0.2f, 0f);
};
```

A kinematic body has to be at the top of the tree; one placed under another rigid body is moved to the world and a warning is traced. Joined to a simulated body with an [`MWeldConstraint`](constraints.md#mweldconstraint), it becomes the classic MuJoCo teleoperation target: the welded body follows the kinematic one, but it is still stopped by contacts and limits on the way.

## MStaticBody

A static body never moves: the floor, a table, the walls of a bin. Its colliders become geoms of MuJoCo's world body, placed where their entities are, and they cost nothing to simulate.

```csharp
Entity table = new Entity("table")
    .AddComponent(new Transform3D { Position = new Vector3(0.6f, 0.2f, 0f) })
    .AddComponent(new MStaticBody())
    .AddComponent(new MBoxCollider { Size = new Vector3(0.45f, 0.4f, 0.9f) });
```

> [!NOTE]
> Moving a static body's entity compiles the model again, which is fine for a table moved once in a while and wasteful for anything moved every frame. Something code moves continuously is a [kinematic body](#kinematic-bodies).

## Compound Bodies

A body collects the colliders on its own entity and on its descendants until it reaches another body. A table built from a top and four legs is one static body with five child entities, each with a box collider; an arm link is one rigid body whose children carry the shapes of the link.

```csharp
Entity link = new Entity("upperArm")
    .AddComponent(new Transform3D { LocalPosition = new Vector3(0f, 0.15f, 0f) })
    .AddComponent(new MRigidBody { GravityCompensation = 1f })
    .AddComponent(new MHingeJoint { Axis = Vector3.UnitZ });

link.AddChild(new Entity("shoulderShape")
    .AddComponent(new Transform3D())
    .AddComponent(new MSphereCollider { Radius = 0.075f }));

link.AddChild(new Entity("beam")
    .AddComponent(new Transform3D { LocalPosition = new Vector3(0f, 0.225f, 0f) })
    .AddComponent(new MBoxCollider { Size = new Vector3(0.08f, 0.38f, 0.08f) }));
```
