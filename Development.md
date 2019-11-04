## Building LittleEngine

`LittleEngine` uses some [external libraries](External-Dependencies), which are all set up via `ThirdParty/CMakeLists.txt`, which builds/copies all its outputs to where `LittleEngine` expects them to be.  There are various nested git submodules that connect to related but independent repositories; CMake scripts expose an option: `UPDATE_SUBMODULES` (on by default) which updates all submodules during configuration.

>*`LittleEngine` is (currently) not set up for cross-compilation (eg, iOS / Android); it only supports being built for the target it is being developed on, ie, x64/ARMv8 machines (PCs).*

### Requirements:
1. x64 / ARMv8 multi-threaded target
1. Git submodules (CMake scripts expose an option to turn off auto-updation, at which point it is the developer's responsibility to keep all submodules synchronised)
1. [CMake](https://cmake.org/download/) for the target, preferably using [Ninja](https://ninja-build.org/) and [LLVM](https://llvm.org/)
1. [SFML 2.5.1](https://www.sfml-dev.org/download/sfml/2.5.1/) source / internet access (CMake will download it)
1. (Optional) Bash (native/MinGW/WSL), [Python 3](https://www.python.org/downloads/) (all tools scripts are in Bash/Python)
1. (Optional) Ninja, Clang, and lld are recommended, as `LittleEngine` is developed and built on such a toolset

>*Note: Due to GitHub's limitations with (free) LFS, Runtime Assets have been moved to DropBox since 0.4.4.0.*

### Building
1. Build `LittleEngine` / [`LEDemo`](https://github.com/karnkaul/LEDemo) /custom executable target:
    1. Run CMake on the top-level `CMakeLists.txt` and generate the desired project(s).
    1. Build the generated project(s).
1. Debugging:
   1. Set `Test` / `LEDemo`/ custom executable as the debugging target.


### Platform Instructions
1. [Windows (x64)](Development-on-Win64)
1. [Linux (x64 / ARMv8)](Development-on-Linux)
1. [MacOSX (x64)](Development-on-MacOSX)

>*Note: See [About LittleEngine](About) for more info on adding custom code etc*
