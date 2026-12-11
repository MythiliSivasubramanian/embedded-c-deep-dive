## Arrays in C

###  What is an array in C?
An array is a collection of elements of the same data type, stored in consecutive memory locations. Example, ```c int numbers[4] = {10, 20, 30, 40};```. Here, 
- int is the data type of each element.
- Array name is numbers
- Number of elements are 4.
- Initial values of the array are {10, 20, 30, 40}

Memory representation (assuming int is 4 bytes):

```text
| Index	| Value	| Memory offset| 
|-------|-------|--------------| 
| 0	    | 10	| 0            | 
| 1	    | 20	| 4            | 
| 2	    | 30	| 8            | 
| 3	    | 40    | 12           | 
```

Array indexes start at 0, not 1. So, numbers[0] accesses the first element, and numbers[3] accesses the fourth.

### Accessing and modifying array elements:
The individual array elements can be read or modified  using their indexes. 
```c
int numbers[4] = {10, 20, 30, 40};

// Read an element
int value = numbers[1];  // 20

// Modify an element
numbers[1] = 50;
```
After modification, the array contains, {10, 50, 30, 40}. The size of the array remains same, ie 4. Modification hangs only an element's value, didn`t add another element.

### Array size and number of elements:
In C number of elements in an array can be calculated as, the total size of the array / size of one element
```c
int values[3] = {5, 10, 15};

int count = sizeof(values) / sizeof(values[0]);
```
-   sizeof(values) gives the total size of the array in bytes.
-   sizeof(values[0]) gives the size of one element.
-   Dividing them gives the number of elements.
int values[3] = {5, 10, 15}; Here,
the array values is of type int (4 bytes) and it contains 3 elements and each element of type int. So 4 * 3 = 12 bytes is the total size of the array.
Hence count(no of elemewnts) = 12 / 4 = 3.

In Stm32, arrays are used to represent groups of consecutive registers in peripheral structures, such as AFR[2] and EXTICR[4] 

### Arrays in memory:
Array elements are stored in consecutive memory locations. Example, ```c uint32_t registers[4] = {10, 20, 30, 40};```

Assume the first element starts at address 0x20000000.

| Element	    | Value  | Address     | 
|---------------|--------|-------------| 
| registers[0]	| 10	 | 0x20000000  | 
| registers[1]	| 20	 | 0x20000004  | 
| registers[2]	| 30	 | 0x20000008  | 
| registers[3]	| 40	 | 0x2000000C  | 


Each element occupies 4 bytes, so each next element is 4 bytes away. The general address calculation is, 
```text
Address of element  i = Base address + (i * element size)
```
Example, the address of register[3] = 0x20000000 + (3 * 4) = 0x2000100C. 

### Arrays and pointers:
Arrays and pointers are important for understanding how CMSIS represents peripheral registers.
```c
uint32_t registers[4] = {10, 20, 30, 40};

uint32_t *ptr = registers;
```
Here:
- registers represents the address of the first element in most expressions.
- ptr stores the address of registers[0].
- *ptr accesses the first element.
- These two expressions access the same value - *ptr and registers[0] both access the 1st element.
- The second element can be accessed by either *(ptr + 1) or registers[1]

| Array notation  | Pointer notation | 
|-----------------|------------------| 
| registers[0]	  |   *ptr           | 
| registers[1]	  | *(ptr + 1)       | 
| registers[2]	  | *(ptr + 2)       | 

**ptr + 1 advances by one uint32_t element (ge here 4 bytes), not one byte**

registers[2] uses array indexing and *(ptr + 2) uses pointer arithmetic and dereferencing. Both access the same element.

### Why and how arrays are needed and used in Embedded Systems:
In STM32F407VG, cnsider the GPIO alternate-function registers,
- AFRL : configures alternate functions for pins 0–7.
- AFRH : configures alternate functions for pins 8–15.
CMSIS commonly represents these two consecutive registers using an array, ```c volatile uint32_t AFR[2];```. 

| Array element	| Register	| Offset | 
|---------------|-----------|--------| 
| AFR[0]	    | AFRL	    | 0x20   | 
| AFR[1]	    | AFRH	    | 0x24   | 

Two consecutive hardware registers can be represented using an array inside a peripheral structure.

### Initializing arrays:
C provides several ways to initialize arrays.
1.  Initialize all elements explicitly
2.  C determine the array size
3.  Initialize only some elements
4.  Initialize all elements to zero

#### 1. Initialize all elements explicitly:
Example, ```c uint32_t values[4] = {10, 20, 30, 40};``` Here, 
-   Array name : values
-   Type :  uint32_t (4 bytes)
-   No of elements : 4
-   All the 4 elements are explicitly assigned as 10,20,30,40
-   The values are assigned to respecitive indexs based on the order of the values.

#### 2. Let C determine the array size
Example, ```c uint32_t values[] = {10, 20, 30, 40};``` Here, 
-   The size of the array is not given. However, the values are explictily mentioned. In this case, C determines the size of the array based on the number of elements. ie, here, the compiler determines that the array contains four elements.

#### 3. Initialize only some elements:
Example, ```c uint32_t values[4] = {10, 20};```. Here,
-   The size of the array is explicity mentioned as 4.
-   However only 2 values are assigned. The values are assigned to respecitive indexs based on the order of the values.
-   The remaining elements are automatically initialized to zero. 
-   After initialization: {10, 20, 0, 0}

#### 4. Initialize all elements to zero:
Example, ```c uint32_t values[4] = {0};```. Here,
-   The size of the array is explicity mentioned as 4.
-   The 1st element is assigned as 0. The remaining elements are automatically initialized to zero. 
-   After initialization: {0, 0, 0, 0}

**C does not automatically check whether an array index is within its bounds.** Example,
```c
uint32_t values[4] = {10, 20, 30, 40};

values[4] = 50;  // Invalid: out of bounds. Valid indexes are 0 to 3.
```

### Arrays in STM32F407
GPIO Structure, 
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
    volatile uint32_t AFR[2]; // Instead of declaring AFRL and AFRH separately, array is used.

} GPIO_TypeDef;
```

**Example 1 : Structure method - Peripheral base address + member offset:**

If the GPIO peripheral base address is 0x40020000, then the address of GPIOA -> AFR[1] would be,
```text
Address of GPIOA -> AFR[1] 
        = Base address of GPIOA 0x40020000 + Offset of AFR[1]
        = 0x40020000 + 0x24
        = 0x40020024
        
        
        AFR[2] means an array containing two elements.
        AFR[0] and AFR[1] are the two elements.
        &AFR[0] and &AFR[1] give their respective addresses.                
        Address of AFR[0] = &AFR[0] = 0x40020000 + Offset of AFR[0] = 0x20 = 0x40020020
        Address of AFR[1] = &AFR[1] = 0x40020000 + Offset of AFR[1] = 0x24 = 0x40020024
        
```

**Example 2 : Array method: First element address + (index × element size).** 

If GPIOA -> AFR[0] starts at 0x40020020, what is the address of GPIOA -> AFR[1] using the array memory calculation?

```text
Address of element          = Base address of array + (i * size of the element i)
Address of GPIOA -> AFR[1]  = Base address of GPIOA -> AFR[0] + (i * size of the element i)
                            = 0x40020020 + (index * element size)
                            = 0x40020020 + (1 * 4)
                            = 0x40020024
```

Two ways to calculate the register address,
1. Structure method: Peripheral base address + member offset.
2. Array method: First element address + (index × element size).
Both lead to the same address.

