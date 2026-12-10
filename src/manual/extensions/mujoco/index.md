# MuJoCo

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/sample_microduck.mp4" type="video/mp4">
</video>

**Evergine.MuJoCo** simulates a scene with **[MuJoCo](https://mujoco.org) 4.1**, the physics engine robotics and physical AI research is built on. It is an alternative to the built-in [Jolt physics](../../physics/index.md), aimed at articulated mechanisms: robot arms, grippers, legged robots, and the policies and controllers that drive them.

The extension is a set of components whose names start with **M** (`MRigidBody`, `MHingeJoint`, `MActuator`, `MSensor`...), a `MujocoPhysicsManager` that compiles them into a MuJoCo model, and an `MRobot` component that loads robots written in MJCF, MuJoCo's own format, unchanged.

## When to use MuJoCo

Jolt and MuJoCo solve different problems. Jolt is a game physics engine: thousands of bodies, characters, vehicles, ragdolls and soft bodies at a fixed frame rate. MuJoCo is a robotics simulator: it simulates articulated bodies in **generalized coordinates**, so a joint is exact by construction rather than a constraint the solver has to keep satisfied, and it models the actuators, sensors and contacts that a real robot has.

| You want | Use |
| --- | --- |
| A game, a configurator, an interactive scene with props that fall and collide. | [Jolt physics](../../physics/index.md) |
| Characters, vehicles, ragdolls, cloth, buoyancy. | [Jolt physics](../../physics/index.md) |
| A robot arm that tracks joint targets, a gripper that holds what it picks. | **MuJoCo** |
| A legged robot driven by a policy trained in MuJoCo, behaving the way it did in training. | **MuJoCo** |
| A robot model from [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) or exported from a robotics tool. | **MuJoCo** |
| Jacobians, inverse dynamics, finite difference derivatives, a deterministic state you can save and replay. | **MuJoCo** |

A scene uses one or the other. `UseMujocoPhysics` replaces the Jolt `PhysicsManager` of the scene, and the Jolt components (`RigidBody`, `BoxCollider`, `HingeConstraint`...) do nothing in a MuJoCo scene, nor the M components in a Jolt one.

## How it works

![From components to a compiled MuJoCo model](images/mujoco_pipeline.png)

The components only describe the model. When the scene starts, or when a component is added, removed or changed, the manager writes them into a MuJoCo spec (`mjSpec`), compiles it into a model (`mjModel`) and its state (`mjData`), and from then on steps it at a fixed time step. Every frame the simulated poses are written back into the `Transform3D` of the entities, so meshes, cameras and children follow the simulation.

Recompiling keeps the simulation going: joint positions and velocities, actuator controls and constraint states are carried over by element name, so adding an object while a robot is moving does not reset the robot.

## Key concepts

| Concept | What it is |
| --- | --- |
| **Manager** | The [`MujocoPhysicsManager`](physics_manager.md) of the scene: time step, gravity, integrator, solver, the frame loop and every query. |
| **Body** | An [`MRigidBody`](bodies.md) moves; an [`MStaticBody`](bodies.md#mstaticbody) never does. The entity hierarchy becomes MuJoCo's kinematic tree. |
| **Collider** | A [collider](colliders.md) is a MuJoCo geom: box, sphere, capsule, cylinder, ellipsoid, plane or convex mesh, with MuJoCo's contact parameters. |
| **Joint** | A [joint](joints.md) says how a body moves relative to its parent body: hinge, slider, ball, or fixed. A body with no joint at the top of the tree is free. |
| **Actuator** | An [`MActuator`](actuators.md) drives a joint: a motor, a position servo, a velocity servo or a damper. |
| **Sensor and site** | An [`MSensor`](sensors.md) reads the simulation the way a real sensor would; an [`MSite`](sensors.md#msite) is a frame to measure at. |
| **Constraint** | An [equality constraint](constraints.md) welds or pins two bodies, can close a loop, and can be switched on and off. |
| **Robot** | An [`MRobot`](robots.md) brings in a whole robot from an MJCF file. |
| **Soft body** | A [flex](soft_bodies.md) is a rope, a cloth or a soft solid, authored in MJCF and loaded with an `MRobot`. |

## In this section

* [Getting Started](getting_started.md)
* [Physics Manager](physics_manager.md)
* [Bodies](bodies.md)
* [Colliders](colliders.md)
* [Joints](joints.md)
* [Actuators](actuators.md)
* [Sensors and Sites](sensors.md)
* [Constraints](constraints.md)
* [Robots from MJCF](robots.md)
* [Soft Bodies](soft_bodies.md)
* [Queries and State](queries.md)
* [Native MuJoCo API](native_api.md)
* [Samples](samples.md)
