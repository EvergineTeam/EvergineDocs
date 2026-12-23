# DAE Runtime

---

![A warehouse with a Universal Robots UR10 arm, every model loaded from COLLADA files](images/DAE/dae-header.jpg)

The **Evergine.Runtimes.DAE** package reads COLLADA `.dae` files while the application runs and turns them into a `Model`, the same asset type that Evergine Studio produces when it imports a model. COLLADA is the format most ROS 2 robot descriptions use for their visual meshes (Universal Robots, Franka, TurtleBot and many others), and the one Gazebo uses for its models and animated actors, so this runtime is the way to bring that content into an application without converting it first. It is written in C# with no native dependency.

| | |
| --- | --- |
| **Package** | `Evergine.Runtimes.DAE` |
| **Namespace** | `Evergine.Runtimes.DAE` |
| **Class** | `DAERuntime` (derives from `ModelRuntime`) |
| **Formats** | COLLADA 1.4 and 1.5 (`.dae`) |
| **Returns** | `Task<Model>` |
| **Platforms** | All Evergine platforms |

`DAERuntime.Instance` is a ready-to-use singleton that resolves the graphics context, the assets service and the assets directory from the application container the first time it reads a file.

## What the runtime reads

![The asset, visual scene, geometries, controllers, animations and materials of a COLLADA document become the root nodes, nodes, mesh containers, skins, animation clips and material data of a Model](images/DAE/dae_document_to_model.png)

**Scene**

* The node hierarchy of the visual scene, with its transforms, instanced nodes and instanced geometries. Every node becomes an entity with its own `Transform3D` when you call `InstantiateModelHierarchy`.
* The `up_axis` and the `unit` of the file. The model is converted to the Evergine convention, Y up and meters, whatever tool exported it: a robot modeled in millimeters with Z up loads with the right size and orientation.

**Geometry**

* Triangles, polylists, polygons, triangle strips and triangle fans. Polygons with more than three vertices are triangulated.
* Positions, normals, tangents, two sets of texture coordinates and vertex colors.
* Files without normals get smooth normals computed on load.
* Each group of primitives with its own material becomes a mesh of the model.

**Materials**

* The common profile of COLLADA: Phong, Blinn, Lambert and constant effects.
* Diffuse, emission and transparency, as colors or as textures, plus the normal map and the double-sided flag that most exporters write as extras.
* Textures in any format the [Image runtime](image_runtime.md) decodes (PNG, JPEG, BMP, WebP, KTX), read from files next to the `.dae` file.

**Skins and animations**

* Skin controllers, bound to the joints of their skeleton, with up to four joints for each vertex. When a vertex has more, the four with the largest weights are kept.
* Animations of the node transforms. When the file has animations, the root entity gets an `Animation3D` component that references the model.

## Load a model from a file

`Read(string filePath, Func<MaterialData, Task<Material>> materialAssigner = null)` accepts a path relative to the `Content` folder of the running application, or an absolute path. For files in `Content`, mark the `.dae` file and its textures with **Set to export as raw** in the [Assets Details panel](../evergine_studio/assets/edit.md) so they reach the output unchanged and keep their relative folders.

```csharp
using Evergine.Framework;
using Evergine.Framework.Graphics;
using Evergine.Framework.Services;
using Evergine.Runtimes.DAE;

public class MyScene : Scene
{
    protected override async void CreateScene()
    {
        var assetsService = Application.Current.Container.Resolve<AssetsService>();

        // The textures are looked up from the Models/ur5 folder, next to base.dae.
        Model model = await DAERuntime.Instance.Read("Models/ur5/base.dae");

        Entity entity = model.InstantiateModelHierarchy("base", assetsService);
        this.Managers.EntityManager.Add(entity);
    }
}
```

An absolute path works the same way, which is how you load a robot description installed outside the application:

```csharp
Model model = await DAERuntime.Instance.Read(@"C:\ros\ur_description\meshes\ur5\visual\base.dae");
```

### How the textures are found

A COLLADA file references its images by path, and many files keep the path of the computer that exported them. The runtime looks for each image in this order and uses the first one that exists:

1. The path written in the file, relative to the folder of the `.dae` file, or absolute.
2. A file with the same name next to the `.dae` file.
3. A file with the same name in `../materials/textures`, the layout of a Gazebo model.

A texture that is not found, or that the Image runtime cannot decode, leaves the material without it and adds a warning; the model still loads.

## Load a model from a stream

`Read(Stream stream, ...)` accepts any readable stream; it does not need to be seekable. A stream carries no folder, so the runtime looks for the textures in its `WorkingDirectory` property, a path inside the `Content` folder or an absolute path. While `WorkingDirectory` is `null`, relative texture paths are resolved against the `Content` folder.

The following scene downloads a COLLADA file over HTTP. The geometry comes from the download; the textures come from the `Models/duck` folder of the application.

```csharp
using System.IO;
using System.Net.Http;
using Evergine.Framework;
using Evergine.Framework.Graphics;
using Evergine.Framework.Services;
using Evergine.Framework.Threading;
using Evergine.Runtimes.DAE;

public class MyScene : Scene
{
    private static readonly HttpClient httpClient = new HttpClient();

    protected override async void CreateScene()
    {
        using var response = await httpClient.GetAsync("https://example.com/models/duck.dae");
        response.EnsureSuccessStatusCode();

        using var buffer = new MemoryStream();
        await response.Content.CopyToAsync(buffer);
        buffer.Position = 0;

        DAERuntime.Instance.WorkingDirectory = "Models/duck";
        Model model = await DAERuntime.Instance.Read(buffer);

        var assetsService = Application.Current.Container.Resolve<AssetsService>();
        Entity entity = model.InstantiateModelHierarchy("duck", assetsService);

        // Scene changes must happen on the Evergine main thread.
        await EvergineForegroundTask.Run(() => this.Managers.EntityManager.Add(entity));
    }
}
```

## Play the animations

![Animated actors of Gazebo playing their animations](images/DAE/animated-actors.jpg)

A skinned model needs nothing else: `InstantiateModelHierarchy` adds a `SkinnedMeshRenderer` to the entities of its skinned meshes. To play an animation, choose it on the `Animation3D` of the root entity before adding the entity to the scene:

```csharp
using System.Linq;
using Evergine.Components.Animation;

Model model = await DAERuntime.Instance.Read("Models/actor/walk.dae");
Entity entity = model.InstantiateModelHierarchy("actor", assetsService);

var animation = entity.FindComponent<Animation3D>();
if (animation != null)
{
    animation.CurrentAnimation = animation.AnimationNames.First();
    animation.Loop = true;
    animation.PlayAutomatically = true;
}

this.Managers.EntityManager.Add(entity);
```

The clips of the model come from the file in one of two ways:

| The file has | Clips of the model |
| --- | --- |
| Animation clips (`<animation_clip>`) | One clip for each of them, with its name, limited to the start and end times of the clip. |
| Animations but no animation clips | A single clip with every animation of the file. It takes the name of the animation when the file has only one, and `Animation` otherwise. |

A channel can animate a whole transform, one of its components or one element of a matrix. The curves are read as linear between their keys.

## Materials

The default material is a `StandardMaterial`. COLLADA describes its materials with the Phong family of shading models, so the runtime converts them:

| COLLADA | Evergine |
| --- | --- |
| `diffuse` color or texture | Base color or base color texture. |
| `emission` color or texture | Emissive color or emissive texture. |
| `shininess` of a Phong or Blinn effect | Roughness, as `sqrt(2 / (shininess + 2))`, between 0.05 and 1. Lambert effects have a roughness of 1. Metallic is always 0. |
| `constant` effect | A material without lighting, with the emission as its base color. |
| `transparent` and `transparency` | Opacity, following the `opaque` mode of the effect (`A_ONE`, `A_ZERO`, `RGB_ZERO` or `RGB_ONE`). An opacity below 1 uses alpha blending; a transparent texture uses alpha test with a cutoff of 0.5. |
| `bump` texture (extra) | Normal texture, only for meshes whose file has tangents. |
| `double_sided` (extra) | A render layer without culling. |

Several exporters write a transparency of zero for opaque materials, which would make them invisible, so an opacity of zero is read as opaque. Meshes with vertex colors enable them in the material.

### Custom materials

Pass a material assigner as the second argument of either `Read` overload to create the materials yourself. The runtime describes every COLLADA material as a `DAEMaterialData` (a `MaterialData`), and your function returns the `Material` to use. The [GLB runtime page](glb_runtime.md#materials-and-the-material-assigner) describes `MaterialData` and has a complete assigner.

```csharp
Model model = await DAERuntime.Instance.Read("Models/ur5/base.dae", this.AssignMaterial);
```

Cast to `DAEMaterialData` and read its `Effect` field to reach every value parsed from the file, including the ones the default material does not use, such as the `Ambient` and `Specular` colors and the raw `Shininess`. `GetMetallicRoughnessTextureAndSampler()` and `GetOcclusionTextureAndSampler()` return empty values, because COLLADA has no such textures.

## What is not read

A file with one of these elements loads without it, instead of failing:

* Morph targets. Their meshes load without them.
* Bezier, Hermite and step animation curves, which play as linear.
* Images embedded in the file, and `.zae` archives.
* Line primitives, and holes in polygons.
* Skew transforms.
* Cameras and lights.
* Effect profiles other than the common one (GLSL, Cg and GLES).
* Physics, kinematics, B-rep, splines and NURBS.

The runtime reports what it left out, and the textures and joints it could not find, with `Trace.TraceWarning`, in messages that start with `DAE runtime:`. Add a trace listener to see them:

```csharp
System.Diagnostics.Trace.Listeners.Add(new System.Diagnostics.ConsoleTraceListener());
```

## Samples

The DAE runtime has been tested against 1,774 COLLADA files from public robotics repositories, among them the robot descriptions of ROS 2, the models and actors of Gazebo and the sample robots of the Isaac Sim URDF importer.

![Robot parts and simulation props loaded with the DAE runtime](images/DAE/robotics-models.jpg)
*Visual meshes of ANYmal, Baxter, Fetch, Husky, iCub, KUKA LBR iiwa, PR2, Spot, TIAGo and other robots, next to props of the [Gazebo model collection](https://github.com/osrf/gazebo_models).*

A robot description keeps one COLLADA file for each link of the robot. The arm at the top of this page is a Universal Robots UR10 from the Gazebo model collection: each of its seven links is a model loaded with the DAE runtime, placed at the pose its robot description gives it. The warehouse around it is the [AWS RoboMaker small warehouse world](https://github.com/aws-robotics/aws-robomaker-small-warehouse-world): 12 COLLADA models (shelves, boxes, walls, floor and a pallet jack) laid out as its world file describes, with a second pallet jack added next to the arm. The animated actors are the ones of [Gazebo Classic](https://github.com/gazebosim/gazebo-classic).
