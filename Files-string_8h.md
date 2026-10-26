---
title: kernel/lib/string.h

---

# kernel/lib/string.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void * | **[memset](Files/string_8h#function-memset)**(void * dest, int val, size_t len)<br>Set a block of memory to a specific value.  |
| void * | **[memcpy](Files/string_8h#function-memcpy)**(void * dest, const void * src, size_t len)<br>Copy a block of memory from source to destination.  |
| int | **[memcmp](Files/string_8h#function-memcmp)**(const void * s1, const void * s2, size_t len)<br>Compare two blocks of memory.  |
| void * | **[memmov](Files/string_8h#function-memmov)**(void * dest, const void * src, size_t len)<br>Move a block of memory from source to destination, handling overlapping regions.  |
| size_t | **[strlen](Files/string_8h#function-strlen)**(const char * str)<br>Calculate the length of a null-terminated string.  |
| int | **[strcmp](Files/string_8h#function-strcmp)**(const char * s1, const char * s2)<br>Compare two null-terminated strings.  |
| int | **[strncmp](Files/string_8h#function-strncmp)**(const char * s1, const char * s2, size_t n)<br>Compare two null-terminated strings up to a specified number of characters.  |
| char * | **[strcpy](Files/string_8h#function-strcpy)**(char * dest, const char * src)<br>Copy a null-terminated string from source to destination.  |
| char * | **[strncpy](Files/string_8h#function-strncpy)**(char * dest, const char * src, size_t n)<br>Copy a string from source to destination up to a specified number of characters.  |
| char * | **[strcat](Files/string_8h#function-strcat)**(char * dest, const char * src)<br>Concatenate two strings.  |
| char * | **[strncat](Files/string_8h#function-strncat)**(char * dest, const char * src, size_t n)<br>Concatenate two strings up to a specified number of characters.  |
| char * | **[snprintf](Files/string_8h#function-snprintf)**(char * str, size_t size, const char * format, ... )<br>Format a string and store it in a buffer.  |
| void | **[int_to_str_pad](Files/string_8h#function-int-to-str-pad)**(int value, char * str, int width, int zero_pad)<br>Convert an integer to a string with padding.  |
| void | **[int_to_hex_pad](Files/string_8h#function-int-to-hex-pad)**(uint32_t value, char * str, int width, bool uppercase)<br>Convert an unsigned integer to a hexadecimal string with padding.  |
| char * | **[itoa](Files/string_8h#function-itoa)**(int value, char * str, int base)<br>Convert an integer to a string.  |
| long_t | **[strtol](Files/string_8h#function-strtol)**(const char * str, char ** endptr, int base)<br>Convert a string to a long integer.  |


## Functions Documentation

### function memset

```cpp
void * memset(
    void * dest,
    int val,
    size_t len
)
```

Set a block of memory to a specific value. 

**Parameters**: 

  * **dest** Pointer to the destination memory 
  * **val** Value to set 
  * **len** Number of bytes to set 


**Return**: Pointer to the destination memory 

### function memcpy

```cpp
void * memcpy(
    void * dest,
    const void * src,
    size_t len
)
```

Copy a block of memory from source to destination. 

**Parameters**: 

  * **dest** Pointer to the destination memory 
  * **src** Pointer to the source memory 
  * **len** Number of bytes to copy 


**Return**: Pointer to the destination memory 

### function memcmp

```cpp
int memcmp(
    const void * s1,
    const void * s2,
    size_t len
)
```

Compare two blocks of memory. 

**Parameters**: 

  * **s1** Pointer to the first memory block 
  * **s2** Pointer to the second memory block 
  * **len** Number of bytes to compare 


**Return**: An integer less than, equal to, or greater than zero if s1 is found, respectively, to be less than, to match, or be greater than s2 

### function memmov

```cpp
void * memmov(
    void * dest,
    const void * src,
    size_t len
)
```

Move a block of memory from source to destination, handling overlapping regions. 

**Parameters**: 

  * **dest** Pointer to the destination memory 
  * **src** Pointer to the source memory 
  * **len** Number of bytes to move 


**Return**: Pointer to the destination memory 

### function strlen

```cpp
size_t strlen(
    const char * str
)
```

Calculate the length of a null-terminated string. 

**Parameters**: 

  * **str** Pointer to the string 


**Return**: The length of the string 

### function strcmp

```cpp
int strcmp(
    const char * s1,
    const char * s2
)
```

Compare two null-terminated strings. 

**Parameters**: 

  * **s1** Pointer to the first string 
  * **s2** Pointer to the second string 


**Return**: An integer less than, equal to, or greater than zero if s1 is found, respectively, to be less than, to match, or be greater than s2 

### function strncmp

```cpp
int strncmp(
    const char * s1,
    const char * s2,
    size_t n
)
```

Compare two null-terminated strings up to a specified number of characters. 

**Parameters**: 

  * **s1** Pointer to the first string 
  * **s2** Pointer to the second string 
  * **n** Maximum number of characters to compare 


**Return**: An integer less than, equal to, or greater than zero if s1 is found, respectively, to be less than, to match, or be greater than s2 

### function strcpy

```cpp
char * strcpy(
    char * dest,
    const char * src
)
```

Copy a null-terminated string from source to destination. 

**Parameters**: 

  * **dest** Pointer to the destination string 
  * **src** Pointer to the source string 


**Return**: Pointer to the destination string 

### function strncpy

```cpp
char * strncpy(
    char * dest,
    const char * src,
    size_t n
)
```

Copy a string from source to destination up to a specified number of characters. 

**Parameters**: 

  * **dest** Pointer to the destination string 
  * **src** Pointer to the source string 
  * **n** Maximum number of characters to copy 


**Return**: Pointer to the destination string 

### function strcat

```cpp
char * strcat(
    char * dest,
    const char * src
)
```

Concatenate two strings. 

**Parameters**: 

  * **dest** Pointer to the destination string 
  * **src** Pointer to the source string 


**Return**: Pointer to the destination string 

### function strncat

```cpp
char * strncat(
    char * dest,
    const char * src,
    size_t n
)
```

Concatenate two strings up to a specified number of characters. 

**Parameters**: 

  * **dest** Pointer to the destination string 
  * **src** Pointer to the source string 
  * **n** Maximum number of characters to concatenate 


**Return**: Pointer to the destination string 

### function snprintf

```cpp
char * snprintf(
    char * str,
    size_t size,
    const char * format,
    ... 
)
```

Format a string and store it in a buffer. 

**Parameters**: 

  * **str** Pointer to the destination string buffer 
  * **size** Size of the destination buffer 
  * **format** Format string (like printf) 
  * **...** Additional arguments for formatting 


**Return**: Pointer to the destination string 

### function int_to_str_pad

```cpp
void int_to_str_pad(
    int value,
    char * str,
    int width,
    int zero_pad
)
```

Convert an integer to a string with padding. 

**Parameters**: 

  * **value** The integer value to convert 
  * **str** Pointer to the destination string buffer 
  * **width** Minimum width of the resulting string (padded with leading zeros if necessary) 
  * **zero_pad** If non-zero, pad with leading zeros; otherwise, pad with spaces 


### function int_to_hex_pad

```cpp
void int_to_hex_pad(
    uint32_t value,
    char * str,
    int width,
    bool uppercase
)
```

Convert an unsigned integer to a hexadecimal string with padding. 

**Parameters**: 

  * **value** The unsigned integer value to convert 
  * **str** Pointer to the destination string buffer 
  * **width** Minimum width of the resulting string (padded with leading zeros if necessary) 
  * **uppercase** true if uppercase, false otherwise 


### function itoa

```cpp
char * itoa(
    int value,
    char * str,
    int base
)
```

Convert an integer to a string. 

**Parameters**: 

  * **value** The integer value to convert 
  * **str** Pointer to the destination string buffer 
  * **base** Number base (2-36) 


**Return**: Pointer to the destination string 

### function strtol

```cpp
long_t strtol(
    const char * str,
    char ** endptr,
    int base
)
```

Convert a string to a long integer. 

**Parameters**: 

  * **str** Pointer to the null-terminated string to convert 
  * **endptr** Pointer to a pointer that will be set to the character after the last valid character converted 
  * **base** Number base (2-36) 


**Return**: The converted long integer value 



## Source code

```cpp
#ifndef KERNEL_STRING_H
#define KERNEL_STRING_H

#include "../../shared/types.h"

void* memset(void* dest, int val, size_t len);

void* memcpy(void* dest, const void* src, size_t len);

int memcmp(const void* s1, const void* s2, size_t len);

void* memmov(void* dest, const void* src, size_t len);

size_t strlen(const char* str);

int strcmp(const char* s1, const char* s2);

int strncmp(const char* s1, const char* s2, size_t n);

char* strcpy(char* dest, const char* src);

char* strncpy(char* dest, const char* src, size_t n);

char* strcat(char* dest, const char* src);

char* strncat(char* dest, const char* src, size_t n);

char* snprintf(char* str, size_t size, const char* format, ...);

void int_to_str_pad(int value, char* str, int width, int zero_pad);

void int_to_hex_pad(uint32_t value, char* str, int width, bool uppercase);

char* itoa(int value, char* str, int base);

long_t strtol(const char* str, char** endptr, int base);

#endif
```


-------------------------------

Updated on 2026-10-26 at 13:32:00 +0000
