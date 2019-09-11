### Source Tree
LittleEngine follows a relatively strict directory structure, intended to ease continuous development and contribution. In general, in-source builds are not permitted, and CMake scripts will attempt to detect build subdirectories within `Source` and prevent those configurations from succeeding as well. All unsuccessful CMake configurations leave behind some build artefacts (`CMakeCache.txt` and `CMakeFiles/`), which must be manually deleted in the case of incorrect build directories. 

Directory structure:
```
LittleEngine/
    Source/                   # All source code
        CMake/
        ThirdParty/           # Third Party code
            Include/          # All library headers
            physfs/
            [SFML/]           # Ignored in source tree, built if present
            CMakeLists.txt    # Top level for ThirdParty
        Core
        Engine
        Game
        App
        CMakeLists.txt        # Top level for LittleEngine
    Runtime/                  # Debugging working directory
        GameAssets/           # Assets root directory (subdirectories ignored)
            *.amf             # Cook-time and runtime manifest
        GameMusic/            # Music root directory (not cooked)
        Utils/                # Tools scripts and pre-built libraries
        [GameAssets.cooked]   # Cooked assets (ignored)
    [Project*/]               # IDE directories (ignored)
    [_Build/]                 # Build path for executables, libraries and third party dependencies (ignored)
```

### Sub-projects

A short description of each sub-project / target of `LittleEngine`:

**Project**         | **Description**
--------------------|----------------
**ThirdParty**      | All dependencies that are compiled from source, like PhysicsFS (and SFML).
**Core**            | Core structures and utilities used by all projects.
**Engine**          | All Engine code: Context, Audio, Input, Physics, Renderer, Repository, etc.
**Game**            | All game-specific code, including Model, Framework, and Gameplay.
**App**             | OS-specific application resources and `main()`.


### Build Configurations

Config | MSVCRT | DEBUGGING | SHIPPING | Optimisation | Disk Assets
-------|--------|-----------|----------|--------------|--------------
**Debug**       | CRTd   | True  | False     | Od/O0 |   True
**Develop**     | CRT    | True  | False     | Od/O0 |   True
**Release**     | CRT    | False | True      | O2    |   False

>*(Win64) Note: ThirdParty libraries will be built as Debug/Release according to the CRT being linked with, and the compiler configuration for it must be identical across all projects in LittleEngine (`/MDd` vs `/MD`).*
