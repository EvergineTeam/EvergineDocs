# Sensors and Sites

---

An **`MSensor`** reads a quantity out of the simulation every step, the way a real sensor on a robot does: joint encoders, force/torque cells, fingertip touch, the accelerometer and gyroscope of an IMU, a range finder. MuJoCo computes the reading as part of the step, with the noise and the cutoff the sensor asks for, so what a controller reads here is what a policy trained in MuJoCo would read.

An **`MSite`** is a named frame on a body, with no mass and no collision: a tool center point, a camera mount, a target to measure at.

## MSensor

| Property | Default | Description |
| --- | --- | --- |
| **Type** | `JointPosition` | What the sensor measures. See the table below. |
| **ZoneRadius** | 0.02 | The radius of the sphere a `Touch` sensor covers. |
| **Noise** | 0 | The standard deviation of the Gaussian noise MuJoCo adds to the reading. |
| **Cutoff** | 0 | The absolute value the reading is clamped to. Zero leaves it unclamped. |
| **Value** | *read-only* | The first value of the reading: the whole reading of a scalar sensor. |
| **Vector** | *read-only* | The reading of a three dimensional sensor. |
| **Orientation** | *read-only* | The reading of a `FrameOrientation` sensor. |
| **Dimension**, **Address** | *read-only* | How many values the sensor produces and where they start in MuJoCo's `sensordata`. |

### Sensor types

| Type | Values | Measures |
| --- | --- | --- |
| **JointPosition** | 1 | The position of the hinge or slider on the same entity: the encoder. |
| **JointVelocity** | 1 | The velocity of that joint. |
| **ActuatorForce** | 1 | The force of the actuator on the same entity. |
| **Touch** | 1 | The total normal force of the contacts inside a sphere of `ZoneRadius` around the entity: a fingertip pressure sensor. |
| **Force**, **Torque** | 3 | The force or torque between the body and its parent, at the entity, in its frame: a force/torque cell in a wrist. |
| **Accelerometer** | 3 | The linear acceleration at the entity, gravity included, in its frame. |
| **Gyro** | 3 | The angular velocity at the entity, in its frame. |
| **Velocimeter** | 3 | The linear velocity at the entity, in its frame. |
| **Rangefinder** | 1 | The distance to the nearest surface along the entity's forward axis, or -1 when nothing is hit. |
| **FramePosition**, **FrameOrientation** | 3, 4 | The world position or orientation of the entity. |
| **FrameLinearVelocity**, **FrameAngularVelocity** | 3 | The world velocity of the entity. |
| **SubtreeCenterOfMass** | 3 | The center of mass of the body and everything below it: what a balance controller watches. |

Joint and actuator sensors read the joint or the actuator on their own entity. Every other sensor measures at its entity, on the body the entity belongs to, and places a MuJoCo site there for it.

### An IMU

```csharp
// An inertial measurement unit at the center of the trunk.
Entity imu = new Entity("imu")
    .AddComponent(new Transform3D())
    .AddComponent(new MSensor { Type = MSensorType.Accelerometer, Noise = 0.02f })
    .AddComponent(new MSensor { Type = MSensorType.Gyro, Noise = 0.005f });

trunk.AddChild(imu);
```

Several sensors can live on the same entity. Read them after each step:

```csharp
MSensor[] sensors = imu.FindComponents<MSensor>().ToArray();

physics.PhysicsStepCompleted += (sender, timestep) =>
{
    Vector3 acceleration = sensors[0].Vector;   // m/s², about 9.81 up when the trunk is at rest
    Vector3 angularVelocity = sensors[1].Vector; // rad/s
};
```

### A suction cup that knows it is touching

```csharp
cup.AddChild(new Entity("tcp")
    .AddComponent(new Transform3D { LocalPosition = new Vector3(0f, 0.021f, 0f) })
    .AddComponent(new MSite())
    .AddComponent(new MSensor { Type = MSensorType.Touch, ZoneRadius = 0.035f }));

// In the controller: grab once the cup presses on something.
if (touch.Value > 0.5f)
{
    weld.Engage();
}
```

> [!NOTE]
> A joint sensor whose joint is not simulated, an actuator sensor whose actuator is not, and a subtree sensor outside a rigid body are left out of the model with a warning in the trace output.

## MSite

| Property | Default | Description |
| --- | --- | --- |
| **Radius** | 0.01 | The size MuJoCo tools draw the site at. It has no physical effect. |
| **WorldPosition** | *simulated* | The world position of the site. |
| **WorldOrientation** | *simulated* | The world orientation of the site. |

A site is what kinematics are computed for. [`GetSiteJacobian`](queries.md#jacobians) returns the matrix that maps joint velocities to the velocity of a site, the building block of inverse kinematics: the arm of the [pick and place sample](samples.md) steers its suction cup site with it.

```csharp
MSite tcp = tool.FindComponent<MSite>();
Vector3 error = target - tcp.WorldPosition;
```
