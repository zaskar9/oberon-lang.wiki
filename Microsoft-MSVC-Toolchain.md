# Using the compiler with the Microsoft MSVC toolchain

The following example assumes that the Oberon LLVM frontend is used to compile the `Sort.Mod` module. Compilation from Oberon source code to a binary executable is accomplished in three steps. First the Oberon LLVM frontend translates the module into the LLVM IR (intermediate representation). Then the LLVM tools `opt` and `llc` are used to optimize LLVM IR and compile it into an object file, respectively. Finally, Microsoft's Incremental Linker is used to link and generate the executable. It is recommended to invoke all commands given below from the *x64 Native Tools Command Prompt for VS 2019* to ensure that the Microsoft build environment is properly initialized.

1. Invoke the Oberon LLVM frontend `oberon-lang` using the following command to translate module `Sort.Mod` to LLVM IR.

   ```
   > oberon-lang --filetype=ll Sort.Mod
   ```

   This will create a new file called `Sort.ll` containing the serialized LLVM IR in textual format.

2. In the next step, the [LLVM Optimizer](http://llvm.org/docs/CommandGuide/opt.html) and [LLVM Static Compiler](https://llvm.org/docs/CommandGuide/llc.html) are used to optimize the LLVM IR and translate it into an object file.

   ```
   > opt -S -O3 Sort.ll | llc --filetype=obj -o Sort.obj
   ```

   In the example above, optimization level `O3` is applied, which performs a preconfigured sequence of LLVM’s optimization or analysis passes. For additional configuration options, please refer to the documentation of `opt` and `llc` linked above.

3. The final step is to link and generate the executable binary from the `Sort.obj` object file. In order to accomplish this, `link` can be used as shown below.

   ```
   > link /nologo Sort.obj /machine:x64 /debug /INCREMENTAL /subsystem:console msvcrt.lib legacy_stdio_definitions.lib
   ```

This creates the `Sort.exe` executable binary that can be invoked from the command line. This example links against the Microsoft Visual C Runtime (`msvcrt.lib`). The library `legacy_stdio_definitions.lib` provides compatibility symbols for most of the functions and data exports that were removed from the Universal CRT as, for example, `printf`. Note that the libraries that need to be passed to the linker depend on which external procedures have been included in the Oberon source module.