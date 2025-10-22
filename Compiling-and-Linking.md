The following example illustrates how the Oberon compiler can be used to compile an Oberon module that is then linked using the platform's C compiler to obtain an executable. 

## Preliminaries 

The example makes the following assumptions.

- The symbol files (`*.smb`) of the Oberon Standard Library are located in the `./include` directory.
- The binary (`*.a`, `*.so`, `*.dylib`, `*.dll`, etc.) of the Oberon Standard Library is located in the `./lib` directory.
- The executable of the Oberon compiler (`oberon-lang`) is located in a directory listed in the shell's path environment.

## Example Module

In the example, we will compile the following simple "Hello World" Oberon module given below.

```Oberon
MODULE HelloWorld;
  IMPORT Out;

  CONST
    Message = "Hello World!";

  PROCEDURE PrintLn(str: ARRAY OF CHAR);
  BEGIN
    Out.String(str); Out.Ln
  END PrintLn;

BEGIN
  PrintLn(Message)
END HelloWorld.
```
Save the above code in a file named `HelloWorld.Mod` in the current directory (`.`).

## Compiling the Module

Compile `HelloWorld.Mod` with the following command. 
```
oberon-lang -I./include -fenable-main -c HelloWorld.Mod
```
Note the use of the `-I` compiler option to point to the location of the symbol files of the standard library that is required as the example module imports `Out`. Since we would like to have an executable that can run, we also specify the `fenable-main` option that tells the Oberon compiler to mark the body of the module as the entry point of the program (`_main`). The `-c` option tells the compiler to perform the compilation and assemble steps, generating an object (`*.o` or `*.obj`) file.

## Linking the Module

To link the module and create an executable binary, we use the C toolchain of the platform. Below, we provide example command for Clang, GCC, and Microsoft Visual C.

### Clang (macOS)

Use the following command to link the object file into an executable with Clang.
```
clang HelloWorld.o -o HelloWorld -L./lib -loberon -rpath @executable_path/lib
```
We point Clang to the binary of the Oberon Standard Library using the `-L` and `-l` options. The platform-specific linker option `-rpath` embeds the path to the library in the binary executable relative to its location.

### GCC (Linux)

Use the following command to link the object file into an executable with GCC.
```
gcc HelloWorld.o -o HelloWorld -L./lib -loberon -lm -Wl,-rpath,./lib
```
We point Clang to the binary of the Oberon Standard Library using the `-L` and `-l` options. The platform-specific linker option `-rpath` embeds the absolute path to the library in the binary executable. Note that additionally the `-lm` option is required since the `Math` and `MathL` modules of the standard library build upon the C Standard Library `<math.h>`.

### Microsoft Visual C (Windows)

Use the following command to link the object file into an executable with Microsoft Visual C (i.e., `link.exe`).
```
link.exe HelloWorld.obj /incremental:no /machine:x64 /subsystem:console /nodefaultlib:libcmt lib\oberon.lib msvcrt.lib legacy_stdio_definitions.lib
```
To have `link.exe` in the path environment, execute the above command from the *x64 Native Tools Command Prompt*. In order to execute the resulting binary `HelloWorld.exe`, `oberon.dll` needs to be located in the same directory or in a directory listed in the path environment.
