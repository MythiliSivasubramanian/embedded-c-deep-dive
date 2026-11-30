# C Programming – Basic Foundations

## 1. What is C?

C is a general-purpose, procedural programming language developed by Dennis Ritchie at Bell Labs in the early 1970s.

It is widely used in:
- Operating systems
- Embedded systems
- Device drivers
- Compilers
- Microcontrollers
- System-level software

### Why is C important?

C gives programmers control over how a program uses memory and interacts with hardware.

Unlike many high-level languages, C allows us to work directly with:
- Memory addresses
- Pointers
- Individual bits
- Hardware registers

This makes C particularly useful in embedded systems.

## 2. What is Embedded C?

Embedded C refers to using the C programming language to develop software for embedded systems.

An embedded system is a combination of hardware and software designed to perform a specific task.

Examples:
- Washing machines
- Microwave ovens
- Automotive control units
- Medical devices
- Temperature monitoring systems
- Microcontroller-based applications

### Example

Consider an STM32F407 microcontroller controlling an LED.

The software needs to:
1. Enable the GPIO peripheral clock.
2. Configure a GPIO pin as an output.
3. Set the output pin HIGH.
4. Keep the LED ON.

C allows us to configure the microcontroller's registers and control the hardware.

## 3. C vs. Embedded C

| C Programming | Embedded C |
|---|---|
| General-purpose programming | Hardware-oriented programming |
| Often runs on a computer | Runs on a microcontroller or embedded processor |
| Uses operating-system services when available | May run without an operating system |
| Often uses standard input/output | Often interacts with peripherals and registers |
| Resources may be relatively abundant | Memory and processing resources may be limited |

Embedded C is not a completely different programming language. It is C used in an embedded environment, often with hardware-specific libraries and compiler extensions.

## 4. Structure of a C Program

A basic C program looks like this:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");

    return 0;
}
```

Let's understand each part.

### 4.1 `#include <stdio.h>`

- `#include` is a preprocessor directive.
- `stdio.h` is a standard input/output header file.
- It provides declarations for functions such as `printf()` and `scanf()`.

### 4.2 `int main(void)`

`main()` is the entry point of a hosted C program.

Breakdown:

- `int`: The function returns an integer.
- `main`: The function name.
- `void`: Indicates that the function takes no arguments.

Execution begins at `main()` in a normal hosted C program.

### 4.3 Curly braces `{ }`

Curly braces define a block of code.

```c
int main(void)
{
    // Statements inside the function
}
```

### 4.4 `printf()`

`printf()` displays formatted output.

```c
printf("Hello, World!\n");
```

`\n` represents a newline character.

### 4.5 `return 0;`

Returns the value `0` from `main()`.

In a hosted C environment, this indicates successful program termination.

## 5. How a C Program Is Compiled

A computer cannot directly execute the C source code we write. The source code must be translated into machine instructions.

The typical build process has four stages:

1. Preprocessing
2. Compilation
3. Assembly
4. Linking

### 5.1 Preprocessing

The preprocessor handles directives beginning with `#`.

Examples:

```c
#include <stdio.h>
#define MAX 100
```

It processes header inclusion and macros, producing an expanded source file.

### 5.2 Compilation

The compiler translates the preprocessed C code into assembly language. It also checks the code for errors and may perform optimizations.

### 5.3 Assembly

The assembler converts assembly instructions into machine-code object files.

### 5.4 Linking

The linker combines object files and required libraries to produce the final executable.

### Compilation flow

```text
Source Code (.c)
       |
       v
Preprocessor
       |
       v
Expanded Source Code
       |
       v
Compiler
       |
       v
Assembly Code
       |
       v
Assembler
       |
       v
Object File (.o)
       |
       v
Linker
       |
       v
Executable
```

### How does this relate to STM32?

In an STM32 project, the build process is similar, but the output is generally a firmware image rather than a normal desktop executable.

The toolchain produces files such as:
- `.o` – object files
- `.elf` – executable with debugging information
- `.hex` – Intel HEX firmware image
- `.bin` – raw binary firmware image

The linker also uses a linker script to define how program sections are placed in the microcontroller's memory.

## 6. The `main()` Function

Example:

```c
#include <stdio.h>

int main(void)
{
    printf("Learning C\n");

    return 0;
}
```

Important points:

- A hosted C program must have a `main()` function.
- Execution begins at `main()` in a normal hosted environment.
- Statements inside the function execute sequentially unless control-flow statements change the order.
- `return 0` indicates successful termination in a hosted environment.

### Embedded systems note

In a typical STM32 application, execution starts earlier than `main()`.

The startup code performs initialization, such as setting up the stack and initializing memory sections, before calling `main()`.

The application commonly enters an infinite loop:

```c
int main(void)
{
    // Initialize hardware

    while (1)
    {
        // Main application loop
    }
}
```

The microcontroller generally keeps running this loop rather than terminating like a desktop program.

## 7. Header Files

Header files usually have the `.h` extension.

They contain declarations that can be shared between source files.

Example:

```c
#include <stdio.h>
```

There are two common forms of header inclusion.

### 7.1 Standard or system headers

```c
#include <stdio.h>
```

Used for standard library headers.

### 7.2 User-defined headers

```c
#include "my_header.h"
```

Used for project-specific headers. The compiler searches for them according to its configured include paths.

## 8. `printf()` and `scanf()`

### 8.1 `printf()`

Used to display formatted output.

```c
#include <stdio.h>

int main(void)
{
    int age = 25;

    printf("Age = %d\n", age);

    return 0;
}
```

Common format specifiers:

| Format | Data type |
|---|---|
| `%d` | `int` |
| `%u` | `unsigned int` |
| `%f` | `double` in `printf()` |
| `%c` | `char` |
| `%s` | String |
| `%p` | Pointer |

Note: In `printf()`, a `float` argument is promoted to `double`.

### 8.2 `scanf()`

Used to read formatted input.

```c
#include <stdio.h>

int main(void)
{
    int number;

    printf("Enter a number: ");
    scanf("%d", &number);

    printf("You entered: %d\n", number);

    return 0;
}
```

### Why do we use `&` in `scanf()`?

The `&` operator obtains the address of a variable.

`scanf()` needs the variable's address so that it can store the entered value in that memory location.

For example:

```c
int number;
scanf("%d", &number);
```

Here:
- `number` represents the variable's value.
- `&number` represents its memory address.

We will study pointers and memory addresses in much greater detail later.

## 9. Comments in C

Comments explain code and are ignored by the compiler.

### Single-line comment

```c
// This is a single-line comment
```

### Multi-line comment

```c
/*
   This is a
   multi-line comment
*/
```

Comments should explain why something is done when the reason is not obvious, rather than simply repeating the code.

## 10. Coding Conventions

Good coding practices make programs easier to read, debug, and maintain.

### Recommended practices

1. Use meaningful variable names.
2. Keep indentation consistent.
3. Use comments where they add useful context.
4. Avoid unnecessarily complicated expressions.
5. Keep functions focused on a specific task.
6. Use consistent naming conventions.

Example:

```c
int temperature = 25;
int sensor_value = 100;
```

Meaningful names are better than:

```c
int a = 25;
int x = 100;
```

## 11. Important Revision Points

- C is a general-purpose procedural programming language.
- Embedded C is C used to develop embedded-system software.
- `main()` is the entry point of a hosted C program.
- `#include` is a preprocessor directive.
- Header files contain declarations and other shared definitions.
- `printf()` displays formatted output.
- `scanf()` reads formatted input.
- `&` obtains the address of an object.
- The typical build stages are preprocessing, compilation, assembly, and linking.
- Embedded programs often run continuously rather than terminating.

