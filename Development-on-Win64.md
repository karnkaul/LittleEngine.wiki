## Windows (x64)

>[Building LittleEngine](Development)

LittleEngine offers a few approaches to set up a toolchain on Win64.

### Requirements
1. (Win 10) [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk) for ninja/MSBuild / Clang/VC++ or [MinGW](http://www.mingw.org/) for MinGW / g++
1. (Optional) [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/) (to use ninja instead of MSBuild)
1. (Optional) [LLVM for Win64](http://releases.llvm.org/download.html) (to use Clang/lld instead of MSVC; [VS LLVM Plugin](https://marketplace.visualstudio.com/items?itemName=LLVMExtensions.llvm-toolchain) will be required if using MSBuild (generating VS solutions))
1. (Optional) [Git bash](https://gitforwindows.org/) / [WSL bash](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to run shell scripts

### Visual Studio Solution
1. Build `ThirdParty`:
    1. If SFML 2.5.1 sources are present, copy the top-level directory to `Source/ThirdParty`. If not, its zip will be downloaded (requires internet) and extracted during CMake generation.
    1. Run CMake on `Source/ThirdParty/CMakeLists.txt` and generate a Visual Studio Solution (eg, at `Project_TP`). To use Clang (plugin required), enter "LLVM" as the Platform Toolset during configuration.
    1. Open the solution and build `ALL_BUILD` in `Debug` and `Release`/`RelWithDebInfo` configurations. 
    1. By this point `_Build/ThirdParty/` should be populated with all libraries and their dependencies (including `ext-libs/libs-msvc-universal`) required by `LittleEngine`.
1. Set up `LittleEngine`:
    1. Run CMake on `Source/CMakeLists.txt` and generate a Visual Studio Solution (eg, at `Project_VS`). To use Clang (plugin required), enter "LLVM" as the Platform Toolset during configuration.
    1. Open the solution and build `ALL_BUILD` / `LEApp`.
    1. Debugging:
        1. Set `LEApp` as the startup project / debugging target. 
        1. Set `Runtime` as the working directory for debugging `LEApp`.
    1. Installing:
        1. Build the `install` target. This will update `RPATH`s for executables and copy them + dependencies into `Runtime`. These executables will be portable.

### Visual Studio CMake (requires Visual Studio 2019+)
1. Build `ThirdParty`:
    1. If SFML 2.5.1 sources are present, copy the top-level directory to `Source/ThirdParty`. If not, its zip will be downloaded (requires internet) and extracted during CMake generation.
    1. Create `Source/ThirdParty/CMakeSettings.json` (use `CMakeSettings.json.template` in the same directory) and edit the environments section, adding paths for build tool, compiler, linker (`ninja`, `clang-cl`, and `lld` are recommended), and build roots for `Debug` and `RelWithDebInfo`.
    1. Open `Source/ThirdParty` using Visual Studio CMake and configure the project (Project > Generate Cache) for each build configuration.
    1. Build `ThirdParty-Debug` and `ThirdParty-RelWithDebInfo` configurations. 
    1. By this point `_Build/ThirdParty/` should be populated with all libraries and their dependencies (eg, `.framework`s for MacOSX) required by `LittleEngine`.
1. Set up `LittleEngine`:
    1. Create `Source/CMakeSettings.json` (use `CMakeSettings.json.template` in the same directory) and edit the environments section, adding paths for build tool, compiler, linker (`ninja`, `clang-cl`, and `lld` are recommended), and build roots for `Debug`, `Develop`, and `Release`.
    1. Build > Build All.
    1. Debugging:
        1. Right-click `CMakeLists.txt` and choose Debug and Launch Settings; this should create/open `Source/.vs/launch.vs.json`: add an entry to the `"type": "default"` configuration: `"currentDir": "C:\\Full\\Path\\To\\Runtime"`. (This sets the debugging working directory for the project.)
    1. Installing:
        1. Build > Install LittleEngine. This will update `RPATH`s for executables and copy them + dependencies into `Runtime`. These executables will be portable.

>*Note: Visual Studio 2017 ships with CMake 3.12, and does not support using a custom CMake binary; `LittleEngine` requires CMake 3.13, so it is not feasible to build it using VS2017 CMake.*

### MinGW
1. Follow the instructions on the [Linux](Development-on-Linux) page, using `MinGW Makefiles` (or `CodeBlocks - MinGW Makefiles`) as the generator.

>*Note: Even without MinGW, Visual Studio need not be used as an IDE: the build tool just has to run `vcvars64.bat` to set up its build environment before calling `ninja` / `MSBuild`; this is how `Runtime/Utils/build_all.bat` works.*
