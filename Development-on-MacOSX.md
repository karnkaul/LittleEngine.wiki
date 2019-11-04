## MacOSX (x64)

>[Building LittleEngine](Development)

### Requirements
1. Xcode

### Xcode Project
1. Build `LittleEngine` / [`LEDemo`](https://github.com/karnkaul/LEDemo) /custom executable target:
    1. Run CMake on `CMakeLists.txt` and generate an Xcode Solution (eg, at `Project_Xcode`).
    1. Open the project, select a scheme, and build `ALL_BUILD` / `LEApp`.
    1. Debugging:
        1. Set `Test`/`LEDemo`/custom executable as the debugging target.

>*Note: There isn't much toolchain flexibility on MacOSX, so LittleEngine is only tested using Xcode generators.*
