# Video Runtime

---

![Evergine video runtime](images/video-header.png)

The **Evergine.Runtimes.Video** package plays videos, with their sound, on any surface of your scene: a screen in a virtual showroom, a billboard, a panel in a mixed reality app, or the background of a menu. Its `VideoPlayer` component decodes the video through the media framework of each platform, which uses the hardware decoders of the device when it can, copies each new frame into a GPU texture, and shows that texture through the material of its entity.

It is the same component on every platform, so you add it once to a scene of the application's main project, and each platform launcher adds a small package when it needs one.

| | |
| --- | --- |
| **Packages** | `Evergine.Runtimes.Video`, plus `Evergine.Runtimes.Video.Android`, `.iOS` or `.Web` in those launchers |
| **Namespace** | `Evergine.Runtimes.Video` |
| **Component** | `VideoPlayer` (a `Behavior`) |
| **Formats** | The ones the platform plays; MP4 with H.264 video and AAC sound plays everywhere |
| **Output** | A `Texture` in an sRGB format, updated at the frame rate of the video, plus the sound |
| **Reads from** | A file in `Content`, an absolute file path, or an http/https URL |
| **Platforms** | Windows, Linux, Android (including Meta Quest and Android XR), iOS and Web |

## Platform support

| Platform | Media framework | Package in the launcher | Graphics backends | How frames reach the GPU |
| --- | --- | --- | --- | --- |
| **Windows** | Media Foundation | Nothing else | DirectX 11, DirectX 12, Vulkan, OpenGL | With DirectX 11 and DirectX 12 frames stay on the GPU. With Vulkan and OpenGL they are copied through the CPU. |
| **Linux** | GStreamer 1.0 | Nothing else | Any | Copied through the CPU. |
| **Android**, Meta Quest, Android XR | `MediaPlayer` | `Evergine.Runtimes.Video.Android` | Vulkan | Without a copy: each frame is imported into Vulkan and converted on the GPU, with the color space the video was encoded with. |
| **iOS** | AVFoundation | `Evergine.Runtimes.Video.iOS` | Metal | Frames stay on the GPU. |
| **Web** | HTML `<video>` element | `Evergine.Runtimes.Video.Web` | WebGL 2, WebGPU | Copied on the GPU by the browser. |

What each platform needs:

| Platform | Requirements |
| --- | --- |
| **Windows** | MP4 and MOV with H.264 play out of the box. HEVC, VP9 and AV1 need their video extensions from the Microsoft Store. |
| **Linux** | GStreamer 1.0 and its plugins: `gstreamer1.0-plugins-base`, `gstreamer1.0-plugins-good`, and `gstreamer1.0-libav` for H.264 and AAC. If something is missing, the `Error` event says what to install. |
| **Android** | The Vulkan graphics backend, which Evergine Android templates use. To play URLs, the `INTERNET` permission; plain http URLs also need cleartext traffic allowed in the app's network security configuration. |
| **iOS** | The Metal graphics backend. URLs must use https, unless the app allows http in its App Transport Security settings. |
| **Web** | WebGL 2 or WebGPU. A video on another domain needs that server to allow it with CORS headers. |

> [!NOTE]
> The component only plays when the application runs. In the Evergine Studio viewport it does nothing, and the entity shows its material without the video.

## Add video to a project

An Evergine application has a **main project**, with the scenes, components and `Content` folder, and one **launcher** project per platform that references it. The main project is a regular class library; it is not a Visual Studio *Shared Project*.

```
MyApp.sln
├── MyApp              ← main project: scenes, components, Content    + Evergine.Runtimes.Video
├── MyApp.Editor
├── MyApp.Windows      ← launcher                                      (nothing else)
├── MyApp.Android      ← launcher                                      + Evergine.Runtimes.Video.Android
├── MyApp.iOS          ← launcher                                      + Evergine.Runtimes.Video.iOS
└── MyApp.Web          ← launcher                                      + Evergine.Runtimes.Video.Web
```

1. Add the `Evergine.Runtimes.Video` NuGet package to the main project.
2. Add `Evergine.Runtimes.Video.Android`, `Evergine.Runtimes.Video.iOS` or `Evergine.Runtimes.Video.Web` to those launchers. Windows and Linux launchers need nothing else. If a launcher lacks its package, the `Error` event says which one to add.
3. Copy the video to the `Content` folder of the main project, for example to `Content/Videos`.

> [!TIP]
> Keep your videos in MP4 with H.264 video and AAC sound to play the same file on every platform.

## Add a video in Evergine Studio

1. Create a material for the screen with the **Standard** effect, with **Lighting** off so the video keeps its own colors, and assign any texture to its **Base color texture**. The video replaces that texture when it plays; assigning one makes Evergine Studio prepare the shader variant that samples a texture, which the web cannot compile while the application runs.
2. Create an entity with a mesh (for example a plane), a `MeshRenderer`, and a `MaterialComponent` with that material.
3. Add a **VideoPlayer** component, set **VideoPath** to the path of the video inside `Content`, such as `Videos/intro.mp4`, and check **Autoplay**.

When the first frame arrives, the component creates the video texture and puts it in the **base color texture** of a copy of the entity's material, which it assigns to the `MaterialComponent`. Because each player draws into its own copy, several screens can share one material asset and still show different videos. When the component is detached, the entity gets its original material back.

To show the video with any other material, or somewhere else, read the `VideoTexture` property and assign it yourself. The automatic assignment needs a material with the standard effect.

## Properties

| Property | Default | Description |
| --- | --- | --- |
| **VideoPath** | `null` | The video to play: a path relative to `Content`, an absolute file path, or an http/https URL. On Android, `content://` URIs are accepted too. Setting it at run time closes the current video and opens the new one, which starts playing if `Autoplay` is set. |
| **Autoplay** | `false` | Starts playback as soon as the video is loaded, without calling `Play()`. |
| **Loop** | `false` | Starts again from the beginning when the video ends. Without it, the video stops at the end with its last frame on screen. |
| **Volume** | `1` | Sound volume, from 0 to 1. |
| **Muted** | `false` | Silences the sound, keeping `Volume`. |

These are only available from code:

| Property | Description |
| --- | --- |
| **VideoState** | `Stopped`, `Playing` or `Paused`. |
| **Position** | The playback position. Set it to jump to another point of the video. A position set before the video is loaded is applied once it is. |
| **Duration** | The length of the video once it is loaded. Zero for a live stream. |
| **VideoWidth**, **VideoHeight** | The size of the video in pixels, once it is loaded. |
| **VideoTexture** | The texture with the current frame. It is created with the first frame and replaced if the video changes size, as adaptive streams do. |

## Playback control

| Method | Effect | Event |
| --- | --- | --- |
| **Play()** | Starts or resumes playback. After the end of the video, it starts again from the beginning. Called before the video is loaded, playback starts when it is. | `Playing` |
| **Pause()** | Holds the current frame. | `Paused` |
| **Stop()** | Stops playback and goes back to the beginning, also from a pause or after the end. | `Stopped` |

`VideoState` and the events follow what is on screen: `Autoplay` raises `Playing` too, and a video that ends without `Loop` raises `Stopped`.

The `Error` event, an `EventHandler<string>`, reports a video that cannot be opened or played: a missing file, a format the platform cannot decode, a network error, or a missing package. The message says what went wrong, and the application keeps running. After an error that leaves the video unable to play, `VideoState` is `Stopped`; setting `VideoPath` again opens a video.

Videos must have a video track: a file with sound only reports an error.

## Sound

The sound plays through the platform's audio output, at the volume of `Volume` and `Muted`. A few platforms add their own rules:

- **Web**: browsers do not let a page play sound before the user interacts with it. A video that the browser does not let start with sound starts muted, and gets its sound on the first click, touch or key press in the page. `Muted` keeps its value meanwhile.
- **iOS**: the default audio session of an app is silenced by the ring/silent switch. If the app has not chosen another category, the component sets it to **Playback** when it opens a video, so the sound plays with the switch set to silent, as in other video players.

## Complete example

The scene below creates a 16:9 screen and plays a video from the `Content` folder. `VideoMaterial` is a material asset like the one described in [Add a video in Evergine Studio](#add-a-video-in-evergine-studio). A behavior on the same entity toggles playback with the space bar, stops it with `S`, and jumps 10 seconds forward with the right arrow.

```csharp
using System;
using System.Diagnostics;
using Evergine.Common.Input;
using Evergine.Common.Input.Keyboard;
using Evergine.Components.Graphics3D;
using Evergine.Framework;
using Evergine.Framework.Graphics;
using Evergine.Framework.Services;
using Evergine.Mathematics;
using Evergine.Runtimes.Video;

public class VideoScene : Scene
{
    protected override void CreateScene()
    {
        var assetsService = Application.Current.Container.Resolve<AssetsService>();

        // Standard effect, lighting off, with a base color texture.
        var material = assetsService.Load<Material>(EvergineContent.VideoMaterial);

        var player = new VideoPlayer()
        {
            VideoPath = "Videos/intro.mp4",
            Autoplay = true,
            Loop = true,
            Volume = 0.8f,
        };
        player.Playing += (s, e) => Trace.WriteLine($"Playing {player.VideoWidth}x{player.VideoHeight}, {player.Duration}");
        player.Error += (s, message) => Trace.TraceError(message);

        Entity screen = new Entity("screen")
            .AddComponent(new Transform3D() { Position = new Vector3(0, 1, 0) })
            .AddComponent(new MaterialComponent() { Material = material })
            .AddComponent(new PlaneMesh() { PlaneNormal = PlaneMesh.NormalAxis.ZPositive, Width = 1.6f, Height = 0.9f })
            .AddComponent(new MeshRenderer())
            .AddComponent(player)
            .AddComponent(new VideoKeyboardControl());

        this.Managers.EntityManager.Add(screen);
    }
}

public class VideoKeyboardControl : Behavior
{
    [BindComponent]
    private VideoPlayer videoPlayer = null;

    [BindService]
    private GraphicsPresenter graphicsPresenter = null;

    protected override void Update(TimeSpan gameTime)
    {
        KeyboardDispatcher keyboard = this.graphicsPresenter.FocusedDisplay?.KeyboardDispatcher;
        if (keyboard == null)
        {
            return;
        }

        if (keyboard.ReadKeyState(Keys.Space) == ButtonState.Pressing)
        {
            if (this.videoPlayer.VideoState == VideoPlayer.VideoStateType.Playing)
            {
                this.videoPlayer.Pause();
            }
            else
            {
                this.videoPlayer.Play();
            }
        }
        else if (keyboard.ReadKeyState(Keys.S) == ButtonState.Pressing)
        {
            this.videoPlayer.Stop();
        }
        else if (keyboard.ReadKeyState(Keys.Right) == ButtonState.Pressing)
        {
            this.videoPlayer.Position += TimeSpan.FromSeconds(10);
        }
    }
}
```

## Play a video from the Internet

Assign the URL to `VideoPath`. The platform streams it, so playback starts before the whole file is downloaded:

```csharp
player.VideoPath = "https://example.com/videos/intro.mp4";
player.Play();
```

On Android the app needs the `INTERNET` permission, on iOS the URL must use https, and on the web the server must allow the page's domain with CORS headers.

## Resume where the user left off

`Position` can be set together with `VideoPath`: the player applies it once the new video is loaded, before it starts playing.

```csharp
player.VideoPath = "Videos/lesson3.mp4";
player.Position = savedPosition;
player.Play();
```

## Known limitations

- **Windows**: Media Foundation converts every video to RGB with the BT.709 color matrix, including SD videos encoded with BT.601, which then show slightly different colors.
- **Windows with Vulkan or OpenGL**, and **Linux**, copy each frame through the CPU, which costs more than on the other platforms with high-resolution videos.
- **Android** needs the Vulkan backend, and **iOS** the Metal backend.

## Upgrade from earlier versions

Earlier versions of `VideoPlayer` decoded with FFmpeg, on Windows only and without sound. The component keeps its name and its properties, so scenes open as before, with these differences:

- The FFmpeg libraries and the `Evergine.Runtimes.Video.Helpers` namespace (`FFmpegBinariesHelper` and the other FFmpeg helpers) are gone, along with the `runtimes\win-x64\native` folder they used.
- `HWDevice` and the `DeviceType` enumeration are obsolete and ignored: each platform picks the hardware decoder itself.
- `Autoplay` raises `Playing` and sets `VideoState`, and a video that ends without `Loop` raises `Stopped`. Code that called `Play()` after `Autoplay` to keep `VideoState` in step can drop that call.
- `Stop()` also works on a paused video.
- The video is drawn into a copy of the entity's material instead of the material itself, so a shared material no longer shows the same video on every screen.
