# Constraints

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/constraints.mp4" type="video/mp4">
</video>

An **equality constraint** ties the body on its entity to another body, or to the world. Unlike a [joint](joints.md), which is part of the kinematic tree, a constraint is enforced by the solver, which lets it do two things a joint cannot: **close a loop**, such as a four-bar linkage or a parallel gripper, and be **switched on and off** while the simulation runs, which is how a suction cup or a magnet picks things up.

In the video: a box hung from the world by one corner with an `MConnectConstraint`, a chain of capsules linked by connect constraints, and a box held in mid air by an `MWeldConstraint` that is released after two seconds.

## Common Properties

| Property | Default | Description |
| --- | --- | --- |
| **ConnectedEntity** | *null* | The entity whose body this one is tied to. Null ties it to the world. |
| **IsActive** | true | Whether the constraint is enforced. It can be switched at any time without compiling the model again. |
| **SolverReference** | 0.02, 1 | MuJoCo's `solref`: time constant and damping ratio. A smaller time constant holds harder. |

Both entities need an `MRigidBody`; a constraint without one is left out with a warning.

## MConnectConstraint

Pins a point of the body to the connected body, or to the world, and leaves the rotation free: a ball joint that can close a loop.

| Property | Default | Description |
| --- | --- | --- |
| **Anchor** | 0,0,0 | The pinned point, in the local space of the entity. |

```csharp
// A chain: every link pinned at its top end to the previous one, the first one to the world.
Entity previous = null;
for (int i = 0; i < 4; i++)
{
    Entity link = new Entity("chain" + i)
        .AddComponent(new Transform3D
        {
            Position = new Vector3(0.3f + (0.3f * i), 1.8f, 0f),
            Orientation = Quaternion.CreateFromAxisAngle(Vector3.UnitZ, MathHelper.PiOver2),
        })
        .AddComponent(new MRigidBody())
        .AddComponent(new MCapsuleCollider { Radius = 0.04f, Height = 0.3f, ContactType = 2 })
        .AddComponent(new MConnectConstraint { Anchor = new Vector3(0f, 0.15f, 0f), ConnectedEntity = previous });

    this.Managers.EntityManager.Add(link);
    previous = link;
}
```

## MWeldConstraint

Holds the body at a fixed pose relative to the connected body, or to the world. The pose it holds is the one the two bodies have when the model is compiled, or when `Engage` is called.

| Method | Description |
| --- | --- |
| **Engage()** | Captures the current relative pose of the two bodies and starts holding it. |

Setting `IsActive` to false releases it.

### A suction gripper

Engaging a weld on whatever the gripper is touching is a suction cup. The [pick and place sample](samples.md) gives every object it may pick an inactive weld towards the cup, and engages the right one once a touch sensor in the cup feels the object:

```csharp
// When the scene is built: one inactive weld per object, towards the tool.
var weld = new MWeldConstraint
{
    ConnectedEntity = tool,
    IsActive = false,
    SolverReference = new Vector2(0.01f, 1f),
};
item.AddComponent(weld);

// While the simulation runs: grab, carry, let go.
weld.Engage();          // the object stays where it is relative to the cup
weld.IsActive = false;  // and drops when the suction is switched off
```

> [!TIP]
> Add every weld the scene will need when it is built, inactive. Adding a constraint later works, but it compiles the model again, while switching `IsActive` costs nothing.

### Teleoperation through a kinematic body

A weld from a simulated body to a [kinematic body](bodies.md#kinematic-bodies) makes the simulated body follow the kinematic one, as far as contacts and joint limits allow. This is how MuJoCo models are usually teleoperated: move a target, and the end effector chases it physically instead of teleporting.
