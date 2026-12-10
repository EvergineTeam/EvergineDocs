# Robots from MJCF

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/robot_mjcf.mp4" type="video/mp4">
</video>

**MJCF** is MuJoCo's native model format, and the one most robot models are published in: the [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) collects dozens of arms, hands, quadrupeds and humanoids, and robotics tools export to it. The **`MRobot`** component brings an MJCF model into the scene as it is: bodies, joints, actuators, sensors, tendons, equality constraints, defaults and keyframes come along exactly as authored, so the robot behaves in Evergine the way it does in MuJoCo.

The robot is attached to the MuJoCo world at the pose of its entity, and every name in it is prefixed, so several copies of the same model live side by side. It simulates together with everything else in the scene: an `MRobot` arm picks up boxes built from M components, and walks on their floor.

## Loading a Robot

```csharp
var robot = new MRobot { ModelPath = "Content/Robots/panda/scene.xml" };

this.Managers.EntityManager.Add(new Entity("panda")
    .AddComponent(new Transform3D { Position = new Vector3(0f, 0f, 0f) })
    .AddComponent(robot));
```

The model can also come from a string, which is convenient for small models written in code. This is the MJCF of the arm in the video above:

```xml
<mujoco model="arm">
  <compiler angle="degree"/>
  <default>
    <joint damping="2" armature="0.05"/>
    <position kp="120" dampratio="1"/>
  </default>
  <worldbody>
    <body name="base" pos="0 0 0.1">
      <geom type="cylinder" size="0.12 0.1"/>
      <body name="upper" pos="0 0 0.1">
        <joint name="yaw" axis="0 0 1"/>
        <geom type="cylinder" size="0.08 0.05"/>
        <body name="arm" pos="0 0 0.05">
          <joint name="shoulder" axis="0 1 0" range="-100 100"/>
          <geom type="capsule" fromto="0 0 0 0 0 0.5" size="0.05"/>
          <body name="fore" pos="0 0 0.5">
            <joint name="elbow" axis="0 1 0" range="-150 150"/>
            <geom type="capsule" fromto="0 0 0 0.45 0 0" size="0.04"/>
            <site name="tip" pos="0.45 0 0"/>
          </body>
        </body>
      </body>
    </body>
  </worldbody>
  <actuator>
    <position name="yaw" joint="yaw"/>
    <position name="shoulder" joint="shoulder"/>
    <position name="elbow" joint="elbow"/>
  </actuator>
</mujoco>
```

```csharp
var robot = new MRobot { ModelXml = armXml };   // the MJCF above, as a string
```

## Properties

| Property | Default | Description |
| --- | --- | --- |
| **ModelPath** | *null* | The MJCF file. Meshes and textures it references are looked up next to it. |
| **ModelXml** | *null* | The MJCF text. When set, it is used instead of `ModelPath`. |
| **IsZUp** | true | MJCF models are Z-up by convention, and the robot is turned to stand up in Evergine's Y-up world. Clear it for a model authored Y-up. |
| **CreateVisuals** | true | Draws the visible geoms and [flexes](soft_bodies.md) of the model with child entities the component creates and moves. Clear it to draw the robot with your own meshes, or not at all on a server. |
| **VisibleGroups** | 0b111 | The geom and flex groups drawn. MuJoCo draws groups 0, 1 and 2 by default, and models usually keep their collision geoms in group 3 for that reason. |
| **LoadError** | *read-only* | The MuJoCo error of the last attempt to load the model, or an empty string. A broken model is left out, and the rest of the scene keeps simulating. |
| **Prefix** | *read-only* | The prefix of every element of this robot in the compiled model. |

## Driving the Robot

A robot is driven by the names its MJCF file gives its actuators, joints, sensors and bodies, without the prefix:

```csharp
physics.PhysicsStepStarting += (sender, timestep) =>
{
    float t = (float)physics.Time;
    robot.SetControl("yaw", 0.9f * MathF.Sin(t * 0.7f));
    robot.SetControl("shoulder", 0.5f + (0.4f * MathF.Sin(t * 1.1f)));
    robot.SetControl("elbow", 0.2f + (0.7f * MathF.Sin(t * 1.7f)));
};
```

| Method | Description |
| --- | --- |
| **SetControl(actuator, value)**, **GetControl(actuator)** | The control of an actuator. A control set before the robot is compiled is applied as soon as it is. |
| **GetJointPosition(joint)**, **SetJointPosition(joint, value)** | The position of a hinge or slider. Setting it moves the joint without simulating the way there. |
| **GetJointVelocity(joint)** | The velocity of a hinge or slider. |
| **ReadSensor(sensor)** | The reading of a sensor, as a `ReadOnlySpan<double>` straight over MuJoCo's sensor data. |
| **GetBodyPosition(body)**, **GetBodyOrientation(body)** | The simulated world pose of a body. |
| **GetSitePosition(site)** | The simulated world position of a site. |
| **ResetToKeyframe(keyframe)** | Puts the joints and controls of the robot in the state a `<keyframe>` of its file stores. The rest of the world is left alone. |
| **GetJointId(joint)**, **GetActuatorId(actuator)** | The index of an element in the compiled model, for the [native API](native_api.md). |
| **JointNames**, **ActuatorNames**, **SensorNames**, **BodyNames** | What the model contains. |

```csharp
// The touch sensors on the feet of a quadruped, read without copying anything.
int feetDown = 0;
foreach (string leg in new[] { "fl", "fr", "hl", "hr" })
{
    if (robot.ReadSensor(leg + "_touch")[0] > 0)
    {
        feetDown++;
    }
}
```

## Robots Driven by a Policy

A policy trained in MuJoCo, with reinforcement learning or imitation, expects the exact model it was trained on, the same time step and the same sensor readings. Because `MRobot` loads the MJCF unchanged and MuJoCo computes the sensors, such a policy runs in Evergine as it did in training. The [Microduck sample](samples.md#microduck-walking-policy) does exactly that: it loads the robot's MJCF, feeds the IMU and joint readings into its ONNX walking policy on every control step, and writes the policy's output as servo targets.

```csharp
physics.PhysicsStepStarting += (sender, timestep) =>
{
    ReadOnlySpan<double> gyro = robot.ReadSensor("imu_ang_vel");
    // ...build the observation from the sensors and joint positions, run the policy...
    for (int i = 0; i < joints.Length; i++)
    {
        robot.SetControl(joints[i], action[i]);
    }
};
```

> [!TIP]
> When a robot behaves differently than in MuJoCo, check the manager's [`Timestep` and `Integrator`](physics_manager.md#simulation-settings) first: an MJCF file's `<option>` element is not applied, because the options belong to the scene, which can hold several robots. Copy the values the model was tuned with into the manager.

> [!NOTE]
> MuJoCo never collides a body with its parent unless the parent is welded to the world. Robots usually rely on that, plus `contype`/`conaffinity` in the file, to keep their own parts apart.
