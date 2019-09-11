## Linux (x64 / ARMv8)

>[Building LittleEngine](Development)

### Requirements
1. SFML does not provide pre-built ext-libs for Linux; all [external dependencies](https://www.sfml-dev.org/tutorials/2.5/compile-with-cmake.php) must be installed with their development headers and available in `PATH`, to build `LittleEngine` successfully
1. libstdc++-7 (g++-7)
1. (Optional) ninja, clang, llvm

>*Note: `apt_install_dependencies.sh` can be used on Debian/Ubuntu-like distros to perform an `apt-get install` for all such dependencies; for Arch/Manjaro distros, you'll have to ensure they are present.*

### Ninja / Make / Code::Blocks
1. Build `ThirdParty`:
    1. If SFML 2.5.1 sources are present, copy the top-level directory to `Source/ThirdParty`. If not, its zip will be downloaded (requires internet) and extracted during CMake generation.
    1. Run CMake on `Source/ThirdParty/CMakeLists.txt` and generate `Debug` & `Release`/`RelWithDebInfo` (default) Ninja/Make/CodeBlocks projects. (Edit `CMAKE_BUILD_TYPE` to change defaults.)
    1. Build `ThirdParty` in `Debug` and `Release`/`RelWithDebInfo` configurations. By this point `_Build/ThirdParty/` should be populated with all libraries required by `LittleEngine`.
1. Set up `LittleEngine`:
    1. Run CMake on `Source/CMakeLists.txt` and generate Ninja/Make/CodeBlocks projects using `Debug`, `Develop` (default), and `Release` configurations. (Edit `CMAKE_BUILD_TYPE` to change defaults.)
    1. Build the generated project(s).
    1. Debugging:
        1. If using an IDE like Code::Blocks, set `LEApp` as the startup project / debugging target in the project configuration.
        1. Use / set `Runtime` as the working directory.
    1. Installing:
        1. If using CMake 3.15+, call `cmake --install [IDE_Directory]`; else call `[build_system] install -C [IDE_Directory]`. This will update `RPATH`s for executables and copy them + dependencies into `Runtime`. These executables will be portable.

>*Note: While it is feasible to build and run `LittleEngine` on a Raspberry Pi 4, it is not recommended as the performance is atrocious.*
