# Joints

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/joints.mp4" type="video/mp4">
</video>

A **joint** says how an [`MRigidBody`](bodies.md) moves relative to its parent body: the nearest ancestor entity with a rigid body, or the world. In the video, from left to right: a hinge pendulum, a slider pulled back by its spring, and a chain of three ball joints.

A joint lives on the entity of the **child** body and is expressed in the frame of that entity: its anchor is a point of the entity and its axis a direction of it. Unlike Jolt's constraints, a MuJoCo joint is not something the solver enforces between two free bodies: it is how the child body is parameterized, so it cannot come apart.

| Component | Degrees of freedom | Typical use |
| --- | --- | --- |
| **MHingeJoint** | 1: turns around `Axis`. | Robot arm and leg joints, wheels, doors. |
| **MSliderJoint** | 1: slides along `Axis`. | Gantries, linear stages, the fingers of a parallel gripper. |
| **MBallJoint** | 3: turns freely around `Anchor`, optionally inside a cone. | Shoulders, hips, rope links. |
| **MFixedJoint** | 0: welded to the parent. | The base of a robot bolted to the floor. |
| *none* | 6 at the top of the tree, 0 below it. | Objects lying around; parts welded to their parent body. |

Several joints on the same entity combine: a hinge about X and a hinge about Z on one body make a two axis gimbal, and two sliders and a hinge make a planar base.

## Common Properties

| Property | Default | Description |
| --- | --- | --- |
| **Anchor** | 0,0,0 | The point the joint turns or slides around, in the local space of the entity. |
| **Damping** | 0 | Viscous damping: a force or torque opposing the joint velocity, per unit of it. |
| **Stiffness** | 0 | The stiffness of a spring pulling the joint towards `SpringReference`. |
| **SpringReference** | 0 | The joint position the spring rests at. |
| **Armature** | 0 | Inertia added to the joint: the reflected inertia of a geared motor's rotor. It is what keeps a stiff servo on a light link stable. |
| **FrictionLoss** | 0 | Dry friction: the force or torque needed to start the joint moving. |
| **LimitSolverReference** | 0.02, 1 | MuJoCo's `solref` of the limit: time constant and damping ratio. Smaller is harder. |
| **PositionAddress**, **VelocityAddress** | *read-only* | Where the joint's coordinates are in MuJoCo's `qpos` and `qvel` arrays, for the [native API](native_api.md). |

## MHingeJoint and MSliderJoint

Both are **scalar** joints: one coordinate, an angle in radians for a hinge or a distance in meters for a slider.

| Property | Default | Description |
| --- | --- | --- |
| **Axis** | 0,1,0 | The axis, in the local space of the entity. |
| **IsLimited** | false | Keeps the position inside `Range`. |
| **Range** | 0,0 | The lowest and highest position. |
| **Position** | *simulated* | The joint position. Setting it moves the joint at once, without simulating the way there. |
| **Velocity** | *simulated* | The joint velocity. |

```csharp
// A pendulum hung from the world at its entity's position, swinging about Z.
Entity pendulum = new Entity("pendulum")
    .AddComponent(new Transform3D { Position = new Vector3(0f, 1.9f, 0f) })
    .AddComponent(new MRigidBody())
    .AddComponent(new MHingeJoint { Axis = Vector3.UnitZ, Damping = 0.02f })
    .AddComponent(new MCapsuleCollider { Radius = 0.04f, Height = 0.8f, Offset = new Vector3(0f, -0.4f, 0f) })
    .AddComponent(new MSphereCollider { Radius = 0.12f, Offset = new Vector3(0f, -0.8f, 0f) });

// A carriage on a vertical rail, held by a spring and stopped at both ends.
Entity carriage = new Entity("carriage")
    .AddComponent(new Transform3D { Position = new Vector3(0f, 1.6f, 0f) })
    .AddComponent(new MRigidBody())
    .AddComponent(new MSliderJoint
    {
        Axis = Vector3.UnitY,
        Stiffness = 60f,
        SpringReference = -0.4f,
        Damping = 0.3f,
        IsLimited = true,
        Range = new Vector2(-0.95f, 0.15f),
    })
    .AddComponent(new MBoxCollider { Size = new Vector3(0.24f, 0.18f, 0.12f) });
```

The rest position of a joint, where its `Position` is zero, is the pose its entity has when the model is first compiled. A hinge on an entity rotated 30 degrees in the scene starts at zero, not at 30 degrees.

## MBallJoint

| Property | Default | Description |
| --- | --- | --- |
| **MaxAngle** | 0 | The largest angle, in radians, the body may turn away from its rest orientation. Zero leaves it free. |
| **Rotation** | *simulated* | The rotation of the joint relative to its rest orientation. |
| **AngularVelocity** | *simulated* | The angular velocity of the joint, in the frame of the body. |

```csharp
// A chain of three capsules, each one a ball joint below the previous.
Entity parent = null;
for (int i = 0; i < 3; i++)
{
    Entity link = new Entity("link" + i)
        .AddComponent(new Transform3D { LocalPosition = i == 0 ? anchor : new Vector3(0f, -0.36f, 0f) })
        .AddComponent(new MRigidBody())
        .AddComponent(new MBallJoint { Damping = 0.01f })
        .AddComponent(new MCapsuleCollider { Radius = 0.045f, Height = 0.36f, Offset = new Vector3(0f, -0.18f, 0f) });

    if (parent == null)
    {
        this.Managers.EntityManager.Add(link);
    }
    else
    {
        parent.AddChild(link);
    }

    parent = link;
}
```

## MFixedJoint

Welds the body to its parent body, or to the world when it has none. MuJoCo merges a welded body into its parent for the dynamics, so it costs nothing at run time. The base of a robot arm that stands on the floor carries one, so it does not fall over.

> [!TIP]
> A body with no joint below the top of the tree is already welded to its parent. `MFixedJoint` matters at the **top** of the tree, where a body with no joint would otherwise be free. A connection that has to be made or broken while the simulation runs is an [`MWeldConstraint`](constraints.md) instead.

## Joints and Robots

A joint by itself only lets a body move. To drive it, add an [actuator](actuators.md) on the same entity; to measure it, a [`JointPosition` or `JointVelocity` sensor](sensors.md).
