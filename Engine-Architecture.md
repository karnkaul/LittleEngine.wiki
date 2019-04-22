## Engine
**LittleEngine** uses a simple Job System with a locking queue for executing tasks asynchronously. `JobManager` supports `Game` and `Engine` workers, where the latter are expected to be persistent throughout the session. 

The Engine uses two engine workers/threads: the main thread, that Ticks all entities at a fixed time slice, and a render thread, that runs at the display's refresh rate (via VSYNC) and interpolates between render states to draw entities on screen. Depending on CPU availability, there will be a file logging thread as well, and a number of job workers for gameplay code to delegate tasks to. As an example, asynchronous loading of assets is performed entirely via the job system.

The Engine offers multiple build configurations for debugging / authoring content / public redistribution. It uses an `Entity/Component` architecture for organising gameplay objects, where either can be subclassed. All Entities and Components are spawned and owned at game-time by an active `World`, which can be changed at any time, and any number of `Worlds` can be added to the Engine before running it. Assets are expected to be cooked into a zip archive and will be loaded in-memory at game-time, though non `SHIPPING` builds can directly load assets from the filesystem as well.

>*Note: On `DEBUGGING` builds, `EngineConfig` will load `_config.gd`, which can be used to experiment with default values that will be used for `SHIPPING` builds*

`SFMLAPI` provides wrapper classes for and implementations of SFML libraries, the base `SFPrimitive` drawable class, and all supported `Assets` - `Texture, Sound, Font, Text`. `Music` is streamed directly from the filesystem, thus has no `Asset` derived class for it.

![SFMLAPI-LittleEngine](https://i.imgur.com/NJPZXlp.png)

### Engine Flow
At a high level, LittleEngine runs two "main" threads - the core game/event loop (`LittleEngine/Engine/EngineLoop`) and the render loop (`LittleEngine/Rendering/AsyncRenderLoop`). The game loop ticks at a fixed time slice, set in `EngineConfig`, and although the default behaviour is to launch a render thread, that can be disabled via `EngineConfig` too - note that the game's frame-rate will be exactly equal to its tick rate in that case. `SFPrimitive` is a monolithic class responsible for all low-level drawing, and it keeps two copies of `SFRenderState`, one for the game to modify, and the other as the cache that the renderer uses to interpolate and draw it. `RenderFactory` is the owner and creator of all `SFPrimitive`s and is available globally through `Services`. Once all game `Tick`s have been integrated, `FinishFrame` begins: `RenderFactory` locks the main buffer, destroys any stale primitives, and copies their game states to their render states. 

>*Note: In order to avoid having to lock the primitive collection during game time, `RenderFactory` maintains a `standby` buffer which is moved into the main buffer during `FinishFrame`*

![Engine Flow](https://i.imgur.com/8xbZIWr.png)

Just like a double buffer approach, the main buffer remains inaccessible to both the game and render threads during `FinishFrame`. However, based on tests, swapping states for 3000 `SFPrimitives` in isolation takes <5ms, so the overhead is trivial compared to other operations, in fact is orders of magnitude faster than copying an entire `SFPrimitive` into a typical double buffer; therefore this hybrid architecture. 

![Game / Render lock exchanges](https://i.imgur.com/wTNTnp5.png)
## Gameplay

A `World` is capable of spawning new `Entities` and its subclasses, as well as new `Components` and subclasses, attached to existing `Entities`. The Engine will call `World::Tick(Time dt)` at a fixed time slice, set in `EngineConfig`. `World` will then call `Entity::Tick()` and `Component::Tick()` on all active objects.

A `World` also contains a `UIManager`, which manages a stack of `UIContext` objects. Each `UIContext` can contain numerous `UIElements` (base UI object) `UIWidgets` (navigatable and interactable `UIElements`). There are several existing `UIWidgets` and `UIContexts` ready for use in `GameplayFramework`.

At the end of each `Tick()` cycle, the current state of all primitives will be copied into `GFXBuffer` for the renderer to interpolate between until the next `Tick()`.
>*Gameplay code should only update `SFPrimitive::SFRenderState`, and never directly call `draw()`*

`EngineInput` exposes `bool Callback(const EngineInput::Frame& frame)` for any function to subscribe to. The stack is walked backwards when firing callbacks, and stopped whenever a callback returns `true`.
>*Note: `UIContext` exploits this behaviour by blocking all input when one is active.*

`EngineRepository` is the asset manager and exposes the ability to `T* Load<T>()`, `std::future<T*> LoadAsync<T>()` individual assets, as well as `ManifestLoader* LoadAsync<T>()`.

`EnginePhysics` provides APIs to add Circle / AABB colliders, and for them to receive `OnHit` notifications. `CollisionComponent` integrates with this system.

`EngineService` is a global system-level reference owner and provider, for all code that exists below an existing `World`. `GameManager` is the global gameplay-level reference owner and provider, that is created/destroyed for every `World` that's loaded in/out.

`EngineAudio` can be used to play SFX and music.

![Engine Gameplay](https://i.imgur.com/YuBlvf9.png)

## Debugging
There are a few features that are only compiled for builds with `DEBUGGING` enabled. 
* **Profiler:** Use `PROFILE_START()` and `PROFILE_STOP()` to measure the performance of any part of code within the core `Tick()` loop.
* **Console:** Press the backtick (\`/~) key to bring down the console. Type `help` for more. Add custom commands in `Console::Commands`.
* **Asserts:** Calling `Assert(condition, message)` will display a Windows MessageBox asking whether to break, ignore, or ignore all asserts. 
* **RenderStats:** FPS, Primitive count, etc. Accessible through console.