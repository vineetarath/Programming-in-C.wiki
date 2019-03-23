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

##Understanding Data Types and Constants
a variable declared to be of type int can be used to contain integral values only—that is, values that do not contain decimal places.

The C programming language provides four other basic data types: float, double, char, and _Bool

> declared variable type float - storing floating-
point numbers (values containing decimal places).
> double type - same as type float, only with roughly twice the precision.
> char data type - store a single character:
 - letter a, 
 - the digit character 6, 
 - or a semicolon. 

> _Bool data type - store just the values 0 or 1 - for indicating an on/off, yes/no, or true/false situation.

### Constant:
In C, any number, single character, or character string is known as a constant. 
- the number 58 - constant integer value.
- The character string - "Programming in C is fun.\n" - constant character string.

Expressions consisting entirely of constant values are called constant expressions. 
- expression 128 + 7 - 17
is a constant expression because each of the terms of the expression is a constant value.

But if i were declared to be an integer variable, the expression 128 + 7 – i would not represent a constant expression.

### The Basic Integer Type int
In C, an integer constant consists of a sequence of one or more digits. 
A minus sign - value is negative.
valid examples: 158, –10, and 0 

> No embedded spaces are permitted between the digits,
and values larger than 999 cannot be expressed using commas. 
not valid: 12,000
and must be written as 12000

> Two special formats in C enable integer constants to be expressed in a base other than decimal (base 10). 

> Octal notation - base-8: If first digit of the integer value is a 0 - the integer is taken as expressed in octal notation—that is, in base 8. 
> In that case, the remaining digits of the value must be valid base-8 digits and, therefore, must be 0–7. 
> 050 - to express the value 50 in base 8 in C, which is equivalent to the value 40 in decimal
> octal constant 0177 - decimal value 127 (1 × 64 + 7 × 8 + 7)
> An integer value can be displayed at the terminal in octal notation by using the format characters %o in the format string of a printf statement. 
> In such a case, the value is displayed in octal without a leading zero. 
> The format characters %#o do cause a leading zero to be displayed before an octal value.

> If an integer constant is preceded by a zero and the letter x (either lowercase or uppercase), the value is taken as being expressed in hexadecimal (base 16) notation.
