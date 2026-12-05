# Getting Started

---

<video autoplay loop muted playsinline width="100%" height="auto">
  <source src="images/first_scene.mp4" type="video/mp4">
</video>

This page builds the scene above: a floor, and a box, a ball and a capsule dropped onto it, simulated by MuJoCo.

## Installation

Add the `Evergine.MuJoCo` NuGet package to the project that holds your scenes. It brings `Evergine.Bindings.MuJoCo`, which carries the native MuJoCo 4.1 library for Windows x64, Linux x64 and arm64, and macOS, and the C# bindings of its whole C API.

```xml
<ItemGroup>
  <PackageReference Include="Evergine.MuJoCo" Version="$(EvergineVersion)" />
</ItemGroup>
```

Everything lives in the `Evergine.MuJoCo` namespace.

## Switching a scene to MuJoCo

Call `UseMujocoPhysics` from `RegisterManagers`. It adds a `MujocoPhysicsManager` to the scene and removes the Jolt `PhysicsManager` if there was one, and its optional argument configures the manager before the first model is compiled.

```csharp
using Evergine.Framework;
using Evergine.MuJoCo;

public class MyScene : Scene
{
    public override void RegisterManagers()
    {
        base.RegisterManagers();

        this.UseMujocoPhysics(physics =>
        {
            physics.Timestep = 0.002f;
            physics.Gravity = new Vector3(0f, -9.81f, 0f);
        });
    }
}
```

> [!NOTE]
> `UseMujocoPhysics` returns the manager. Elsewhere, reach it with `[BindSceneManager] private MujocoPhysicsManager physics = null;` or through the `Manager` property every M component has.

## A first scene

A static floor is an `MStaticBody` with an `MPlaneCollider`. A dynamic object is an `MRigidBody` with a collider. Colliders give MuJoCo a shape but draw nothing, so the entity carries a mesh as well, as in any Evergine scene.

```csharp
protected override void CreateScene()
{
    Material material = this.Managers.AssetSceneManager.Load<Material>(DefaultResourcesIDs.DefaultMaterialID);

    // The floor: an infinite plane that never moves.
    this.Managers.EntityManager.Add(new Entity("floor")
        .AddComponent(new Transform3D())
        .AddComponent(new MaterialComponent { Material = material })
        .AddComponent(new PlaneMesh { Width = 10f, Height = 10f })
        .AddComponent(new MeshRenderer())
        .AddComponent(new MStaticBody())
        .AddComponent(new MPlaneCollider()));

    // A box, a ball and a capsule, free to fall. With no joint, a body at the top of the
    // hierarchy gets a free joint: the six degrees of freedom of an object lying around.
    this.Managers.EntityManager.Add(new Entity("box")
        .AddComponent(new Transform3D { Position = new Vector3(-0.4f, 1.6f, 0f) })
        .AddComponent(new MaterialComponent { Material = material })
        .AddComponent(new CubeMesh { Size = 0.4f })
        .AddComponent(new MeshRenderer())
        .AddComponent(new MRigidBody())
        .AddComponent(new MBoxCollider { Size = new Vector3(0.4f) }));

    this.Managers.EntityManager.Add(new Entity("ball")
        .AddComponent(new Transform3D { Position = new Vector3(0.35f, 2.4f, 0.1f) })
        .AddComponent(new MaterialComponent { Material = material })
        .AddComponent(new SphereMesh { Diameter = 0.4f })
        .AddComponent(new MeshRenderer())
        .AddComponent(new MRigidBody { Mass = 2f })
        .AddComponent(new MSphereCollider { Radius = 0.2f }));

    this.Managers.EntityManager.Add(new Entity("capsule")
        .AddComponent(new Transform3D
        {
            Position = new Vector3(0.1f, 3.2f, -0.3f),
            Orientation = Quaternion.CreateFromYawPitchRoll(0.3f, 0f, 1.1f),
        })
        .AddComponent(new MaterialComponent { Material = material })
        .AddComponent(new CapsuleMesh { Radius = 0.12f, Height = 0.36f })
        .AddComponent(new MeshRenderer())
        .AddComponent(new MRigidBody())
        .AddComponent(new MCapsuleCollider { Radius = 0.12f, Height = 0.6f }));
}
```

> [!TIP]
> `MCapsuleCollider.Height` is the total height, both caps included, the way MuJoCo measures it. `CapsuleMesh.Height` is only the straight part between the caps, so the mesh above is `0.6 - 2 × 0.12` tall.

The mass of the box and the capsule comes from the volume of their colliders and the default density of 1000 kg/m³, the density of water. The ball sets its mass directly.

## What happens when the scene runs

1. Every M component registers itself with the manager when it is activated.
2. Before the first step the manager compiles the model. `CompileError` holds the MuJoCo error message if it fails, and the previous model, if any, keeps running.
3. Each frame the manager runs as many steps of `Timestep` seconds as the frame time covers, raising `PhysicsStepStarting` and `PhysicsStepCompleted` around each one.
4. After the steps, the simulated poses are written into the `Transform3D` of every rigid body.

Moving the entity of a free body from code teleports it: the new pose is written into the simulation before the next step. A body on a joint is moved through its joint instead, and a body that code moves all the time is a [kinematic body](bodies.md#kinematic-bodies). To push a body, apply a force (see [Bodies](bodies.md#applying-forces)).

## Checking what the scene compiles to

`SaveModelXml` returns the MJCF of the model the components describe. Save it to a file and open it in MuJoCo's own `simulate` viewer to check the scene outside Evergine, or train a policy on exactly the same model.

```csharp
File.WriteAllText("scene.xml", physics.SaveModelXml());
```

## Next steps

* [Physics Manager](physics_manager.md): the time step, the integrator and the solver.
* [Bodies](bodies.md) and [Joints](joints.md): building an articulated mechanism.
* [Robots from MJCF](robots.md): bringing in a robot that already exists.
