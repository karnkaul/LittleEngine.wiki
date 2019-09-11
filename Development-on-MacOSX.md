## MacOSX (x64)

>[Building LittleEngine](Development)

### Requirements
1. Xcode

### Xcode Project
1. Build `ThirdParty`:
    1. If SFML 2.5.1 sources are present, copy the top-level directory to `Source/ThirdParty`. If not, its zip will be downloaded (requires internet) and extracted during CMake generation.
    1. Run CMake on `Source/ThirdParty/CMakeLists.txt` and generate an Xcode Solution (eg, at `Project_TP`).
    1. Open the project and build `ALL_BUILD` in `Debug` and `Release`/`RelWithDebInfo` configurations. 
    1. By this point `_Build/ThirdParty/` should be populated with all libraries and their dependencies (including `ext-libs/libs-osx`) required by `LittleEngine`.
1. Set up `LittleEngine`:
    1. Run CMake on `Source/CMakeLists.txt` and generate an Xcode Solution (eg, at `Project_Xcode`).
    1. Open the project, select a scheme, and build `ALL_BUILD` / `LEApp`.
    1. Debugging:
        1. Set `LEApp` as the debugging target.
        1. Edit Scheme > Run > Options > Use Custom Working Directory => set to `Runtime`.
    1. Installing:
        1. Build the `install` target. This will update `RPATH`s for executables and copy them + dependencies into `Runtime`. These executables will be portable.

>*Note: There isn't much toolchain flexibility on MacOSX, so LittleEngine is only tested using Xcode generators.*
