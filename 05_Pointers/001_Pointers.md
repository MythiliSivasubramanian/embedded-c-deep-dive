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

### Does pointer type affect pointer size:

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

**Example:**
```c
uint32_t value = 100;
char *ptr = (char *)&value;
```
Here:
- value is 4 bytes.
- ptr is a char pointer.
- If we dereference *ptr, it can access 1 byte since the type pointed to by the ptr is char. 
**char *ptr = (char *)&value;** Here, &value gets the address of value.  uint32_t value = 100; value is a 4 byte variable containing the number 100. &value gives us the starting memory address of those 4 bytes. For example, Address: 0x20000010. 
**(char *) — Type cast :** (char *)&value - It means, take the address of value and treat that address as a pointer to char.
Because &value normally has the type uint32_t *. But we want to store it in a variable of type, char *. These are different pointer types. The cast (char *) tells the compiler that we intentionally want to interpret this address as a char *. C permits accessing an object's individual bytes through a character pointer. This is useful when inspecting memory representations.
char *ptr = (char *)&value;  Store the converted address in ptr. Imagine the memory looks like this,

```text
|Memory representation (illustrative addresses)|
|---------------------------|-----------------------------------------------|
|   Address                 |                Byte                           |
|   0x20000010              |                 64    (100 in hexadecimal)    |    <---- ptr points here
|   0x20000011              |                 00                            |
|   0x20000012              |                 00                            |
|   0x20000013              |                 00                            |
|---------------------------|-----------------------------------------------|
Assuming a 32-bit little-endian system. Decimal 100 is hexadecimal 0x00000064.

```
ptr holds the starting address 0x20000010. Because ptr is a char *, dereferencing it, *ptr accesses just one byte at that address.(char *)&value tells the compiler to treat the address as a pointer to a char type.

- The original variable value is still 4 bytes.
- The cast does not change its size.
- The cast does not change its stored value.
- It changes how we access the memory through ptr.

A uint32_t occupies 32 bits. So 32 bits / 8 = 4 bytes. The STM32F407 uses little-endian memory representation. Therefore, 100<sub> 10</sub> (0x00000064) is stored as,

```tex

Memory representation of uint32_t value = 100;
|----------------------------------------------------------------------------|
|       64        |         00     |        00          |         00         |
|    Byte 1       |      Byte 2    |      Byte 3        |     Byte 4         |
|-----------------|----------------|--------------------|--------------------|

Each box represents one byte. All four bytes together represent 0x00000064.
```
***The lowest-addressed byte comes first in little-endian format.***

**Example:**
```c
uint32_t value = 100;

uint16_t *ptr = (uint16_t *)&value;
```
Here, *ptr accesses 2 bytes because ptr is a uint16_t *.