#Understanding Your First Program

#include <stdio.h>
tells the compiler information about the printf output routine that is used later in the program.

##What is stdio.h???
It means adding header file to your program. stdio.h (standard input output) file contains functions related to the input/output operations like “printf”,”scanf” ,”getc”,”getchar” etc.Here “.h” extension refers to the header file.
  What is #include<stdio.h>? - Quora
  https://www.quora.com/What-is-include-stdio-h

##int main (void)
informs the system that the name of the program is main, and that it returns an integer value, which is abbreviated “int.” 

main - is a special name that indicates precisely where the program is to begin execution
open and close parentheses - immediately following main specify that main is the name of a function.
the keyword void - that is enclosed in the parentheses specifies that the function main takes no arguments (that is, it is void of arguments).

specify precisely what this routine is to perform - by enclosing all program statements of the routine within a pair of curly braces. All program statements included between the braces are taken as part of the main routine by the system

The first statement specifies that a routine named printf is to be
invoked or called.The parameter or argument to be passed to the printf routine is the
string of characters
"Programming is fun.\n"

backslash (\) and the letter n - are known collectively as the newline
character. A newline character tells the system to do precisely what its name implies— that is, go to a new line.Any characters to be printed after the newline character then appear on the next line of the display. In fact, the newline character is similar in concept to the carriage return key on a typewriter.

All program statements in C must be terminated by a semicolon (;).

return 0; - The last statement in main that reads says to finish execution of main, and return to the system a status value of 0.You can use any integer here. Zero is used by convention to indicate that the program completed
successfully—that is, without running into any errors.

Different numbers can be used to
indicate different types of error conditions that occurred (such as a file not being found).
This exit status can be tested by other programs (such as the Unix shell) to see whether
the program ran successfully.

Remember that every C program statement must be terminated by a semicolon.

("The sum of 50 and 25 is %i\n", sum);

C requires that all program variables be declared before they are used in a program.
The declaration of a variable specifies to the C compiler how a particular variable will be used by the program.This information is needed by the compiler to generate the correct instructions to store and retrieve values into and out of the variable. A variable declared as type int can only be used to hold integral values; that is, values without decimal
places.

The program statement
sum = 50 + 25;
reads as it would in most other programming languages:The number 50 is added (as
indicated by the plus sign) to the number 25, and the result is stored (as indicated by the
assignment operator, the equal sign) in the variable sum.

The percent character inside the first argument is a special character recognized
by the printf function.The character that immediately follows the percent sign
specifies what type of value is to be displayed at that point. In the preceding program, the
letter i is recognized by the printf routine as signifying that an integer value is to be
displayed.

Whenever the printf routine finds the %i characters inside a character string, it automatically displays the value of the next argument to the printf routine.

Note that printf also allows you to specify %d format characters to display an integer.This book consistently uses %i throughout the remaining chapters.


The call to the printf routine now contains four arguments. the first
argument, commonly called the format string, describes to the system how the remaining
arguments are to be displayed.The value of value1 is to be displayed immediately following
the display of the characters “The sum of.” Similarly, the values of value2 and
sum are to be printed at the appropriate points, as indicated by the next two occurrences
of the %i characters in the format string.

A comment statement is used in a program to document a program and to enhance its
readability

comments serve to tell the reader
of the program—the programmer or someone else whose responsibility it is to maintain
the program—just what the programmer had in mind when he or she wrote a particular
program or a particular sequence of statements.

/* This program adds two integer values
and displays the results */

2-types: 
A comment can be initiated
by the two characters / and *.This marks the beginning of the comment.These types
of comments have to be terminated.To end the comment, the characters * and / are used
without any embedded spaces. All characters included between the opening /* and the
closing */ are treated as part of the comment statement and are ignored by the C compiler.
This form of comment is often used when comments span several lines in the program.

The second way to add a comment to your program is by using two consecutive
slash characters //.Any characters that follow these slashes up to the end of the line are ignored by the compiler.

A simple
comment statement judiciously inserted at that particular point in the program might
have saved a significant amount of time otherwise wasted on rethinking the logic of the
routine or set of statements.

It is a good idea to get into the habit of inserting comment statements into the program
as the program is being written or typed in.

A comment can not only help you
read through the program, but it can also help point the way to the source of the logic
mistake.

Exercises se notes :)
1. In C, lowercase letters are significant.
2. main is where program execution begins.
3. Opening and closing braces enclose program statements in a routine.
4. All program statements must be terminated by a semicolon.