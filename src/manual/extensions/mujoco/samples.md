# Samples

---

![MuJoCo samples](images/mujoco.png)

Four robotics samples show the extension at work on complete tasks. Each one builds its robot, runs a controller every physics step, and checks at the end that it did its job, so the samples double as end-to-end tests. The objects they handle are [NVIDIA SimReady](https://developer.nvidia.com/omniverse/simready) assets, with the mass and friction their authors measured.

## Suction Arm Pick and Place

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/sample_pick_and_place.mp4" type="video/mp4">
</video>

A six axis arm moves groceries from a table into a crate.

* **Built from components**: each link is an `MRigidBody` with an `MHingeJoint` and a position `MActuator`. The arm's parts are filtered out of each other with `ContactType`.
* **Inverse kinematics**: every step, resolved rate control with damped least squares on the [site Jacobian](queries.md#jacobians) of the suction cup.
* **Suction**: every object carries an inactive [`MWeldConstraint`](constraints.md#a-suction-gripper) towards the cup, engaged once a `Touch` sensor in the cup feels the object.
* **Convex hulls**: the groceries collide as `MMeshCollider` hulls of their models; the crate, which is concave, as five box colliders.

## Quadruped Patrol

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/sample_quadruped.mp4" type="video/mp4">
</video>

A four legged robot, loaded from MJCF with an [`MRobot`](robots.md), trots a patrol route around the boxes.

* **MJCF**: the legs, their position servos, foot touch sensors and an IMU accelerometer are written in MJCF and driven by name with `SetControl` and `ReadSensor`.
* **Gait**: a trot generator moves diagonal legs together, and steers by shortening the stride of the legs on the inside of the turn.
* **Feet**: the `_touch` sensors count how many feet are on the ground, and the trunk's `Up` component says whether it is still level.

## Gantry Gripper Sorting

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/sample_gantry_gripper.mp4" type="video/mp4">
</video>

A four axis gantry with a parallel jaw gripper sorts objects by width.

* **Sliders**: the X, Y and Z axes of the gantry and both fingers are [`MSliderJoint`](joints.md)s with position servos, and a hinge turns the wrist about the vertical.
* **Grasping by friction**: unlike the suction arm, nothing is welded. The fingers squeeze with a position servo whose force is limited by `ForceRange`, and the object is held by friction alone, helped by finger pads with torsional friction (`ContactDimension` 4) and the manager's default elliptic friction cone.
* **Measuring**: the opening of the finger joints at the end of the squeeze tells narrow objects from wide ones, and a `Touch` sensor in each finger pad reports the grip force.

## Microduck Walking Policy

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/sample_microduck.mp4" type="video/mp4">
</video>

**Microduck** is a small open source bipedal robot by Pollen Robotics. The sample loads its MJCF model and the walking policy trained for it in MuJoCo with reinforcement learning, and lets it walk to a series of waypoints.

* **Policy in the loop**: an ONNX Runtime session runs the policy at 50 Hz. Its observation is built from the IMU gyroscope, the direction of gravity seen from the trunk, the joint positions and velocities, its own last action, and the commanded velocity; its output becomes the servo targets, applied a few steps late as on the real robot.
* **Servo model**: the servos of the real robot are modelled with their measured gains, friction and armature, and their torque drops with the battery voltage, which is what makes the policy's training transfer.
* **Steering**: the commanded forward and turning velocities point the duck at the next waypoint.

> [!NOTE]
> The Microduck model and policy are not part of the samples: a script in the samples downloads them from the Pollen Robotics repositories on GitHub and Hugging Face the first time, under their own license.

## Running the Samples

The samples share one desktop runner. Number keys **1** to **4** switch sample, **Tab** goes to the next one, **R** restarts, **P** pauses, **N** advances one step, and **W/A/S/D** with the right mouse button move the camera.

| Argument | Description |
| --- | --- |
| `-sample N` | Starts with sample N. |
| `-speed X` | Simulates X seconds per second on screen. |
| `-selftest` | Runs the sample unattended, prints PASS or FAIL with what it achieved, and exits with the result. |
| `-backend dx12\|dx11\|vk\|gl` | The graphics backend. |
