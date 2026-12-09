## Volatile in C

1.  [What is volatile?](What_is_volatile)
        - Meaning of the volatile keyword.
        - What it tells the compiler.
        
2. Compiler optimization (basic understanding)
        - What compiler optimization means.
        - Why the compiler may optimize repeated variable reads.
        - How this can cause problems when accessing hardware registers.
        
3. Normal variables vs. volatile variables
        - How the compiler treats normal variables.
        - How it treats volatile variables.
        - Difference in their reads and writes.
        
4. Why do hardware registers require volatile?
        - Hardware can change register values independently of our program.
        - Why the compiler must perform the required register accesses.
        
5. Declaring volatile variables and pointers
        - volatile uint32_t value;
        - volatile uint32_t *ptr;
        - Understanding exactly what is volatile in each declaration.
        
6. How volatile affects register reads and writes
        - Reading using *ptr.
        - Writing using *ptr = value.
        - Why each access matters.
        
7. Apply it to STM32F407 project
        - GPIOA IDR — reading the button state.
        - GPIOD ODR — controlling the LED.
        - EXTI pending register — checking and clearing interrupt flags.
        
### 1. What is volatile: 
volatile is a type qualifier in C. It tells the compiler that a variable's value may change unexpectedly outside the normal flow of the program. Because of this, the compiler must not assume that the value remains unchanged between accesses.

**Example:**
```c
uint32_t button_state = 0; // normal variable
volatile uint32_t button_state = 0; 
```
The 1st line is a normal variable, whose value is controlled by the program. The 2nd line is a volatile variable, its value may change unexpectedly, so the compiler must treat accesses to it as volatile accesses.

**Why is volatile required in embedded systems?
Consider an STM32 GPIO input register.
The sequence is,
1. The user presses or releases the button.
2. The electrical state at the GPIO pin changes.
3. The hardware updates the GPIO input register (GPIOA_IDR).
4. Our program reads the updated register value.
The hardware can change the register value independently of our program.
- The compiler must not assume that the register contains the same value as the previous read.

That's why we use volatile when accessing hardware registers. The register pointer is declared as , ```c volatile uint32_t *GPIOA_IDR;```. The volatile qualifier tells the compiler not to assume that the register value stays unchanged between reads.
 
### 2. Compiler optimization:

What is compiler optimization?

A compiler may improve the generated machine code to make a program faster or smaller, while preserving the program's required behavior. Below is the simple example for compilier optimization. 

**Example 1:**
```c
uint32_t value = 10;

uint32_t result = value + 5;
uint32_t result2 = value + 5;
```
The compiler can recognize that value hasn't changed and reuse the calculation instead of performing it again.

**Example 2:**
```c
uint32_t button_state;

while (button_state == 0)
{
    // Wait until button_state changes
}
```
Assume button_state represents a hardware input register. We expect the program to keep reading the register until its value changes.

However, the compiler may reason:
- button_state is a normal variable.
- Nothing inside this loop changes its value.
- Therefore, its value will remain zero.
- Hence the compiler may read it once and reuse that value.
The compiler may optimize the loop so that it doesn't read the variable again.
The problem: The hardware could update the register when the button is pressed, but the program might not notice because the compiler optimized away repeated reads.

**How does volatile solve this?:**
```c
volatile uint32_t button_state;

while (button_state == 0)
{
    // Wait until button_state changes
}
```
Now the compiler must perform the volatile read each time the condition is evaluated. So, if the hardware changes the register value, the next read can observe the updated value.

-       Normal variable: The compiler may reuse a previously read value when allowed.
-       Volatile variable: The compiler must perform the required volatile read instead of simply reusing a cached value.

### 3. Normal variables vs. volatile variables
Let's compare how the compiler treats each.
**Normal variable:**
```c
uint32_t value = 10;

uint32_t result1 = value;
uint32_t result2 = value;
```
The compiler knows that value is a normal variable and that nothing changes it between these two reads. It may reuse the previously read value instead of reading it again from memory.
**Volatile variable:**
```c
volatile uint32_t value = 10;

uint32_t result1 = value;
uint32_t result2 = value;
```
Here, both reads of value must be performed as volatile accesses. The compiler cannot simply reuse the first read for the second.

|       Normal variable	                                |    Volatile variable      |
|-------------------------------------------------------|---------------------------|
|Compiler may reuse a previous read when allowed        |  Required volatile reads must be performed |
|Writes may be optimized when allowed	                |  Volatile writes must be performed.        |
|Compiler can make assumptions based on normal program behavior	|Compiler must account for externally observable changes and accesses|

**In STM32:**
```c
volatile uint32_t *GPIOA_IDR =
    (volatile uint32_t *)0x40020010;

uint32_t button_state;

button_state = *GPIOA_IDR;
button_state = *GPIOA_IDR;
```
Both assignments read the GPIOA input data register.
The hardware may update this register between the two reads, so we need both reads to actually happen.
**volatile applies to the register being accessed, not necessarily to the pointer variable itself.**

**Example:**
In this declaration,
```c 
volatile uint32_t *GPIOA_IDR;
```
Read it from right to left:
-  * means it is a pointer. So GPIOA_IDR is a pointer variable. 
- uint32_t is the type it points to.
- volatile qualifies the uint32_t value being pointed to.
Therefore, 
-       GPIOA_IDR itself is not volatile.
-       The uint32_t value it points to is volatile.

| Declaration	|       What is volatile? | 
|---------------|-------------------------| 
| volatile uint32_t *ptr;  |	Pointed-to value | 
| uint32_t * volatile ptr; | 	Pointer variable itself | 

For the STM32 Projects (GPIO Polling and External Interrupt), ```c volatile uint32_t *GPIOA_IDR;```is required. Because the hardware can change the register value independently of our program.

- Pointed-to value is volatile: 
The value stored at the memory address (register values) may change unexpectedly. The compiler must perform the required volatile reads and writes.
- Pointer variable itself is volatile: 
The pointer's stored address may change unexpectedly. Basically, here its the address. The compiler must perform the required accesses to the pointer variable itself.

```c
volatile uint32_t *GPIOA_IDR = (volatile uint32_t *)0x40020010;
```
Here:
1. 0x40020010 is the fixed address of GPIOA IDR.
2. GPIOA_IDR stores that address.
3. The register value at that address can change when the button state changes.
4. Therefore, the pointed-to value must be volatile.

### 4. Why hardware registers require volatile:
**4.1 Hardware can change register values independently.**

Consider GPIOA IDR (Input Data Register).
- GPIOA IDR reflects the electrical states of the GPIOA pins.
- When the user presses or releases the B1 button connected to PA0, the electrical state of PA0 changes.
- The hardware updates the corresponding bit in GPIOA IDR.
- The program reads that bit to determine whether the button is pressed.
The important point is that the hardware updates the register, not tghe C program.

**4.2 What happens without volatile?**
Suppose we access the register through a normal pointer:
```c
uint32_t *GPIOA_IDR = (uint32_t *)0x40020010;

while ((*GPIOA_IDR & 1) == 0)
{
    // Wait for button press
}
```
The compiler may assume that the register value doesn't change unexpectedly and optimize repeated reads. Hence, program might not detect the button press correctly.

**4.3 What happens with volatile?:**
```c
volatile uint32_t *GPIOA_IDR = (volatile uint32_t *)0x40020010;

while ((*GPIOA_IDR & 1) == 0)
{
    // Wait for button press
}
```
Now:
- Each evaluation of the condition performs a volatile read of GPIOA IDR.
- The hardware can update the register independently.
- The program can observe the updated value on a subsequent read.

volatile is used for hardware registers because their values can change independently of the program, and the compiler must perform the required register accesses.

