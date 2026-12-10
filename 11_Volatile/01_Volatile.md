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
volatile uint32_t volatile_button_state = 0; 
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

**Example**
Suppose what if when volatile is used for GPIOA IDR but not used for GPIOD ODR. GPIOA IDR reads the button state, while GPIOD ODR controls the LED.

Why should GPIOD ODR also be declared volatile, even though the program is the one writing to it?

GPIOA IDR and GPIOD ODR serve different purposes:
- GPIOA IDR: We read it to detect the button state. volatile ensures the required reads happen.
- GPIOD ODR: We write to it to control the LED. volatile ensures the required writes happen.
```c
volatile uint32_t *GPIOA_IDR =
    (volatile uint32_t *)0x40020010;

volatile uint32_t *GPIOD_ODR =
    (volatile uint32_t *)0x40020C14;

while (1)
{
    if (*GPIOA_IDR & (1 << 0))
    {
        *GPIOD_ODR |= (1 << 12);
    }
    else
    {
        *GPIOD_ODR &= ~(1 << 12);
    }
}
```

When the button is pressed:
1. Read GPIOA IDR.
2. The condition becomes true.
3. Write to GPIOD ODR to turn on the LED.
When released:
1. Read GPIOA IDR again.
2. The condition becomes false.
3. Write to GPIOD ODR to turn off the LED.

Without volatile, the compiler may optimize away or alter required hardware register accesses. Consequently, the LED may not respond correctly to the button state.


##### 5. Declaring volatile variables and pointers
```c
volatile uint32_t value;
volatile uint32_t *ptr;
```
**volatile uint32_t value;**
- value is a normal variable in terms of how it is declared and stored. Its type is volatile uint32_t.
- The compiler must perform the required volatile reads and writes.
- It cannot simply eliminate a required volatile write or reuse a previous read instead of performing a new one.

**volatile uint32_t *ptr;**
- ptr stores a memory address.
- *ptr accesses the value at that address.
- That pointed-to value is volatile. The compiler must treat accesses to the value pointed to by ptr as volatile accesses.
- The pointer variable itself is not volatile.

**Example:**
```c
volatile uint32_t *ptr =
    (volatile uint32_t *)0x40020010;
```

| Expression    | Meaning                         | 
|---------------|---------------------------------| 
| ptr	        | Stores the address of GPIOA IDR |  
| *ptr	        | Accesses the 32-bit GPIOA IDR register | 
| volatile	| Requires the register accesses to be treated as volatile accesses| 

#### How volatile affects register reads and writes:
Considering GPIOA IDR and GPIOD ODR from STM32F407,
**6.1 Reading a hardware register:**
```c
volatile uint32_t *GPIOA_IDR =
    (volatile uint32_t *)0x40020010;

uint32_t button_state = *GPIOA_IDR;
```
1. GPIOA_IDR holds the address 0x40020010.
2. *GPIOA_IDR dereferences the pointer.
3. The processor reads the 32-bit value at that address.
4. The value is copied into button_state.

```text
                GPIOA_IDR
        Pointer stores address
                0x40020010
                    | 
                    | 
                    v
           Dereference: *GPIOA_IDR
         GPIOA IDR hardware register
        Current 32-bit register value
                    | 
                    | 
                    v
                button_state
        Stores the value read from the register
        
```
Every time the statement button_state = *GPIOA_IDR; executes, a volatile register read must be performed.

**6.2 Writing to a hardware register:**
```c
volatile uint32_t *GPIOD_ODR =
    (volatile uint32_t *)0x40020C14;

*GPIOD_ODR |= (1U << 12);
```
1. GPIOD_ODR holds the address 0x40020C14.
2. *GPIOD_ODR accesses the register at that address.
3. The processor reads the current ODR value. Performs a bitwise OR with bit 12 set to 1.
4. Writes the resulting value back to ODR.

The volatile qualifier ensures that the required hardware register write is performed.

**Why is volatile important in ODR?***
Because |= involves both a read and a write:
- The compiler must perform the volatile register read.
- The compiler must perform the volatile register write.
This is called a read-modify-write operation.

Similarly, to turn off the LED, *GPIOD_ODR &= ~(1U << 12);. This clears bit 12 while preserving the other bits.

#### 7. Apply it to STM32F407 project
GPIOA IDR: reading the button state and GPIOD ODR : controlling the LED are discussed above. 

**EXTI Pending Register (EXTI_PR):**
The EXTI Pending Register (EXTI_PR) indicates whether an external interrupt event has occurred on an EXTI line.

For my STM32F407 project:
- PA0 is connected to EXTI0.
- When the configured interrupt edge occurs, hardware sets bit 0 in EXTI_PR.
- Program can read this register to check whether EXTI0 has a pending interrupt.
- Must clear the pending flag after handling the interrupt.

**Why does EXTI_PR require volatile?**
The hardware can set the pending flag independently of program. Therefore, the compiler must perform the required register reads so program can observe the current pending status. We also need the required write to clear the pending flag.

**Accessing EXTI_PR using a pointer** The EXTI peripheral base address is 0x40013C00. The PR register offset is 0x14. Hence, 0x40013C00 + 0x14 = 0x40013C14. 

A pointer to this register can be declared as,
```c
volatile uint32_t *EXTI_PR =
    (volatile uint32_t *)0x40013C14;
```

Here,
- EXTI_PR stores the address of the pending register.
- *EXTI_PR accesses the 32-bit pending register.
- volatile ensures the required register accesses are performed.

**Reading the pending flag:**

```c uint32_t pending = *EXTI_PR;``` This reads the current value of the EXTI pending register.

To check whether EXTI0 is pending,
```c
if (*EXTI_PR & (1U << 0))
{
    // EXTI0 pending flag is set
}

```
**Clearing the pending flag*** ```c EXTI_PR = (1U << 0);``` This writes 1 to bit 0, clearing the EXTI0 pending flag.
The EXTI pending register uses write-one-to-clear (W1C) behavior.
- Writing 1 clears the corresponding pending flag.
- Writing 0 leaves the corresponding pending flag unchanged.
Hence, do not use |= to clear the pending flag. 

Example, avoid, ```c *EXTI_PR |= (1U << 0);  // Incorrect for clearing EXTI0```. This performs a read-modify-write operation and may inadvertently clear other pending flags that were already set.

**Summary:**

| Register	| Purpose	                        | Why volatile?                               | 
|---------------| --------------------------------------|---------------------------------------------| 
| GPIOA IDR	| Read button state                     | Hardware changes register value             | 
| GPIOD ODR	| Control LED	                        | Register writes produce hardware effects    | 
| EXTI PR	| Check and clear interrupt flags	| Hardware sets flags; software clears them   | 