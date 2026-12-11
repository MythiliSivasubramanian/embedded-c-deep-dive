## Fixed-Width Integer Types in C

Topics:
1. Why fixed-width integer types are needed in embedded systems.
2. <stdint.h> and its purpose.
3. Unsigned types: uint8_t, uint16_t, uint32_t, uint64_t.
4. Signed types: int8_t, int16_t, int32_t, int64_t.
5. Signed and unsigned ranges.
6. Unsigned overflow and wraparound.
7. Why GPIO registers use uint32_t.
8. Why matching the register width matters.
9. The U suffix and bit-mask operations.

### Why fixed-width integer types are needed in embedded systems.

In C, some of the most common data types are,

```text
char
short
int
long
float
double
```
However, their sizes are not guaranteed to be the same across all platforms and compilers. For example, the size of int can vary depending on the system. In embedded programming, often worked directly with hardware registers. And these registers have specific widths, such as 8 bits, 16 bits or 32 bits. Hence, integer types whose widths are explicitly defined is required. 

And thus, C provides fixed-width integer types through the stdint.h header. ie, ```c #include <stdint.h>```.

Example:

| Data type	 | Width	| Size     | 
|------------|----------|----------| 
| uint8_t	 | 8 bits	| 1 byte   |  
| uint16_t	 | 16 bits	| 2 bytes  | 
| uint32_t	 | 32 bits	| 4 bytes  | 
| uint64_t	 | 64 bits	| 8 bytes  | 

Here,
- u means unsigned.
- int means integer.
- The number indicates the bit width.
- _t is a naming convention used for these types.

uint32_t is an unsigned integer type that is exactly 32 bits wide, when the implementation provides that type. In STM32F407VG, GPIO registers are 32 bits wide. Hence, uint32_t fixed-width integer type would be appropriate for representing a GPIO register. 

### Unsigned vs signed integer types:
Fixed-width integer types are available in both unsigned and signed versions.

| Unsigned	| Signed	| Width     | 
|-----------|-----------|-----------| 
| uint8_t	| int8_t	| 8 bits    | 
| uint16_t	| int16_t	| 16 bits   | 
| uint32_t	| int32_t	| 32 bits   | 
| uint64_t	| int64_t	| 64 bits   | 

-   Unsigned (uint) stores zero and positive values.
-   Signed (int) stores negative, zero and positive values.

| Type	    | Minimum	| Maximum | 
|-----------|-----------|---------| 
| uint8_t	| 0	        | 255     | 
| int8_t	| -128	    | 127     | 

The reason is that signed integers use one bit as part of their signed representation (modern C implementations use two's complement).

**Example 1 :**
```c
uint8_t value = 255;
value = value + 1;
```

-   Range of uint_8 is 2<sup>8</sup> = 256. Being unsigned, only positive numbers and 0. No negative numbers. So 256 - 1(because of 0) = 255. Range = 0 to 255
-   value = value + 1; 255 + 1 = 256 which is out of range. 
In this case,  in C, unsigned integer arithmetic wraps around modulo 2<sup>8</sup>.
-   Therefore, 256 mod 2<sup>8<7sup> = 256 mod 256 = 0. 
-   So the final value after value = value + 1; is 0. 

In STM32, bit masks and register values often use unsigned integer types because often worked with individual bits and fixed-width register fields.

**Example 2 : Signed integer ranges**
For int8_t, 
-   Total number of possible bit patterns: 2<sup>8</sup> = 256 
-   In modern C, signed integers use two's complement representation.
-   The range is, -2<sup>7</sup> to +(2<sup>7</sup> - 1) = -128 to +127. The negative side has one extra value because zero is included.
-   The most significant bit (MSB) indicates the sign in the usual two's complement interpretation, but the representation is not simply a sign bit plus seven magnitude bits.

|   Type	        |Minimum        |  Maximum       | Formula                                      |
|---------------|-------------------|----------------|----------------------------------------------|
|   uint8_t	    |   0	            |  255           | 2<sup>8</sup> - 1                            |
|   int8_t	    | -128	            |  127           | -(2<sup>7</sup>) to +(2<sup>7</sup> - 1)     |
|   uint16_t    |	0	            |  65,535        | 2<sup>16</sup> - 1                           | 
|   int16_t	    | -32,768	        | 32,767         | -(2<sup>15</sup>) to +(2<sup>15</sup> - 1)   | 
|   uint32_t	|   0	            | 4,294,967,295  | 2<sup>32</sup> - 1                           |
|   int32_t	    | -2,147,483,648    | 2,147,483,647  | -(2<sup>31</sup>) to +(2<sup>31</sup> - 1)   |

### Why uint32_t instead of int32_t for GPIO registers:
A GPIO register contains 32 bits, and individual bits are frequently manipulated using bitwise operations. If bit 31 of a GPIO register is set, what is the hexadecimal value of that bit? 

A 32-bit register has 8 hexadecimal digits because each hexadecimal digit is equivalent to 4 binary bits.
```text
Binary:      1000 0000 0000 0000 0000 0000 0000 0000
Hexadecimal:    8    0    0    0    0    0    0    0
               0x80000000
```
Each hexadecimal digit represents 4 bits.
- Bit 31 = 1
- Bits 30 down to 0 = 0
- The leftmost hexadecimal digit is 8, representing binary 1000.
Therefore, 1 << 31 = 0x80000000

GPIO registers are 32-bit registers and bitwise operations  are used to set, clear and check individual bits. Example, GPIOA -> ODR |= (1U << 31); sets the bit 31 while preserving other bits.

Generally uint32_t is used for memory-mapped hardware registers instead of int32_t because,
1. Hardware registers are collections of bits and need to manipulate all 32 bits, including bit 31.
3. Generally register contents are interpretted as unsigned bit patterns and not as signed numerical values.
4. Unsigned arithmetic avoids signed-overflow issues when working with register values.
**Example:**
```c
uint32_t register_value = 0x80000000;
```
This represents a valid positive unsigned value , ie 0x80000000 in decimal is 2,147,483,648 and is within the range of uint32 (range: 4,294,967,295)

The same bit pattern interpreted as int32_t represents a negative number. It doesnt fall with the range  2,147,483,647 and hence represents a negative number.

In embedded programming, uint32_t is commonly used for 32-bit hardware registers because registers are manipulated as unsigned bit patterns. Signed integer types are still used when the application requires negative and positive values.

### Why does choosing the correct integer width matter:
Consider these three declarations,
```c
uint8_t  value8;
uint16_t value16;
uint32_t value32;
```
They occupy different amounts of memory,
| Type	    | Width	    | Memory  |
|-----------|-----------|---------|
| uint8_t	| 8 bits	| 1 byte  |
| uint16_t	| 16 bits	| 2 bytes |
| uint32_t	| 32 bits	| 4 bytes | 
The type determines how many bits are available to represent the value. Example,
```c
uint8_t value = 255;
value = value + 1;
```
The result wraps around to zero when converted back to uint8_t. But,
```c
uint16_t value = 255;
value = value + 1;
```
The result is 256 because it fits within the uint16_t range.

In STM32 GPIO registers are 32 bits wide. Hence peripheral structure uses. uint32_t,
```c
typedef struct
{
    volatile uint32_t MODER;
    volatile uint32_t OTYPER;
    volatile uint32_t OSPEEDR;
    volatile uint32_t PUPDR;
    volatile uint32_t IDR;
    volatile uint32_t ODR;
    volatile uint32_t BSRR;
    volatile uint32_t LCKR;
    volatile uint32_t AFR[2];

} GPIO_TypeDef;
```
Each register member occupies 4 bytes, matching the register width. This is important because the structure member offsets must match the hardware register addresses.

Suppose when a GPIO register is incorrectly declated as ```c volatile uint16_t MODER;``` isntead of ```c  volatile uint32_t MODER; ```, then there could be  two problems, 
1. Access width: A 16-bit member cannot represent or access the complete 32-bit register value.
2. Structure layout: The member occupies only 2 bytes instead of 4. This shifts subsequent structure members to incorrect offsets unless padding is added.


For example, the actual OTYPER offset is 0x04, but with a 2-byte MODER member followed immediately by OTYPER, its offset would become 0x02. That would make our peripheral structure incorrect.

Hence always use a data type that matches the hardware register width when defining memory-mapped peripheral structures. 

### The stdint.h header file:

C provides fixed-width integer types through the standard header file , ```c #include <stdint.h>```. And this head defines the types like uint8_t, uint16_t, uint31_t, uint64_t, int8_t, int16_t, int31_t, int64_t. 

Without including stdint.h, the compiler may not recognize these type names. stdint.h is a standard C header.
- stdint.h -> provides fixed-width integer types.
- CMSIS -> provides STM32-specific peripheral definitions and access.
- stdint.h can be used even without CMSIS, since they are not related or dependent. 

### The U suffix in C:
In the expressions like 1U << 31, the U suffix tells the compiler that the integer constant is unsigned. 1U -> integer constant with an unsigned integer type (unsigned int) which is 32 bits or 4 bytes.

#### Why 1U is used for register operations?
Example : 1U << 31 is to shift 1 31 times left. Starting with 00000000 00000000 00000000 00000001, siffting 31 times left.After shifting left by 31 positions, 10000000 00000000 00000000 00000000 and in hexadecimal, it is 0x80000000. 

Using 1U makes the left operand unsigned, which is important when performing bitwise operations on unsigned register values.

**Example 1:**
```c
GPIOA -> ODR |= (1U << 12);
GPIOA -> ODR &= ~(1U << 12);
```
- First expression: sets bit 12.
- Second expression: clears bit 12.
- 1U ensures the mask is formed using unsigned arithmetic.
The U suffix does not change the number of bits in the hardware register. It specifies the type of the integer constant.

**Example 2:** What is the difference between these two declarations?
```c
uint32_t value1 = 1;
uint32_t value2 = 1U;
```
What is the difference between these two declarations? 
-   Both variables contain 1.
-   The difference is in the type of the constant on the right-hand side:
-   uint32_t value1 = 1; 1 is the integer 
-   uint32_t value2 = 1U;   1U is an unsigned int
**Both values are converted to uint32_t when assigned.** Then why use 1U? To make the constant unsigned from the beginning, which is useful when creating bit masks and shifting bits in hardware register operations. The reason is not the assignment. It is what happens before the assignment, during the bitwise operation. Consider these two expressions,
```c
uint32_t mask1 = (1 << 31);
uint32_t mask2 = (1U << 31);
```
**Expression 1: (1 << 31)**
- 1 has type int (32-bit signed on STM32).
- Shifting a signed int into its sign bit produces undefined behaviour in C.
- After shifting 31 times left, the value in hexadecimal is 0x80000000. Same in decimal is 2,14,74,83,648. But the range of signed 32_int is 2,14,74,83,647. So the value doesnt fall within the range.

**Expression 2: (1U << 31)**
- 1U has type unsigned int (32-bit on  STM32 ).
- Shifting it left by 31 is well-defined.
- Result: 0x80000000.
The assignment to uint32_t happens only after the shift. It cannot fix undefined behaviour that may already have occurred.
