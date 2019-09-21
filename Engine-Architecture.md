## Engine
**LittleEngine** uses a simple Job System with a locking queue for executing tasks asynchronously. `JobManager` supports `Game` and `Engine` workers, where the latter are expected to be persistent throughout the session. 

The Engine uses two engine workers/threads: the main thread, that Ticks all entities at a fixed time slice, and a render thread, that runs at the display's refresh rate (via VSYNC) and interpolates between render states to draw entities on screen. Depending on CPU availability, there will be a file logging thread as well, and a number of job workers for gameplay code to delegate tasks to. As an example, asynchronous loading of assets is performed entirely via the job system.

The Engine offers multiple build configurations for debugging / authoring content / public redistribution. It uses an `Entity/Component` architecture for organising gameplay objects, where either can be subclassed. All Entities and Components are spawned and owned at game-time by an active `World`, which can be changed at any time, and any number of `Worlds` can be added to the Engine before running it. Assets are expected to be cooked into a zip archive and will be loaded in-memory at game-time, though non `SHIPPING` builds can directly load assets from the filesystem as well.

>*Note: On `DEBUGGING` builds, `GameConfig` will load `_config.gd`, which can be used to experiment with default values that will be used for `SHIPPING` builds*

`SFMLAPI` provides wrapper classes for and implementations of SFML libraries, a `Primitive` drawable abstract class with a hierarchy, and all supported `Assets` - `Texture, Sound, Font, Text`. `Music` is streamed directly from the filesystem, thus has no `Asset` derived class for it.

### Coordinate Spaces
`LittleEngine` uses multiple Cartesian spaces, all of which have their origins in the centre, and +X right / +Y up:

* **Viewport**: size matches the window/context, in pixels
* **World**: height matches `GameConfig::WorldHeight()` on start, width is adjusted to match viewport aspect ratio; this can be changed at game time via the World Camera
* **UI**: size matches `GameConfig::UISpace()` exactly, and remains unchanged throughout a session; if aspect ratio doesn't match `Viewport`'s, the gutters remain black (letterbox)
1. **Overlay**: size matches at least one UI space dimension, the other derived from viewport aspect ratio (full-screen and unchanging with world space, useful for FX)

All spaces and projection APIs are consolidated in `Engine/GFX`. Note that normalised positions are in the range `[-1, 1]`, with `(0, 0)` being the centre.

`PrimitiveFactory` maintains a fixed number of layers in which it populates new `Primitive`s (`Primitive::m_layer` is constant). The renderer draws each layer sequentially; `LayerID::UI` and greater are drawn in UI space, while most other layers are drawn in World space. `Background`, `UnderlayFX` and `OverlayFX` are drawn in Overlay space. When `DEBUGGING`, `LayerID::TopWorld` is drawn in world space.

>*Note: If granular space control per-Primitive is desired over such a hard `LayerID` boundary, do let me know! I'll refactor the renderer.*

### Rendering Pipeline
The core rendering model is for each `Primitive` type to maintain two copies of any state modifiable by gameplay. A particular state variable may itself be a pair, storing two copies of a datatype, for the render loop to interpolate between. The game state is copied into the render state at the end of a game frame via `SwapState()`, and - if an interpolation state - reconciled at the start of the next, via `ReconcileGameState()`. Each `Primitive` issues one draw call; `Quads` can thus be used for batching sprites, like in `ParticleSystem` and `Tilemap`.

Primitive class hierarchy and corresponding render states:
![Primitive Class Hierarchy](https://i.imgur.com/ony0HIr.png)

![Primitive members](https://i.imgur.com/GMoYckr.png)

### Engine Flow
At a high level, LittleEngine runs two "main" threads - the core game/event loop (`LEApp/GameLoop`) and the render loop (`LittleEngine/Renderer/LERenderer`). The game loop ticks at a fixed time slice, set in `GameConfig`, and although the default behaviour is to launch a render thread, that can be disabled via `GameConfig` too - note that the game's frame-rate will be exactly equal to its tick rate in that case (which can be useful when, eg, debugging an object through its frame lifetime, rather than having to set `m_bDEBUG` and conditional breakpoints.) `RenderFactory` is the owner of all `Primitive`s for an `LEContext`. `StartFrame()` reconciles all the `Primtives` and updates the input state machine; once all game `Tick()`s have been integrated, `SubmitFrame()` begins: `RenderFactory` locks the main buffer, destroys any stale primitives, and swaps their states. This is equivalent to a standard double buffer swap, and hence both gameplay and rendering will be blocked until it is complete. Any interpolated state `X` is reflected via a `SetX(T value, bool bImmediate)` API, where passing `immediate=true` will reset the interpolated state to that value. This is useful when initialising objects, otherwise they will interpolate from their identity states to their final states over the next series of `Render()` calls.

>*Note: In order to avoid locking the primitive collection during game time, `RenderFactory` maintains a `standby` buffer which is moved into the main buffer during `SubmitFrame`*

![Engine Flow](https://i.imgur.com/Wgqq8Bj.png)

![Game / Render lock exchanges](https://i.imgur.com/UtcUiTt.png)
## Gameplay

Every active `World` owns a `GameManager` (accessible in game code via `g_pGameManager`), which is capable of spawning new `Entity`s and its subclasses, as well as new `Component`s and subclasses, attached to existing entities. The Engine will call `World::Tick(Time dt)` at a fixed time slice, set in `GameConfig`, which will cascade to `Entity::Tick()` and `Component::Tick()` on all active/enabled game objects. There are several entities and components ready for use in `LEGameFramework`. All entities contain a `Transform` object, which stores and updates a mutable `Matrix3` and provides efficient convenience functions like `SetOrientation()`, caching local values and delaying computation of the final matrix until explicitly requested.

>*Note: expect time dilation and warnings if `Tick()` consistently takes too long; offload heavy work to jobs.*

`GameManager` also owns an instance of `UIManager` (game instance accessible via `g_pGameManager->UI()`), which manages a stack of `UIContext` objects. Each `UIContext` can contain numerous `UIElement`s (base UI object) and `UIWidget`s (navigatable and interactable `UIElement`s). There are several existing widgets and contexts ready for use in `LEGameFramework/UI`.

`LERepository` (application instance accessible via `g_pRepository`) is the asset manager and exposes the ability to `T* Load<T>()`, `std::future<T*> LoadAsync<T>()` individual assets, as well as `ManifestLoader* LoadAsync<T>()`.

`ShaderRepository` (application instance accessible via `g_pShaders`) is the shader manager and exposes the ability to `T* Load<T>()` and compile shaders, and to `T* GetShader()` at game-time.

`LEInput` (game instance accessible via `g_pGameManager->Input()`) exposes `bool Callback(const LEInput::Frame& frame)` for any function to subscribe to. The stack is walked backwards when firing callbacks, and stopped whenever a callback returns `true`. 
>*Note: `UIContext` exploits this behaviour by blocking all input when one is active.*

An `LEInput::Frame` contains APIs to retrieve pressed/held/released keys as well as mouse-pointer/joystick-axis position values. If `Settings.ini` contains a property value for `CUSTOM_INPUT_MAP`, that file will be loaded and the property values in it will be used to override default joystick button bindings.

`CollisionManager` (game instance accessible via `g_pGameManager->Physics()`) provides APIs to add Circle / AABB colliders, and for them to receive `OnHit` notifications. `CollisionComponent` integrates with this system.

`LEContext` (game instance accessible via `g_pGameManager->Context()`) is the core engine context that owns and manages instances of `SFInputHandler`,`SFViewport`, `LEInput`, and `LERenderer`. 

`WorldStateMachine` (instance not directly accessible, owned by `GameLoop`) creates, owns, and switches between active `World`s. 

`GameManager` is the global gameplay-level reference owner and provider, that is created/destroyed for every `World` that's loaded in/out.

`LEAudio` (application instance accessible via `g_pAudio`) can be used to play SFX and music.

![Game Framework](https://i.imgur.com/Ysp2J5u.png)

## Debugging
>*Note: Ensure to set the working directory for the application project (`LEApp`) as `$(ProjectDir)/Runtime`, to debug/run from the IDE.*

There are a few features that are only compiled for builds with `DEBUGGING` enabled. 
* **Asserts:** Calling `Assert(condition, message)` will display a Windows `MessageBox` asking whether to assert (will break instead if `MSVC` debugger is attached), ignore, or ignore all asserts. 
* **Console:** Press the backtick (\`/~) key to bring down the console. Type `help` for more. Custom commands can be added through `Console::Commands`.
* **Tweakables:** Use `TweakX(id, *pTarget)` to create a console variable (accessible through `set`) and to bind its value to `target`. Collider debug shapes, debug profiler, render stats, etc, are toggled/set through `Tweakable`s. `X` can be `Bool`, `S32`, `F32` or `String`.
* **RenderStats:** FPS, Primitive count, etc. Accessible through console `Tweakable`.
* **Profiler:** Use `PROFILE_START()` and `PROFILE_STOP()` to measure the performance of any part of code within the core `Tick()` loop. (If multiple `Tick()`s occur within a game frame cycle, the profiler will naturally display the time delta between the last calls to `Start()` / `Stop()`.) The profiler is toggled through a console `Tweakable`.
