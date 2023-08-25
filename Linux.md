# Building the Oberon LLVM frontend on Linux

This page provides a tutorial on how to compile the LLVM frontend for the Oberon programming language on Linux. Since this project uses [CMake](https://cmake.org) to manage its build process, it is recommended to use the [CLion](https://www.jetbrains.com/clion/) IDE under Linux, which uses `CMakeLists.txt` natively as its project model. Furthermore, it is assumed that the GNU Compiler Collection (GCC) is used to build the compiler.

## Prerequisites

Before the Oberon LLVM frontend can be built, the [Boost](https://boost.org) libraries (system and filesystem component) and the [LLVM](https://www.llvm.org) Compiler Infrastructure (core libraries and tools) need to be installed. It is recommended to use the [Advanced Package Tool (APT)](https://en.wikipedia.org/wiki/APT_(software)) in order to accomplish this.

### Installing Boost
```
sudo apt install libboost-all-dev
```

### Installing LLVM
```
sudo apt install llvm-dev
```

## Building the Frontend

In order to build the LLVM frontend for the Oberon programming language on Linux, follow the steps below.

1. Clone the project repository from GitLab.

   ```
   git clone https://gitlab.inf.uni-konstanz.de/michael.grossniklaus/oberon-lang.git
   ```

2. Start CLion and select `Open` in the welcome dialog. 

3. Navigate to the `oberon-lang` folder to which you cloned the project repository and click `Open`. 

4. Once the project is open, build it using the `Build` → `Build Project` menu. 

Once the build successfully terminates, the `oberon-lang` executable can be found in the `oberon-lang/cmake-build-debug` or `oberon-lang/cmake-build-release` subdirectory.