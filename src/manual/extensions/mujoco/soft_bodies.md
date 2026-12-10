# Soft Bodies

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/soft_bodies.mp4" type="video/mp4">
</video>

MuJoCo simulates deformable bodies with **flexes**: sets of vertices joined by elastic elements, which collide with the rest of the scene like any geom. A flex has a dimension, and the dimension says what it is:

| Dimension | What it is | How it is drawn |
| --- | --- | --- |
| `dim="1"` | A cable or a rope: vertices joined by segments. | One cylinder per segment, of the radius of the flex. |
| `dim="2"` | A cloth or a shell: vertices joined by triangles. | Its triangles, lit from both sides. |
| `dim="3"` | A soft solid: vertices joined by tetrahedra. | The triangles of its outer surface. |

There is no component for a flex. It is authored in MJCF, usually with [`<flexcomp>`](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-flexcomp), which builds a grid, a box, a cylinder or a mesh of vertices in one element, and it comes into the scene with an [`MRobot`](robots.md). The robot simulates it together with everything else and draws it, following its vertices on every step.

In the video: a soft cube that bounces, a cloth that drapes over a ball, and a rope pinned by one end. This is the whole scene:

```xml
<mujoco model="soft">
  <worldbody>
    <body name="ball" pos="0 0 .3">
      <geom type="sphere" size=".3" rgba=".28 .3 .34 1"/>
    </body>

    <flexcomp name="cloth" type="grid" dim="2" count="15 15 1" spacing=".07 .07 .07" pos="0 0 1"
              radius=".008" mass=".3" rgba=".9 .27 .35 1">
      <contact selfcollide="none" condim="3" solref="0.01 1"/>
      <edge equality="true"/>
    </flexcomp>

    <flexcomp name="jelly" type="grid" dim="3" count="6 6 6" spacing=".08 .08 .08" pos="-1 0 1.3"
              radius=".01" mass="2" rgba="0 .7 .67 1">
      <contact selfcollide="none" condim="3"/>
      <elasticity young="1e4" poisson="0.3" damping="0.002"/>
    </flexcomp>

    <flexcomp name="rope" type="grid" dim="1" count="18 1 1" spacing=".05 .05 .05" pos="1.3 0 1.15"
              radius=".015" mass=".2" rgba=".94 .69 .1 1">
      <contact selfcollide="none"/>
      <edge equality="true"/>
      <pin id="0"/>
    </flexcomp>
  </worldbody>
</mujoco>
```

```csharp
physics.Integrator = MIntegrator.Discrete;

this.Managers.EntityManager.Add(new Entity("soft")
    .AddComponent(new Transform3D())
    .AddComponent(new MRobot { ModelPath = "Content/Robots/soft.xml" }));
```

## What Holds a Flex Together

Two things keep the vertices of a flex in shape, and a flex uses one or both:

| Element | What it does | Use it for |
| --- | --- | --- |
| `<edge equality="true"/>` | Keeps the length of every edge with a constraint, so the flex bends but does not stretch. | Ropes and cloth. |
| `<elasticity young="..." poisson="..." damping="..."/>` | Gives the material a stiffness: Young's modulus, in pascals, and Poisson's ratio. A lower modulus is softer. | Soft solids, and shells that resist bending. |

> [!IMPORTANT]
> MuJoCo 4.1 only integrates `<elasticity>` with the `Discrete` integrator, or with `Euler` and a small time step. With `ImplicitFast`, the default of the [manager](physics_manager.md#simulation-settings), a model with an elastic flex does not compile, and `CompileError` says why. Under `Discrete`, in turn, the `stiffness` and `damping` of `<edge>` are not supported: use `<elasticity>` or `<edge equality="true"/>`.

## Pinning

`<pin id="..."/>` fixes vertices of a `<flexcomp>` to the body the flex is written in. The rope above is written in the world, so its first vertex stays where the scene puts it and the rest hangs from it. A flex written inside a `<body>` is pinned to that body and travels with it: a flag on a pole, a cable between two links of a robot, a cloth held by a gripper.

```xml
<body name="pole" pos="0 0 1.5">
  <joint name="swing" axis="0 1 0"/>
  <geom type="capsule" size=".01 .2"/>
  <flexcomp name="flag" type="grid" dim="2" count="9 7 1" spacing=".06 .06 .06" radius=".005" mass=".1">
    <edge equality="true"/>
    <pin id="0 1 2 3 4 5 6"/>
  </flexcomp>
</body>
```

## Drawing

The `MRobot` draws its flexes when `CreateVisuals` is set, with the `rgba` or the material of each one, and leaves out those whose `group` is not in `VisibleGroups`. To draw a flex with a mesh and a material of your own, clear `CreateVisuals`, or give the flex a group the robot does not draw, and read its vertices through the [native API](native_api.md). They are in `flexvert_xpos`, in world coordinates:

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

## Cost

Every free vertex of a flex adds three degrees of freedom to the model, and they add up quickly: the scene of the video has 1,374, against the 8 of a six axis arm with a two finger gripper. Keep the grids as coarse as the shape allows, and turn off `selfcollide` unless the flex has to collide with itself.

> [!TIP]
> For cloth and soft bodies as scenery, [Jolt soft bodies](../../physics/soft_bodies/index.md) take far more vertices at a game frame rate. A flex earns its cost when the soft thing is part of what the robot does: a cable it routes, a cloth it folds, a soft object it grasps, simulated in the same model as the robot and its controller.
