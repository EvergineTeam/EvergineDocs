# Spatial Anchors and Markers

**Spatial anchors** keep virtual content on a fixed place of the real world. The device tracks each anchor and corrects its pose as it learns more about the room. An application can also save an anchor and find the same place again in a later session.

**Markers** are printed codes that the device detects with its cameras: QR codes, Micro QR codes, ArUco markers and AprilTag markers. Each detected marker gets an entity on its pose, so you can place content on a poster, a machine or a table.

The API follows the anchor and marker managers of other XR frameworks:

| Component | What it does |
| --- | --- |
| `XRSpatialAnchorManager` | Creates, saves, loads, erases and lists anchors, and reports the anchors of the scene once per frame. |
| `XRSpatialAnchor` | Keeps its entity on an anchor. Added to an entity, it anchors the current pose of the entity. |
| `XRMarkerManager` | Detects markers and creates an entity with an `XRTrackedMarker` component on each one. |
| `XRTrackedMarker` | Moves its entity with a marker and exposes its kind, identifier, data and size. |

![Spatial anchors and markers architecture](images/spatial_anchors_architecture.svg)

The components use the platform API of `XRPlatform`, which is the same on every device. The OpenXR platform implements it with the Khronos spatial entity extensions.

## Supported devices

| Device | Anchors | Saved anchors | QR codes | Micro QR | ArUco | AprilTag |
| --- | --- | --- | --- | --- | --- | --- |
| Meta Quest 3 and 3S | Yes | Yes | Yes | No | No | No |
| Android XR (for example XREAL Project Aura) | Yes | Yes | Yes | Runtime-dependent | Yes | Yes |
| Other OpenXR runtimes | When the runtime implements the extensions below |

Both features use the Khronos spatial entity extensions of [OpenXR](openxr/index.md). On any other platform, or when the extensions are not enabled, `XRPlatform.SpatialAnchorStore` and `XRPlatform.MarkerTracker` are `null` and the components do nothing.

## Enable them in a project

1. In `MainActivity.cs` of the launcher project, uncomment the extensions in the `OpenXRPlatform` constructor. Keep only the ones you need: anchors need the first two, saved anchors the persistence ones, and markers the last one. `XR_EXT_future` is enabled automatically.

   ```csharp
   "XR_EXT_spatial_entity",
   "XR_EXT_spatial_anchor",
   "XR_EXT_spatial_persistence",
   "XR_EXT_spatial_persistence_operations",
   "XR_EXT_spatial_marker_tracking",
   ```

2. Uncomment the permissions in `AndroidManifest.xml` and the runtime permission in `MainActivity.cs`. The activity asks the user for it before the OpenXR platform starts.

   | Template | Manifest permissions | Runtime permission in `MainActivity.cs` |
   | --- | --- | --- |
   | Meta Quest | `com.oculus.permission.USE_ANCHOR_API` and `com.oculus.permission.USE_SCENE` | `ScenePermission` (`USE_SCENE`, shown to the user as spatial data) |
   | Android XR | `android.permission.SCENE_UNDERSTANDING_COARSE` | `SceneUnderstandingPermission` |

> [!NOTE]
> An extension that the runtime does not support, or whose dependencies are missing, is left out with a warning in the log. Without the runtime permission the platform cannot create the anchor store or the marker tracker, and it logs which permission to check.

## Anchors

Add an `XRSpatialAnchorManager` to the entity that holds the XR camera and controllers (the XR origin), usually at the root of the scene. The anchors it creates are children of that entity.

The platform needs some frames after the session starts before it can create anchors. Check `IsReady` first:

```csharp
using Evergine.Components.XR;
using Evergine.Framework;
using Evergine.Mathematics;

public class PlaceOnTable : Behavior
{
    [BindComponent(source: BindComponentSource.Scene)]
    private XRSpatialAnchorManager anchorManager = null;

    // Called, for example, when the user pinches on a table.
    public async void PlaceAt(Vector3 position)
    {
        if (!this.anchorManager.IsReady)
        {
            return;
        }

        var anchor = await this.anchorManager.TryAddAnchorAsync(position, Quaternion.Identity);
        if (anchor != null)
        {
            // Content added as a child moves with the anchor.
            anchor.Owner.AddChild(CreateLamp());
        }
    }

    private static Entity CreateLamp() => new Entity("Lamp");
}
```

To anchor an entity of the scene, add an `XRSpatialAnchor` component to it. It creates the anchor at the pose of the entity as soon as the platform is ready, and then moves the entity with it. The entity must be at the root of the scene or a child of the XR origin, because the anchor pose is in the XR application space.

| `XRSpatialAnchor` member | Description |
| --- | --- |
| **Anchor** | The platform anchor, `null` until it is created. |
| **IsTracking** | Whether the device tracks the anchor right now. While it does not, the entity keeps the last known pose. |
| **TrackingChanged** | Raised when `IsTracking` changes. |
| **PersistentId** | The identifier the anchor was saved or loaded with. |
| **ReleaseAnchorOnDestroy** | Releases the anchor when the component is destroyed (default `true`). A saved anchor stays saved. |
| **SaveAsync()**, **EraseAsync()** | Save the anchor, or erase the saved copy. |

`XRSpatialAnchorManager.AnchorsChanged` is raised once per frame with the anchors added, updated (their tracking state changed) and removed.

### Save anchors and find them again

`IsPersistenceSupported` tells whether the platform can keep anchors between sessions. Save an anchor and keep the returned identifier, for example in a file:

```csharp
var id = await this.anchorManager.TrySaveAnchorAsync(anchor);
if (id.HasValue)
{
    File.WriteAllText(this.idsFile, id.Value.ToString());
}
```

When the application starts again, load it with the identifier:

```csharp
using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(30));
var id = Guid.Parse(File.ReadAllText(this.idsFile));
var anchor = await this.anchorManager.TryLoadAnchorAsync(id, timeout.Token);
```

The task finishes when the device recognizes the place where the anchor was saved, which can take a while until the user looks around, or with `null` when the anchor no longer exists. Use the cancellation token to stop waiting.

| `XRSpatialAnchorManager` method | Description |
| --- | --- |
| **TrySaveAnchorAsync(anchor)** | Saves an anchor. The result is its identifier, or `null`. |
| **TryLoadAnchorAsync(id, token)** | Loads a saved anchor and creates an entity that follows it. If a component already follows it, that component is returned. |
| **TryEraseAnchorAsync(id)** | Erases a saved anchor. The loaded one keeps being followed in this session. |
| **TryGetSavedAnchorIdsAsync()** | Lists the anchors the platform keeps for this application. |
| **TryRemoveAnchor(anchor)** | Removes an anchor and its entity. A saved anchor stays saved. |

The anchors are saved for the same device, user and application. The OpenXR store keeps the identifiers it gave to the application in a file of the local application data folder (`OpenXRSpatialAnchorStore.AnchorIdsFilePath`), so it can release the saved anchors that nothing refers to.

### Named anchors

`TrackSpatialAnchor` keeps working: give it an `AnchorId` and call `StoreAnchor()` to save the current pose of its entity with that name. When the application starts again, the entity moves to the saved anchor as soon as the device recognizes the place. `XRPlatform.SpatialAnchorStore.SavedAnchors` lists the named anchors found so far.

## Markers

Add an `XRMarkerManager` to the XR origin and choose the kinds of markers:

```csharp
var markerManager = new XRMarkerManager()
{
    MarkerTypes = XRMarkerType.QRCode | XRMarkerType.ArUco,
    ArUcoDictionary = XRArUcoDictionary.Dictionary4x4_50,
    QRCodeSize = 0.07f,  // 7 cm, without the white margin
    ArUcoSize = 0.05f,   // 5 cm, the black square
    StaticMarkers = true,
};

xrOrigin.AddComponent(markerManager);
```

Each detected marker gets a child entity, built from `MarkerEntityFactory`, `MarkerPrefab` or an empty entity, with an `XRTrackedMarker` component. The entity is removed when the platform stops tracking the marker. Its origin is the center of the marker: looking at the printed face, X points to the right, Y up and Z out of the face.

| `XRTrackedMarker` member | Description |
| --- | --- |
| **Type** | The kind of marker. |
| **Data** | The text of a QR code or Micro QR code, `null` for the other kinds. |
| **MarkerId** | The identifier of an ArUco or AprilTag marker in its dictionary. |
| **Size** | The width and height of the marker in metres. |
| **IsTracking** | Whether the device tracks the marker right now. |

Read the content of the codes in `MarkersChanged`, raised once per frame with the added, updated and removed markers:

```csharp
markerManager.MarkersChanged += (sender, args) =>
{
    foreach (var marker in args.Added)
    {
        if (marker.Type == XRMarkerType.QRCode)
        {
            Trace.TraceInformation($"QR code found: {marker.Data}");
        }
    }
};
```

### Set the size of the markers

A camera cannot tell a small marker that is near from a big one that is far. When the size is not set (0), the platform estimates it on every detection, and a wrong estimate places the marker at a wrong distance, scaled by the same error. The same code can even be reported again in another place. Measure the printed markers and set the size of each kind: `QRCodeSize`, `MicroQRCodeSize`, `ArUcoSize` and `AprilTagSize`. All the markers of one kind share the size.

`StaticMarkers` tells the platform that the markers do not move, which improves their accuracy. Both settings are ignored, with a warning in the log, by the runtimes that do not support them.

### Several users of the tracker

The platform tracker (`XRPlatform.MarkerTracker`) is shared. Several marker managers, and the QR code watcher below, track their markers at the same time: the tracker runs with all their marker types, and with a size only when every user of that kind agrees on it. Changing an option of a manager restarts the tracking, which detects the markers again.

### Code written for IQRCodeWatcherService

The `TrackQRCode` component and the code written for `IQRCodeWatcherService` work on OpenXR with `OpenXRQRCodeWatcherService`. Enable `XR_EXT_spatial_entity` and `XR_EXT_spatial_marker_tracking`, and register the service after the platform, in `MainActivity.cs`:

```csharp
using Evergine.OpenXR.Spatial;

application.Container.RegisterInstance(openXRPlatform);
application.Container.RegisterInstance(new OpenXRQRCodeWatcherService() { MarkerSideLength = 0.07f });
```

Set `MarkerSideLength`, `OptimizeForStaticMarkers` and `IncludeMicroQRCodes` before calling `StartQRWatchingAsync()`.

## Threading

Use the anchor store, the marker tracker and the components from the main thread, as the rest of the scene. Their events are raised, and their tasks completed, on the main thread, during the update of the XR platform.
