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