# Actuators

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/actuators.mp4" type="video/mp4">
</video>

An **`MActuator`** drives a joint the way a real motor does. Its input is `Control`, a single number whose meaning depends on the actuator `Type`. In the video, from left to right: a **position** servo tracking a sine wave, a **velocity** servo spinning at a constant speed, and a **motor** switching between a strong and a weak torque against gravity.

The actuator drives the joint on its own entity, or the one in its `Joint` property. It writes the same parameters as the MJCF shortcuts `<motor>`, `<position>`, `<velocity>`, `<intvelocity>` and `<damper>`, so a controller tuned against an MJCF model behaves the same against the components.

## Actuator Types

| Type | Control means | MJCF equivalent |
| --- | --- | --- |
| **Motor** | A force, or a torque on a hinge, scaled by `Gear`. | `<motor>` |
| **Position** *(default)* | A target position, tracked by a proportional-derivative servo. | `<position>` |
| **Velocity** | A target velocity, tracked by a proportional servo. | `<velocity>` |
| **IntegratedVelocity** | A target velocity integrated into a position target, so the joint holds where it stops. | `<intvelocity>` |
| **Damper** | A damping coefficient: the actuator opposes motion in proportion to the velocity and the control. | `<damper>` |

## Properties

| Property | Default | Description |
| --- | --- | --- |
| **Type** | `Position` | What `Control` means. |
| **Joint** | *null* | The joint to drive. Null drives the first joint on the same entity. |
| **Gear** | 1 | The gear ratio: the actuator force is multiplied by it before it reaches the joint. |
| **ProportionalGain** | 100 | `kp`, the stiffness of a position or integrated velocity servo. |
| **DerivativeGain** | 0 | `kv`: the damping of a position servo, the gain of a velocity servo, the coefficient of a damper. |
| **DampingRatio** | 1 | The damping of a position servo as a ratio, 1 being critically damped. MuJoCo turns it into a derivative gain from the inertia the joint moves, which makes it the convenient way to tune a servo. Zero uses `DerivativeGain` instead. |
| **TimeConstant** | 0 | A first order filter on the control of a position servo, in seconds. Zero applies the control at once. |
| **ControlRange** | *unclamped* | The range the control is clamped to. A range whose minimum is not below its maximum leaves it unclamped. |
| **ForceRange** | *unclamped* | The range the actuator force is clamped to: the torque limit of the motor. |
| **Control** | 0 | The control signal. It is kept across recompilations of the model. |
| **Force** | *read-only* | The force or torque the actuator produces this step, before the gear ratio. |

## A Position Servo

A position servo with a `ProportionalGain` and a `DampingRatio` is the standard model of a robot joint driven by a position controlled servo, which is what most robot arms and many legged robots are.

```csharp
Entity elbow = new Entity("elbow")
    .AddComponent(new Transform3D { LocalPosition = new Vector3(0f, 0.45f, 0f) })
    .AddComponent(new MRigidBody { GravityCompensation = 1f })
    .AddComponent(new MHingeJoint
    {
        Axis = Vector3.UnitZ,
        IsLimited = true,
        Range = new Vector2(-2.6f, 2.6f),
        Armature = 0.6f,
    })
    .AddComponent(new MActuator
    {
        Type = MActuatorType.Position,
        ProportionalGain = 600f,
        DampingRatio = 1f,
        ForceRange = new Vector2(-150f, 150f),
    });
```

Then the controller writes the target angle, in radians, on every physics step:

```csharp
physics.PhysicsStepStarting += (sender, timestep) =>
{
    actuator.Control = 1.2f * MathF.Sin((float)physics.Time * 1.6f);
};
```

> [!TIP]
> Stiff servos on light links are where explicit integrators blow up. The manager defaults to the `ImplicitFast` integrator for this reason; add some `Armature` to the joint, the reflected inertia of the motor, and gains of several hundred stay stable at a 2 ms step.

## A Velocity Servo

```csharp
var wheel = new MActuator
{
    Type = MActuatorType.Velocity,
    DerivativeGain = 5f,
    Control = 2.5f,          // radians per second
};
```

## A Torque Motor

A motor applies its control as a torque, so a controller computing torques, such as a policy trained to output them or an operational space controller, writes them directly:

```csharp
var motor = new MActuator
{
    Type = MActuatorType.Motor,
    Gear = 50f,                          // A 50:1 gearbox...
    ControlRange = new Vector2(-1f, 1f), // ...driven by a normalized command...
    ForceRange = new Vector2(-6f, 6f),   // ...and a motor that saturates at 6 N·m before the gear.
};
```

## Reading the Actuator Back

`Force` is what the actuator applies this step, after any clamping, which is how a controller sees that it has saturated. An [`ActuatorForce` sensor](sensors.md) reads the same value as part of the sensor data, with noise if the sensor adds it.

> [!NOTE]
> An actuator whose joint is not part of the simulation, because the joint's body is kinematic or not a rigid body, is left out of the model with a warning in the trace output.
