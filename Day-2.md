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

The final linked file, which is in an executable object code format, is stored in another
file on the system, ready to be run or executed. Under Unix, this file is called a.out by
default.

To subsequently execute the program, all you do is type in the name of the executable
object file. So, the command
a.out
has the effect of loading the program called a.out into the computer’s memory and initiating
its execution.

When the program is executed, each of the statements of the program is sequentially executed in turn.

input - such as value from user
event - such as mouse click
results - output
window - console

IDE - Integrated Development Environment is a windows-based program that allows you to easily manage large software programs, edit files in windows, and compile, link, run, and debug your programs.

IDEs:
On Mac OS X - CodeWarrior and Xcode
Windows - Microsoft Visual Studio
Linux - Kylix
Unix - vi or emacs.

An interpreter analyzes
and executes the statements of a program at the same time.This method usually allows
programs to be more easily debugged. On the other hand, interpreted languages are typically
slower than their compiled counterparts because the program statements are not
converted into their lowest-level form in advance of their execution.

Often BASIC, Java, Unix system’s shell and Python language programmes are interpreted rather than compiled.



# Compiling and Running Your First Program
lowercase and uppercase letters are distinct

step:1
create file using: nano <filename>.c

step:2
in this new file, type out your program
#include <stdio.h>

int main(void)
{
printf("Programming is kickass.\n");
return 0;
}

step3:
^o to write out

step4:
hit enter

step5:
^x to exit



Main nano help text to help me cross reference:

 GNU nano 2.0.6             File: hello.c                       Modified  

#Main nano help text

 The nano editor is designed to emulate the functionality and ease-of-use
 of the UW Pico text editor.  There are four main sections of the editor.
 The top line shows the program version, the current filename being
 edited, and whether or not the file has been modified.  Next is the main
 editor window showing the file being edited.  The status line is the
 third line from the bottom and shows important messages.  The bottom two
 lines show the most commonly used shortcuts in the editor.

 The notation for shortcuts is as follows: Control-key sequences are
 notated with a caret (^) symbol and can be entered either by using the
 Control (Ctrl) key or pressing the Escape (Esc) key twice.  Escape-key
 sequences are notated with the Meta (M-) symbol and can be entered using
 either the Esc, Alt, or Meta key depending on your keyboard setup.  Also,
 pressing Esc twice and then typing a three-digit decimal number from 000
 to 255 will enter the character with the corresponding value.  The
 following keystrokes are available in the main editor window.
 Alternative keys are shown in parentheses:

^G      (F1)            Display this help text
^X      (F2)            Close the current file buffer / Exit from nano
^O      (F3)            Write the current file to disk
^J      (F4)            Justify the current paragraph

^R      (F5)            Insert another file into the current one
^W      (F6)            Search for a string or a regular expression
^Y      (F7)            Move to the previous screen
^V      (F8)            Move to the next screen

^K      (F9)            Cut the current line and store it in the cutbuffer
^U      (F10)           Uncut from the cutbuffer into the current line
^C      (F11)           Display the position of the cursor
^T      (F12)           Invoke the spell checker, if available

^_      (F13)   (M-G)   Go to line and column number
^\      (F14)   (M-R)   Replace a string or a regular expression
^^      (F15)   (M-A)   Mark text at the cursor position
        (F16)   (M-W)   Repeat last search

M-^             (M-6)   Copy the current line and store it in the cutbuffer
M-}                     Indent the current line
M-{                     Unindent the current line

^F                      Move forward one character
^B                      Move back one character
^Space                  Move forward one word
M-Space                 Move back one word
^P                      Move to the previous line
^N                      Move to the next line

^A                      Move to the beginning of the current line
^E                      Move to the end of the current line
M-(             (M-9)   Move to the beginning of the current paragraph
M-)             (M-0)   Move to the end of the current paragraph
M-\             (M-|)   Move to the first line of the file
M-/             (M-?)   Move to the last line of the file

M-]                     Move to the matching bracket
M--             (M-_)   Scroll up one line without scrolling the cursor
M-+             (M-=)   Scroll down one line without scrolling the cursor

M-<             (M-,)   Switch to the previous file buffer
M->             (M-.)   Switch to the next file buffer

M-V                     Insert the next keystroke verbatim
^I                      Insert a tab at the cursor position
^M                      Insert a newline at the cursor position
^D                      Delete the character under the cursor
^H                      Delete the character to the left of the cursor
M-T                     Cut from the cursor position to the end of the file

M-J                     Justify the entire file
M-D                     Count the number of words, lines, and characters
^L                      Refresh (redraw) the current screen

M-X                     Help mode enable/disable
M-C                     Constant cursor position display enable/disable
M-O                     Use of one more line for editing enable/disable
M-S                     Smooth scrolling enable/disable
M-P                     Whitespace display enable/disable
M-Y                     Color syntax highlighting enable/disable

M-H                     Smart home key enable/disable
M-I                     Auto indent enable/disable
M-K                     Cut to end enable/disable
M-L                     Long line wrapping enable/disable
M-Q                     Conversion of typed tabs to spaces enable/disable

M-B                     Backup files enable/disable
M-F                     Multiple file buffers enable/disable
M-M                     Mouse support enable/disable
M-N                     No conversion from DOS/Mac format enable/disable
M-Z                     Suspension enable/disable

^L Refresh        ^Y Prev Page      ^P Prev Line      M-\ First Line
^X Exit           ^V Next Page      ^N Next Line      M-/ Last Line

#Compiling Your Program

So, assume you type Program 3.1 into a file called prog1.c. Next, you need to
compile the program.
Using the GNU C compiler, this can be as simple as issuing the gcc command at the
terminal followed by the filename, like this:
$ gcc prog1.c
$

The dollar sign is your command prompt if you’re compiling your C program from the command line.Your actual command prompt might be some characters other than the dollar sign.

When the compiler compiles and links your program, it creates an executable version of your program. Using the GNU or standard C compiler, this program is called a.out

#Running Your Program

You can now run the executable by simply typing its name on the command line1:
$ a.out
Programming is fun.
$
You can also specify a different name for the executable file at the time the program is compiled. This is done with the –o (that’s the letter O) option, which is followed by the name of the executable. For example, the command line
$ gcc prog1.c –o prog1
compiles the program prog1.c, placing the executable in the file prog1, which can subsequently
be executed just by specifying its name:
$ prog1
Programming is fun.
$ 

If you get an error like this: a.out: No such file or directory, then it probably means the current directory is not in your PATH. You can either add it to your PATH or type the following instead at the command prompt: ./a.out.
