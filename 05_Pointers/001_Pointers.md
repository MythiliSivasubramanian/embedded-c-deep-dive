# Pointers in C 

Every variable stored in memory occupies a location with an address. For example, ```c uint32_t value = 100;``` Here,
-   value is the variable name. 
-   100 is the value stored.
-   The variable occupies 4 bytes (because uint32_t is 32 bits).
-   This varibale should be in a memory location. eg 0x20000010

**A pointer is a variable that stores the memory address of another variable.** For example, we can store the address of the above variable using a pointer. ie, ```c uint32_t *ptr = &value```. Here, 
-   uint32_t *ptr declares a pointer to a 32-bit unsigned integer. 
-   &value obtains the memory address of value.
-   ptr stores that address.

If value is at 0x20000010, then ptr contains 0x20000010.

|Operator	|Meaning|
|-----------|-------|
|&	|Address-of operator|
|*	|Dereferencing operator (when used with a pointer expression)|

### Dereferencing a pointer (*)
It is used to access the value stored at the address held by a pointer. Example,
```c
uint32_t value = 100;
uint32_t *ptr = &value;

printf("%u", (unsigned int)*ptr);
```
Here, *ptr gives us the value stored at the memory address held by ptr.
- value stores 100.
- &value gives the address of value.
- ptr stores that address.
- *ptr accesses the value at that address.
Therefore, *ptr = 100 and hence the output is 100. 

### ptr vs *ptr:
|Expression	|Meaning|
|-----------|-------|
|ptr	|Address stored in the pointer|
|*ptr	|Value at the address stored in the pointer|
|&ptr	|Address of the pointer variable itself|

Hence **dereferencing can also modify a variable**. Example: 
```c
uint32_t value = 100;
uint32_t *ptr = &value;

*ptr = 200;
```
Here, *ptr = 200. ptr stores the address of value. *ptr means the Value at the address stored in the pointer. Hence because of the statement *ptr = 200, the value 100 is overwritten as 200. 

### Pointer types:

In the above examples, its always written something like uint32_t *ptr, when declaring a pointer. For example, 
```c
char *ptr1;
uint16_t *ptr2;
uint32_t *ptr3;
```
All three are pointers, but they point to different data types.

|Pointer	|Points to	    |Size of pointed-to type|
|-----------|---------------|-----------------------|
|char *	    |   Character   |        1 byte         |
|uint16_t *	| 16-bit unsigned integer |	2 bytes     |
|uint32_t *	|32-bit unsigned integer  | 4 bytes     |

The pointer type tells the compiler,
1. What type of data is stored at the address.
2. How much data to access when dereferencing.
3. How far to move when performing pointer arithmetic.

The pointer's own size is a separate matter. In STM32F407 (32-bit Cortex M4), these data pointers are 4 bytes.

Example:
```c
uint32_t value = 100;
uint32_t *ptr = &value;
```
Here, the compiler knows that ptr points to a uint32_t, so it accesses a 32-bit value. This is why the pointer type matters.
- uint32_t = 32 bits.
- 8 bits = 1 byte.
- 32 ÷ 8 = 4 bytes.
Therefore, *ptr accesses 4 bytes of memory.

### Pointer size vs pointed to data size:

1. Pointer size — how much memory the pointer variable itself occupies.
2. Pointed-to data size — how much memory is accessed when dereferencing.

**Example:**
```c
char *ptr1;
uint16_t *ptr2;
uint32_t *ptr3;
```
On our STM32F407 (32-bit Cortex-M4):

|Pointer	        |Pointer size	    |Data size when dereferenced|
|-------------------|-------------------|---------------------------|
|char *ptr1	        |4 bytes	        |1 byte|
|uint16_t *ptr2	    |4 bytes	        |2 bytes|
|uint32_t *ptr3	    |4 bytes	        |4 bytes|

All three pointers occupy 4 bytes, even though their pointed-to data types have different sizes. On the STM32F407, ordinary data pointers are 32 bits (4 bytes), consistent with its 32-bit architecture. Because they all store memory addresses, and STM32F407 uses a 32-bit address space.

The pointer's own size is determined by the C implementation and target platform. 

### How to know the size of a pointer:
C provides the sizeof operator to find the size of an object or data type in bytes. It is also used to find the size of the pointed to type. sizeof is an operator in C, not a function. Example,

```c
#include <stdio.h>
#include <stdint.h>

int main(void)
{
    uint16_t *ptr;
    printf("Pointer size: %zu bytes\n", sizeof(ptr));
    
    printf("Size of the pointer itself : %zu bytes\n", sizeof(ptr));    // Size of the pointer itself
    printf("Size of the data pointed to : %zu bytes\n", sizeof(*ptr));   // Size of the data pointed to
    printf("Size of uint16_t : %zu bytes \n", sizeof(uint16_t)); // Size of uint16_t

    return 0;
}
```
On STM32F407, the expected results are,
```text
Pointer size: 4 bytes
Pointed-to type size: 2 bytes
uint16_t size: 2 bytes
```
Different pointer types can also be compared:
```c
char *ptr1;
uint16_t *ptr2;
uint32_t *ptr3;

sizeof(ptr1);  // 4 bytes
sizeof(ptr2);  // 4 bytes
sizeof(ptr3);  // 4 bytes
```
#### Accessing individual bytes through a character pointer:
A character pointer can be used to inspect the individual bytes of an object's memory representation. 

**Example:**
```c
uint32_t value = 100;
char *ptr = (char *)&value;
```
Here
-   value occupies 4 bytes.
-   &value obtains the starting address of value.
-   (char *)&value converts the address to a character pointer.
-   ptr stores that address.
-   *ptr accesses one byte.
The original variable remains 4 bytes. The pointer conversion does not change its size or value.
Assume value is located at 0x20000010 on a little-endian system.

```text
|Memory representation (illustrative addresses)|
|---------------------------|-----------------------------------------------|
|   Address                 |                Byte                           |
|   0x20000010              |                 64    (100 in decimal)        |    <---- ptr points here
|   0x20000011              |                 00                            |
|   0x20000012              |                 00                            |
|   0x20000013              |                 00                            |
|---------------------------|-----------------------------------------------|
Assuming a 32-bit little-endian system. Decimal 100 is hexadecimal 0x00000064.

```
Each address represents one byte. The STM32F407 uses little-endian memory representation. Therefore, the lowest-addressed byte comes first. The four bytes together represent 0x00000064.

Because ptr is a char *, dereferencing *ptr accesses one byte.

#### Fixed-width integer types:
The uint stands for unsigned integer. The number after uint specifies the number of bits.

|   Type	    |   Bits	|   Bytes	    |   Possible values     |
|---------------|-----------|---------------|-----------------------|
|   uint8_t     |	8	    |   1	        |   0 to 255            |
|   uint16_t    |	16	    |   2	        |   0 to 65,535         |
|   uint32_t    |	32	    |   4	        |   0 to 4,294,967,295  |

These are fixed-width integer types provided by the C header ```c #include <stdint.h>```. 

**Integer value conversion:**

**Example:**
```c
uint32_t value = 100000;
uint16_t result = (uint16_t)value;
```

Here, the integer value is converted from uint32_t to uint16_t. Since uint16_t can hold values only from 0 to 65,535, the value 100,000 cannot be represented.

Conversion to an unsigned integer type follows modulo arithmetic ```text 100000 mod 65536 = 34464```. So uint16_t can hold 34464; Information has been lost. If the original value is within the uint16_t range, it can be represented without losing its value.

Converting an integer value to a smaller integer type is different from converting a pointer to another pointer type

#### Pointers and STM32 registers:
Pointers are essential when accessing memory-mapped peripheral registers.

Suppose, to access GPIOA MODE register, the base address of GPIOA and the register offset of Mode register is required. 
Base address of GPIOA is 0x40020000 and MODE register offset is 0x00.

Therefore, 
```text
GPIOA_MODER address = 0x40020000 + 0x00
                    = 0x40020000

```
This register can be accessed by declaring a pointer, because, a pointer variable can hold an address and the address of GPIOA_MODER is also availble. ```c uint32_t *GPIOA_MODER ```is a pointer variable. The address of GPIOA_MODER which is 0x40020000 should be assigned to this pointer variable. Here, 0x40020000 by itself, is just a hexadecimal number / integer constant and C does not automatically know that it represents GPIOA MODER. The compiler needs to be informed that we intend to use this number as a memory address.

A memory address is simply a number that identifies a location in the processor's address space. The processors address space could be Flash memory, SRAM, peripheral registers or other memory mapped regions.  But how does C understand that number as an address?


 The compiler needs to be informed that we intend to use this number as a memory address. That can be done by using a pointer type conversion, 
 ```c 
 (volatile uint32_t *)0x40020000
 ```
 
|       Part	            |               Meaning                                                             | 
|---------------------------|-----------------------------------------------------------------------------------| 
| 0x40020000U	            |   Integer constant containing the address                                         | 
| (volatile uint32_t *)	    |   Convert that integer to a pointer to a volatile 32-bit unsigned integer         | 
| Result	                |   A pointer representing the GPIOA MODER address                                  | 

This conversion is supported by embedded C toolchains. In standard C, converting an integer to a pointer is implementation-defined, so it relies on the target compiler and platform.

The conversion does not create a new memory location. It does not allocate RAM. It simply tells the compiler how we intend to interpret that address.

To tell C to treat a hexadecimal number as a hardware address, explicitly cast the hexadecimal integer literal to a volatile pointer of the appropriate register width.
By default, C treats a hex number like 0x40020000 as a standard integer. Casting converts it into a memory address, and the volatile keyword prevents the compiler from optimizing away reads or writes to hardware registers that can change outside of the program's control.

Now, this address  (volatile uint32_t *)0x40020000 can be asssigned to the pointer variable.
```c
volatile uint32_t *GPIOA_MODER = (volatile uint32_t *) 0x40020000;

```

Now, the pointer variable GPIOA_MODER stores the addrress of GPIOA_MODER (0x40020000) and the register values acn be read or wrriten using dereferencing. Example,

```c
uint32_t register_values = *GPIOA_MODER; // reads the GPIOA_MODER and assigns its value to variable register_values
*GPIOA_MODER = 0x00000001; // writes to GPIOA_MODER
```

#### Pointer Arithmetic:
**Pointer Movement and Pointers data type:**
***Example 1:***

```c
uint32_t value = 100;
uint32_t *ptr = &value;

ptr++;
```
Assuming the memory address of variable value as 0x20000010, then ptr holds 0x20000010. 
- ptr initially holds 0x20000010.
- ptr is a uint32_t *.
- sizeof(uint32_t) is 4 bytes on STM32F407.
- ptr++ : advances the pointer by 4 bytes. 0x20000010 + 0x4 = 0x20000014

ptr++ does not increment the address by just 1 byte. It advances by the size of the pointed-to data type.

***Example 2:***

```c
uint32_t value = 100;
uint16_t *ptr = (uint16_t *)&value;
```
- Assume ptr initially holds 0x20000010. 
- ptr is a uint16_t *.
- sizeof(uint16_t) is 2 bytes on STM32F407.
- ptr++ : advances the pointer by 2 bytes. 0x20000010 + 0x2 = 0x20000012

| Pointer type	| ptr++ advances | 
|---------------|----------------| 
| char *	    |   1 byte       | 
| uint16_t *    | 	2 bytes      | 
| uint32_t *    | 	4 bytes      | 
