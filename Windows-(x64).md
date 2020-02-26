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
   > .\vcpkg install boost-filesystem:x64-

### Installing LLVM
```
brew install llvm
```

## Building the Frontend

Clone the project repository from GitHub. Start CLion and select `Open` in the welcome dialog. Navigate to the folder to which you cloned the project repository and click `Open`. Once the project is open, build it using the `Build` → `Build Project` menu. Once the build successfully terminates, the `oberon0c` executable can be found in the `cmake-build-debug` or `cmake-build-release` subdirectory.