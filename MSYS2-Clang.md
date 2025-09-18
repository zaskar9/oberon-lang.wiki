This page provides a tutorial on how to build the LLVM frontend for the Oberon programming language on MSYS2 (Windows) using the CLANG64 toolchain.
The resulting compiler can follow the same usage description for clang on the Apple platform.

[[_TOC_]]

## Prerequisites

Before the Oberon LLVM frontend can be built, the [MSYS2](https://www.msys2.org/) installer need to be downloaded and installed. Open the `clang64.exe` shell in the MSYS2 installation folder.

   ```
   pacman -S git
   pacman -S ninja
   pacman -S mingw-w64-clang-x86_64-python
   pacman -S mingw-w64-clang-x86_64-python-pip
   pacman -S mingw-w64-clang-x86_64-toolchain
   pacman -S mingw-w64-clang-x86_64-boost
   pacman -S mingw-w64-clang-x86_64-cmake
   pip3 install lit [--break-system-packages]
   pip3 install filecheck [--break-system-packages]
   pip3 install sphinx [--break-system-packages]
   pip3 install sphinx_rtd_theme [--break-system-packages]
   ```

## Building the Frontend

   ```
   git clone https://github.com/zaskar9/oberon-lang.git
   cd oberon-lang/
   mkdir build
   cmake -B ./build -S . -G "Ninja" -DCMAKE_BUILD_TYPE=Release
   cmake --build ./build --parallel
   ```

## Running the unit tests

   ```
   cmake --build ./build --target test
   ```

Note that the `lit.exe` and `filecheck.exe` needs to be placed in the `PATH`.