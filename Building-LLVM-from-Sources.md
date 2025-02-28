Using the Microsoft C++ Library Manager (`vcpkg`) is the simplest way to install LLVM on Windows (x64). There are, however, some scenarios in which it may be required to build LLVM from source manually. 
* `vcpkg` will always compile and install both the release and the debug version of LLVM in parallel, which requires a significant amount of free hard-disk space during compilation. 
* It typically takes a while before a new release of LLVM is integrated into the `vcpkg` distribution. 
* As of February 2025, `vcpkg` does not support LLVM under Windows on ARM64.

Should any of these scenarios apply, follow the following steps to build and install LLVM from the official project sources. 

1. Make sure that you have a recent versions of the following software installed.

* [Visual Studio Community Edition](https://visualstudio.microsoft.com/vs/community/) with _Desktop development with C++_ and _C++ CMake tools for Windows_
* [Git for Windows](https://git-scm.com/downloads/win)
* [CMake for Windows](https://cmake.org/download/) 
* [Python](https://www.python.org/downloads/windows/)

2. Clone the LLVM project repository from GitHub and create a separate build directory to avoid interfering with the source tree.

   ```
   git clone https://github.com/llvm/llvm-project.git
   ```
   ```
   cd llvm-project
   ```
   ```
   git checkout <version>
   ```

   Replace `<version>` with the desired LLVM version tag (e.g., `releases/19.x`)

3. Create the Visual Studio projects for the build targets using CMake.

   ```
   mkdir build
   ```
   ```
   cd build
   ```
   ```
   cmake ..\llvm -G "Visual Studio 17 2022" -A <arch> -DCMAKE_INSTALL_PREFIX="C:/LLVM" -DLLVM_TARGETS_TO_BUILD=<target> -DLLVM_BUILD_TOOLS=ON -DLLVM_BUILD_EXAMPLES=OFF -DLLVM_BUILD_TESTS=OFF -DLLVM_BUILD_BENCHMARKS=OFF -DLLVM_BUILD_LLVM_DYLIB=OFF -DLLVM_LINK_LLVM_DYLIB=OFF
   ```

   This command creates a multi-config build that can switch between Debug, Release, and other configuration. It will build the LLVM libraries and tools, but does not build the examples, tests, and benchmarks. The binaries will be installed to `C:\LLVM`.

   Replace `<arch>` with the architecture the build runs on, i.e., `x64` or `ARM64`. Also replace `<target>` with the LLVM target that should be build, i.e., `X86` or `AArch64`. 

   To enable the build using Visual Studio 2019 (Version 16.4) and before, the option `LLVM_TEMPORARILY_ALLOW_OLD_TOOLCHAIN=ON` is required. Building LLVM as a dynamic library under Windows is not supported using the MSVC toolchain. Please refer to the LLVM [documentation](https://llvm.org/docs/CMake.html) for detailed explanations of the build options given above.

4. Once the build targets have been created by CMake, LLVM can be built and installed using the following command. Note that the given configuration option needs to match the build type specified in the previous command, i.e., `Debug` in the example given here.

   ```
   msbuild /m -p:Configuration=Debug INSTALL.vcxproj
   ```

   As a default, this command will install the LLVM Compiler Infrastructure into the `C:\Program Files (x86)\LLVM` directory. As a consequence, the command prompt from which the command is run needs elevated privilege as, otherwise, it cannot write to that directory. If you would, therefore, like to install LLVM to a different directory, consider specifying the `CMAKE_INSTALL_PREFIX` option in Step 2.