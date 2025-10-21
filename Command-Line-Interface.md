This page details some of the most commonly used command line options supported by the Oberon compiler.

## Version Information

Invoking the Oberon compiler with the `--version` option will print a message similar to the one shown below.
```
oberon-lang version 0.2.0 (build 7e26c00@master)
Target:   aarch64-unknown-linux-gnu
Includes: Boost 1.83.0, LLVM 19.1.1
```
Please provide this information when reporting a bug or issue on GitHub.

## Display Help

Invoking the Oberon compiler with the `--help` option will print the full list of supported command line options.

## Frequently and Not-So-Frequently Used Options

- `-r`, `--run` compiles and runs the given Oberon module. Only one code file can be given in this mode. If the given module imports any other modules, e.g., from the standard library, the `-I`, `-L`, and `-l` options need to be specified as well.
- `-I` specifies the search path where the symbol files (`*.smb`) of included  modules can be found. This option is analogous to C/C++ compiler option `-I` that points to where header files can be found.
- `-L` specifies the search path where the library files containing the compiled code of included modules can be found. This option is analogous to C/C++ compiler option `-L` that points to where libraries can be found.
- `-l` specifies a library that should be loaded by the `--run` (or `-r`) option. Use `-loberon` to load the Oberon Standard Library.
- `-S` only runs the compilation steps. Produces an assembly file in output.
- `-c` only runs compilation and assemble steps. Produces an object file in output.
- `--emit-llvm` emits LLVM bitcode (if used together with option `-c`) or LLVM IR (if used together with option `-S`).
- `-O` set the optimization level: `-O0` for no optimization; rudimentary and randomly selected LLVM analyzer and optimization passes otherwise.
- `--reloc` sets the relocation model model, \ie, the way addresses are assigned for position-independent code.
    - `static`: Generated code will exist at static offsets.
    - `pic`: Generated code will be position-independent. This option needs to be specified explicitly to compile on some Linux distributions.
    - default: Generated code will assume the default for a particular target architecture.
- `-f` **Caution**: There be dragons!
    - `enable-main`: Label the body of the compiled modules with `_main` as an entry point for the linker. This option typically only makes sense when compiling a single module.
    - `enable-extern`: Enable language extension to declare external functions, e.g., from the C Standard Library. The libraries of external functions **must** be added to the library search path of the linker (options `-L` and `-l`).
    - `enable-varargs`: Enable language extension for variadic procedure arguments. This option only makes sense together with `-fenable-extern` as Oberon does not support variadic arguments.
    - `no-init-local-zero`: Switch off zero initializers for local variables, because what could go wrong? Zero initialization is turned on by default. Global variables are always zero initialized.
    - `no-sanitize=all`: Switch off all undefined behavior sanitation, because who does not love to debug segmentation faults? Undefined behavior sanitation is turned on by default.
- `-v`, `--verbose` enable debugging output.

Note that the current version of the Oberon compiler does not support linking. Therefore, one of the `-S`, `-c`, or `-r` options **have to be** specified. To link object files (`*.o` on Linux and macOS, `*.obj` on Windows), use the platform's C compiler with matching `-L` and `-l` options as well as platform-specific linker options.


