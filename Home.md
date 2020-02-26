#Welcome!

Welcome to the project wiki of the LLVM frontend for the Oberon programming language. This sentiment is, however, better expressed in terms of a `HelloWorld` program in Oberon itself.

```Pascal
MODULE HelloWorld;

CONST Message = "Hoi Niklaus!\n";

(* Import `printf` function from C <stdio.h> library. *)
PROCEDURE printf(format: STRING; ...): INTEGER; EXTERN;

(* Writes a string value to standard out. *)
PROCEDURE Write(str: STRING);
BEGIN
    printf(str)
END Write;

BEGIN
    Write(Message)
END HelloWorld.
```

On this wiki, you will find information specific to this project such as the documentation of the dialect of Oberon supported by the compiler as well as tutorials on how to compile, install, and use the compiler. General information about the Oberon programming language and its history can be found at the following locations.
- Niklaus Wirth's [Oberon](https://people.inf.ethz.ch/wirth/Oberon/index.html) page
- [Project Oberon](https://www.ethoberon.ethz.ch) page