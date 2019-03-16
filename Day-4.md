# Ch 4: Variables, Data Types, and Arithmetic Expressions

Early computer programmers had the onerous task of having to write their programs in the binary language of the machine they were programming. This meant that computer instructions had to be hand-coded into binary numbers by the programmer before they could be entered into the machine. Furthermore, the programmer had to explicitly assign and reference any storage locations inside the computer’s memory by a specific number or memory address.

Today’s programming languages allow you to concentrate more on solving the particular problem at hand than worrying about specific machine codes or memory locations. They enable you to assign symbolic names, known as variable names, for storing program computations and results. A variable name can be chosen by you in a meaningful way to reflect the type of value that is to be stored in that variable.

The C language allows data types other than just integers to be stored in variables as well, provided the proper declaration for the variable is made before it is used in the program. Variables can be used to store floating-point numbers, characters, and even pointers to locations inside the computer’s memory.

rules for forming variable names: 
1. They must begin with a letter or underscore ( _ ) 
2. and can be followed by any combination of letters (upper- or lowercase), underscores, or the digits 0–9.

Valid:
sum
pieceFlag
i
J5x7
Number_of_moves
_sysflag

Invalid:
sum$value ------> $ is not a valid character.
piece flag ------> Embedded spaces are not permitted.
3Spencer ------> Variable names cannot start with a number.
int  ------> int is a reserved word.

In general, any name that has special significance to the C compiler cannot be used as a variable name.

upper- and lowercase letters are distinct in C - Therefore, the variable names sum, Sum, and SUM each refer to a different variable.

variable names can be as long as you want, although only the first 63 characters might be significant, and in some special cases, only the first 31 characters might be significant.

Pick names that reflect the intended use of the variable