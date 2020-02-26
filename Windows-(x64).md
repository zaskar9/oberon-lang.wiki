# Building the Oberon LLVM frontend on Windows (x64)

This page provides a tutorial on how to compile the LLVM frontend for the Oberon programming language on Windows (x64). Since this project uses [CMake](https://cmake.org) to manage its build process, it is recommended to use [Visual Studio 2019](https://visualstudio.microsoft.com/vs/) as this version of Visual Studio provides the most advanced support for CMake projects. Furthermore, it is assumed that the Microsoft toolchain (CL) is used to build the compiler.

## Prerequisites

Before the Oberon LLVM frontend can be built, the [Boost](https://boost.org) libraries (system and filesystem component) and the LLVM Compiler Infrastructure (core libraries and tools) need to be installed. In order to accomplish this, please follow the steps outlined below.

### Installing Boost
It is recommended to use Microsoft's [vcpkg](https://github.com/microsoft/vcpkg) C++ Library Manager for Windows in order to install the required Boost components.

1. Install vcpkg by following the steps below.

   ```
   > git clone https://github.com/Microsoft/vcpkg.git
   > cd vcpkg
   > .\bootstrap-vcpkg.bat
   ```

2. Configure automatic, user-wide integration of libraries managed by vcpkg with Visual Studio 2019.

   ```
   > .\vcpkg integrate install
   ```

2. Use vcpkg to install the required Boost libraries (`system` and `filesystem`).

   ```
   > .\vcpkg install boost-system:x64-windows
   > .\vcpkg install boost-filesystem:x64-windows
   ```

### Installing LLVM

Installing the LLVM Compiler Infrastructure under Windows (x64) requires a bit more work. While it is technically also available through vcpkg, their port (version 8.0.0) is currently outdated. It is therefore recommended to build LLVM from the official project sources. As a prerequisite, make sure that you have a recent version of [CMake for Windows](https://cmake.org/download/) and [Python](https://www.python.org/downloads/windows/) installed on your system. Then build LLVM by following the steps described below.

1. Clone the LLVM project repository from GitHub and create a separate build directory to avoid interfering with the source tree.

   ```
   > git clone https://github.com/llvm/llvm-project.git
   > cd llvm-project
   > mkdir build
   > cd build
   ```

2. Create the Visual Studio 2019 projects for the build targets using CMake. It is recommended to build LLVM in `Debug` mode in order to be later able to also build the Oberon LLVM frontend in `Debug` mode. If you prefer to build LLVM in `Release` mode, set the `CMAKE_BUILD_TYPE` accordingly.

   ```
   > cmake.exe ..\llvm -Thost=x64 -G "Visual Studio 16 2019" -A x64 -DCMAKE_BUILD_TYPE=Debug -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_USE_CRT_DEBUG=MTd -DLLVM_USE_CRT_RELEASE=MT -DLLVM_BUILD_TOOLS=ON -DLLVM_BUILD_EXAMPLES=OFF -DLLVM_BUILD_TESTS=OFF -DLLVM_BUILD_BENCHMARKS=OFF -DLLVM_BUILD_LLVM_DYLIB=OFF -DLLVM_LINK_LLVM_DYLIB=OFF -DLLVM_TEMPORARILY_ALLOW_OLD_TOOLCHAIN=ON
   ``` 

   Note that this command builds the LLVM libraries and tools, but does not build the examples, tests, and benchmarks. The option `LLVM_TEMPORARILY_ALLOW_OLD_TOOLCHAIN=ON` is currently required to enable the build using Visual Studio 2019 (Version 16.4), which is known to miscompile parts of LLVM. Please refer to the LLVM [documentation](https://llvm.org/docs/CMake.html) for detailed explanations of the build options given above.

3. Once the build targets have been created by CMake, LLVM can be built and installed using the following command. Note that the given configuration option needs to match the build type specified in the previous command, i.e., `Debug` in the example given here.

   ```
   > msbuild /m -p:Configuration=Debug INSTALL.vcxproj
   ```

   As a default, this will install the LLVM Compiler Infrastructure into the directory `C:\Program Files (x86)\LLVM`. If you would like to install LLVM to a different directory, consider specifying the `CMAKE_INSTALL_PREFIX` option in Step 2.

## Building the Frontend

Clone the project repository from GitHub. Start CLion and select `Open` in the welcome dialog. Navigate to the folder to which you cloned the project repository and click `Open`. Once the project is open, build it using the `Build` → `Build Project` menu. Once the build successfully terminates, the `oberon0c` executable can be found in the `cmake-build-debug` or `cmake-build-release` subdirectory.