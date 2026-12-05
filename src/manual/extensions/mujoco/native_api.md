# Native MuJoCo API

---

The components cover what most scenes need. Everything else MuJoCo can do is one call away: `Evergine.Bindings.MuJoCo` binds the **whole** MuJoCo 4.1 C API, and the manager hands over the compiled model and its state.

| Property | Description |
| --- | --- |
| **NativeModel** | The compiled `mjModel*`: sizes, masses, joint axes, geom sizes, options. |
| **NativeData** | The `mjData*` of the simulation: `qpos`, `qvel`, `ctrl`, `xpos`, `sensordata`, contacts... |

Both are replaced every time the model is compiled again, so read them when you use them, and do not keep the pointers across frames. The code needs `unsafe`, and it reads better with an alias for the bindings' static class:

```csharp
using Evergine.Bindings.MuJoCo;
using MJ = Evergine.Bindings.MuJoCo.MuJoCo;
```

## Finding Your Elements in the Model

Every M component knows where it ended up: `ModelIndex` is its id in the compiled model (`-1` while it is not part of one), and joints add `PositionAddress` and `VelocityAddress`, their offsets into `qpos` and `qvel`. For an `MRobot`, `GetJointId` and `GetActuatorId` resolve its names, and `MJ.mj_name2id` resolves anything else with the robot's `Prefix`:

```csharp
unsafe
{
    mjModel* model = physics.NativeModel;
    int tendon = MJ.mj_name2id(model, (int)mjtObj.mjOBJ_TENDON, robot.Prefix + "rope");
    double length = physics.NativeData->ten_length[tendon];
}
```

## Inverse Dynamics

`mj_inverse` computes the joint forces that produce the current accelerations: the torque each servo of a robot has to deliver, for sizing motors or for a feedforward term.

```csharp
unsafe
{
    mjModel* model = physics.NativeModel;
    mjData* data = physics.NativeData;

    MJ.mj_forward(model, data);
    MJ.mj_inverse(model, data);

    double torque = data->qfrc_inverse[elbow.VelocityAddress];
}
```

## Linearization

`mjd_transitionFD` linearizes one step of the simulation by finite differences: the A and B matrices of `x' = A x + B u` that LQR, MPC and system identification start from.

```csharp
unsafe
{
    mjModel* model = physics.NativeModel;
    int n = 2 * (int)model->nv;
    double[] a = new double[n * n];
    double[] b = new double[n * (int)model->nu];

    fixed (double* pa = a, pb = b)
    {
        MJ.mjd_transitionFD(model, physics.NativeData, 1e-6, 1, pa, pb, null, null);
    }
}
```

## Batched Simulation

`mjb_` runs many copies of a model in parallel, for rollouts and reinforcement learning, without touching the scene:

```csharp
unsafe
{
    mjbConfig config;
    MJ.mjb_defaultConfig(&config);

    byte* error = stackalloc byte[1024];
    mjBatch* batch = MJ.mjb_makeBatch(physics.NativeModel, 64, &config, error, 1024);
    MJ.mjb_step(batch, null, 0, 500, (int)mjtStage.mjSTAGE_NONE);   // 500 steps of all 64 copies
    MJ.mjb_deleteBatch(batch);
}
```

## MuJoCo 4 Features

Most of what MuJoCo 4.0 and 4.1 added is reachable from the components or from MJCF:

| Feature | How |
| --- | --- |
| Island sleeping | `physics.SleepEnabled = true`; `NativeData->tree_asleep` says which kinematic trees sleep. |
| Speculative contacts | `physics.SpeculativeContactsEnabled = true`. |
| Friction and solver mixing | `physics.FrictionMixing`, `physics.SolverMixing`. |
| Discrete integrator | `physics.Integrator = MIntegrator.Discrete`. |
| Tendon spools, wrapping chains, pull-only cables | Authored in an MJCF tendon and loaded with an [`MRobot`](robots.md). |
| Muscles | Authored in MJCF and loaded with an `MRobot`. |
| Heightfields, [soft bodies](#soft-bodies) | Authored in MJCF and loaded with an `MRobot`, which simulates them but does not draw them. |
| Spec editing | `mj_parseXMLString`, the `mjs_` functions and `mj_compile`, as in C. |

```csharp
// A spool (MuJoCo 4.1): a rope tendon that winds around a drum turns the drum's rotation into lift.
var winch = new MRobot { ModelXml = WinchXml };
...
winch.SetControl("drum", 2f);   // the load rises 0.04 m, the drum radius, per radian turned
```

## Soft Bodies

MuJoCo simulates deformable bodies with **flexes**: cables (`dim="1"`), cloth and shells (`dim="2"`) and volumetric soft bodies (`dim="3"`), made of vertices joined by elastic elements that collide with the rest of the scene. The extension has no component for them, but a flex authored in MJCF, usually with [`<flexcomp>`](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-flexcomp), comes in with an [`MRobot`](robots.md) and simulates together with everything else. A cloth that drapes over a ball:

```xml
<mujoco>
  <worldbody>
    <geom type="sphere" size=".3" pos="0 0 .3"/>
    <flexcomp name="cloth" type="grid" dim="2" count="9 9 1" spacing=".08 .08 .08" pos="0 0 .7" radius=".005" mass=".25">
      <contact selfcollide="none" condim="3" solref="0.01 1"/>
      <edge equality="true"/>
    </flexcomp>
  </worldbody>
</mujoco>
```

The `MRobot` does not draw flexes. Their vertices are in `flexvert_xpos`, in world coordinates, for a mesh of your own to follow every frame:

```csharp
unsafe
{
    mjModel* model = physics.NativeModel;
    int flex = MJ.mj_name2id(model, (int)mjtObj.mjOBJ_FLEX, robot.Prefix + "cloth");
    int first = model->flex_vertadr[flex];
    for (int i = 0; i < model->flex_vertnum[flex]; i++)
    {
        double* p = physics.NativeData->flexvert_xpos + (3 * (first + i));
        positions[i] = new Vector3((float)p[0], (float)p[1], (float)p[2]);
    }
}
```

> [!IMPORTANT]
> Writing into `NativeData` is allowed, it is how controllers and the components themselves work, but call `MJ.mj_forward` after changing positions from code if something reads derived quantities, such as body poses or sensor values, before the next step. Writing into `NativeModel` lasts only until the next recompilation: change the component instead, so the change survives.
