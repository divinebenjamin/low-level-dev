## What I did
- Setup WSL-2 and installed ubuntu
- Updated wsl package
- Installed core development package git, curl, and build-essential (gcc,g++,gdb, make and c >
- Created file structure for Low-Level Software Engineer path
- Created a c file and compiled it. then verified it's return value with "echo $?"

## What I learned
- Compiler flags actually change debuggability
- No printf forces inspection-based thinking
- understood the compiling c and what each flag means
  - gcc -Wall -Wextra -O0 -g main.c -o main
  - gcc: GNU compiler collection command used to compile c
  - -Wall: (Warn All) enables a broad set of useful compilation warnings
  - -Wextra: enables additional not in Wall
  - -O0: disables compiler optimization making compiled code closely match source code and ease debugging
  - -g: generates debug information embedded in the executable to allow GDB (GNU debugger) do it's thing
  - main.c: file to be compiled
  - -o main: specifies the output executable name else it outputs a.out by default.
 
## What was unclear
- Found it hard to understand the flags cause i am used to the simple gcc -o main main.c
- The compilation process of C

## Questions for later
- 


## Extra
Compilation Process
| Phase         | What Happens                                 | Output                              | Why It Matters for Embedded                                                                 |
| ------------- | -------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------- |
| Preprocessing | Handles `#include`, `#define`, `#ifdef`      | Preprocessed C code                 | You see exactly what code the compiler will work with. No surprises from macros or headers. |
| Compilation   | Converts preprocessed C code → assembly      | `.s` file (human-readable assembly) | This is the instruction-level translation. You learn exactly what the CPU will execute.     |
| Assembly      | Converts assembly → machine code             | `.o` object file                    | Object file contains actual CPU instructions, but not yet a full program.                   |
| Linking       | Combines `.o` files + libraries → executable | `.out` or ELF binary                | The program is now ready to run. Linking resolves function calls and memory addresses.      |



Inside the ELF (Executable and linkable format) 
+----------------+  <- start of binary
| .text          | instructions
+----------------+
| .data          | initialized globals/statics
+----------------+
| .bss           | zeroed uninitialized globals/statics
+----------------+
| heap           | dynamic allocation
+----------------+
| stack          | local variables, grows down
+----------------+ <- top of memory
