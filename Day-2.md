The program that is entered into the file is known as the source program because it represents the original form of the program expressed in the C language.

Technically speaking, the C compiler normally makes a prepass of the program looking for special
statements. This preprocessing phase is described in detail in Chapter 13,“The Preprocessor.”

Typical errors reported during this phase of compilation might be due to an expression that has unbalanced parentheses (syntactic error), or due to the use of a variable that is not “defined” (semantic error). ...You do not have the right meaning...

Post error removal, the compiler takes each statement of the program and translates it into a “lower” form. On most systems, this means that each statement is translated by the compiler into the equivalent statement or statements in assembly language needed to perform the identical task.

After the program has been translated into an equivalent assembly language program,the next step in the compilation process is to translate the assembly language statements into actual machine instructions.This step might or might not involve the execution of a separate program known as an assembler.

The assembler takes each assembly language statement and converts it into a binary format known as object code, which is then written into another file on the system.This file typically has the same name as the source file under Unix, with the last letter an “o” (for object) instead of a “c”.

After the program has been translated into object code, it is ready to be linked.

The purpose of the linking phase is to get the program into a final
form for execution on the computer.If the program uses other programs that were previously processed by the compiler, then during this phase the programs are linked together. Programs that are used from the system’s program library are also searched and linked together with the object program during this phase.

The process of compiling and linking a program is often called building.