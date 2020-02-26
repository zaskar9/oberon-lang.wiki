# Building the Compiler on macOS

This page provides a tutorial on how to compile the LLVM frontend for the Oberon programming language. Since this project uses [CMake](https://cmake.org) to manage its build process, it is recommended to use the [CLion](https://www.jetbrains.com/clion/) IDE under macOS, which uses `CMakeLists.txt` natively as its project model. Furthermore, it is assumed that the Xcode toolchain (Apple clang) is used to build the compiler.

## Prerequisites

