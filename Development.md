## Building LittleEngine

`LittleEngine` uses some [external libraries](External-Dependencies), which are all bundled together as a standalone CMake project in `Source/ThirdParty/CMakeLists.txt`, which builds all its outputs to where `LittleEngine` (`Source/CMakeLists.txt`) will expect them to be. Thus, for first-time builds, the workflow is to first set up and build `ThirdParty`, and then build `LittleEngine`. Subsequent builds only warrant a regeneration of the `LittleEngine` CMake project. 

`ThirdParty` is not integrated as a subproject of `LittleEngine` for these main reasons:
1. Build configurations: `ThirdParty` libraries use standard `Debug` and `Release` (or `RelWithDebInfo`) configurations, whereas `LittleEngine` uses multiple configurations with `Release` libs. Having separate projects allows reuse of existing (built) libs across all of them.
1. Build once and forget: decoupling the two projects eliminates redundant rebuilds of `ThirdParty`.
1. Faster and modular CI: `ThirdParty` outputs can be cached to speed-up subsequent containerised builds / need only be built once for local CI builds.

>*`LittleEngine` is (currently) not set up for cross-compilation (eg, iOS / Android); it only supports being built for the target it is being developed on, ie, x64/ARMv8 machines (PCs).*

### Requirements:
1. x64 / ARMv8 multi-threaded target
1. Git submodules (CMake scripts expose an option to turn off auto-updation, at which point it is the developer's responsibility to keep all submodules synchronised)
1. [CMake](https://cmake.org/download/) for the target, preferably using [Ninja](https://ninja-build.org/) and [LLVM](https://llvm.org/)
1. [SFML 2.5.1](https://www.sfml-dev.org/download/sfml/2.5.1/) source / internet access (CMake will download it)
1. (Optional) Bash (native/MinGW/WSL), [Python 3](https://www.python.org/downloads/) (all tools scripts are in Bash/Python)
1. (Optional) Ninja, Clang, and lld are recommended, as `LittleEngine` is developed and built on such a toolset

>*Note: Due to GitHub's limitations with (free) LFS, Runtime Assets have been moved to DropBox since 0.4.4.0.*

### First Build
1. Build `ThirdParty`
    1. CMake: generate a project using `Source/ThirdParty/CMakeLists.txt`
    1. Build `Debug` and `Release`/`RelWithDebInfo`
1. Build `LittleEngine`
    1. CMake: generate a project using `Source/CMakeLists.txt`
    1. Build / install (copies executable and libraries to `Runtime`)
1. Run `LittleEngine`
    1. Set working directory to `Runtime`
    1. Download [Runtime Assets](https://www.dropbox.com/sh/ygwprt87nr4sigm/AABKD-84WKMNXtyM4LNcnH3ca?dl=0), extract and merge `GameAssets` and `GameMusic` into `Runtime`. (Asset manifests are version controlled and can differ per branch; they are not included in this archive.)
    1. Debug/run the built/installed executable

### Subsequent Builds
1. If changed, extract and merge [Runtime Assets](https://www.dropbox.com/sh/ygwprt87nr4sigm/AABKD-84WKMNXtyM4LNcnH3ca?dl=0) into `Runtime`
1. CMake: update/regenerate the project(s) built using `Source/CMakeLists.txt`
1. Build / install (copies executable and libraries to `Runtime`)

### Platform Instructions
1. [Windows (x64)](Development-on-Win64)
1. [Linux (x64 / ARMv8)](Development-on-Linux)
1. [MacOSX (x64)](Development-on-MacOSX)

>*Note: See [About LittleEngine](About) for more info on adding custom code etc*
