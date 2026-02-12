## What I did
- Learnt how to shange nano indent using "nano ~/.nanorc" and adding the command "set tabsize 4"
- Created a Makefile that compiles and cleans
- Ran the make command and it performed well

## What I learned
- what Makefile is: used by the make utility to define how to compile and link a program form source code
- variables in Makefile "CC = gcc": Embedded rule - Centalized control
- Diffence between .c, .o, and binary file
  - .c: source code in C
  - .o: source file compiled to object file but not linked
  - binary file: object file linked with other objects and headers
- - c flag make gcc compile without linking; creating an object file
- %.o: %.c rule - files ending with .o depends on file with .c if one exists with the same name
- $< and %@ in rule
  - $< => first dpendency (%.c)
  - $@ => target name (%.o)

## What was unclear
- Had difficulty with the Makefile's strictness with tab indentation over whitespaces
- Makefile syntax is a slightly confusing
- The shift from straight .c -> binary to .c -> .o -> binary
- Pattern rule was like speaking spanish to me but
- I still don't fully get the all, and .PHONY concept

## Questions for later
- 


## Extra
- 
