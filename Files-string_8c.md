---
title: kernel/lib/string.c

---

# kernel/lib/string.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void * | **[memset](Files/string_8c#function-memset)**(void * dest, int val, size_t len)<br>Set a block of memory to a specific value.  |
| void * | **[memcpy](Files/string_8c#function-memcpy)**(void * dest, const void * src, size_t len)<br>Copy a block of memory from source to destination.  |
| int | **[memcmp](Files/string_8c#function-memcmp)**(const void * s1, const void * s2, size_t len)<br>Compare two blocks of memory.  |
| void * | **[memmov](Files/string_8c#function-memmov)**(void * dest, const void * src, size_t len)<br>Move a block of memory from source to destination, handling overlapping regions.  |
| size_t | **[strlen](Files/string_8c#function-strlen)**(const char * str)<br>Calculate the length of a null-terminated string.  |
| int | **[strcmp](Files/string_8c#function-strcmp)**(const char * s1, const char * s2)<br>Compare two null-terminated strings.  |
| int | **[strncmp](Files/string_8c#function-strncmp)**(const char * s1, const char * s2, size_t n)<br>Compare two null-terminated strings up to a specified number of characters.  |
| char * | **[strcpy](Files/string_8c#function-strcpy)**(char * dest, const char * src)<br>Copy a null-terminated string from source to destination.  |
| char * | **[strncpy](Files/string_8c#function-strncpy)**(char * dest, const char * src, size_t n)<br>Copy a string from source to destination up to a specified number of characters.  |
| char * | **[strcat](Files/string_8c#function-strcat)**(char * dest, const char * src)<br>Concatenate two strings.  |
| char * | **[strncat](Files/string_8c#function-strncat)**(char * dest, const char * src, size_t n)<br>Concatenate two strings up to a specified number of characters.  |
| char * | **[snprintf](Files/string_8c#function-snprintf)**(char * str, size_t size, const char * format, ... )<br>Format a string and store it in a buffer.  |
| void | **[int_to_str_pad](Files/string_8c#function-int-to-str-pad)**(int value, char * str, int width, int zero_pad)<br>Convert an integer to a string with padding.  |
| void | **[int_to_hex_pad](Files/string_8c#function-int-to-hex-pad)**(uint32_t value, char * str, int width, bool uppercase)<br>Convert an unsigned integer to a hexadecimal string with padding.  |
| char * | **[itoa](Files/string_8c#function-itoa)**(int value, char * str, int base)<br>Convert an integer to a string.  |
| long_t | **[strtol](Files/string_8c#function-strtol)**(const char * str, char ** endptr, int base)<br>Convert a string to a long integer.  |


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
#include "lib/string.h"
#include "include/assert.h"

void* memset(void* dest, const int val, size_t len)
{
    ASSERT(dest != NULL);
    uint8_t* d = dest;
    while (len--) { *d++ = (uint8_t)val; }
    return dest;
}

void* memcpy(void* dest, const void* src, size_t len)
{
    ASSERT(dest != NULL);
    ASSERT(src != NULL);
    uint8_t* d = dest;
    const uint8_t* s = src;
    while (len--) { *d++ = *s++; }
    return dest;
}

int memcmp(const void* s1, const void* s2, size_t len)
{
    ASSERT(s1 != NULL);
    ASSERT(s2 != NULL);
    const uint8_t* p1 = s1;
    const uint8_t* p2 = s2;
    while (len--)
    {
        if (*p1 != *p2) { return *p1 - *p2; }
        p1++; p2++;
    }
    return 0;
}

void* memmov(void* dest, const void* src, size_t len)
{
    ASSERT(dest != NULL);
    ASSERT(src != NULL);
    uint8_t* d = dest;
    const uint8_t* s = src;
    if (d < s)
    {
        while (len--) *d++ = *s++;
    }
    else
    {
        d += len; s += len;
        while (len--) *--d = *--s;
    }
    return dest;
}

size_t strlen(const char* str)
{
    ASSERT(str != NULL);
    size_t len = 0;
    while (str[len]) { len++; }
    return len;
}

int strcmp(const char* s1, const char* s2)
{
    ASSERT(s1 != NULL);
    ASSERT(s2 != NULL);
    while (*s1 && (*s1 == *s2)) { s1++; s2++; }
    return *(uint8_t*)s1 - *(uint8_t*)s2;
}

int strncmp(const char* s1, const char* s2, size_t n)
{
    ASSERT(s1 != NULL);
    ASSERT(s2 != NULL);
    while (n && *s1 && (*s1 == *s2)) { s1++; s2++; n--; }
    if (n == 0) { return 0; }
    return *(uint8_t*)s1 - *(uint8_t*)s2;
}

char* strcpy(char* dest, const char* src)
{
    ASSERT(dest != NULL);
    ASSERT(src != NULL);
    char* d = dest;
    while ((*d++ = *src++)) {}
    return dest;
}

char* strncpy(char* dest, const char* src, size_t n)
{
    ASSERT(dest != NULL);
    ASSERT(src != NULL);
    char* d = dest;
    while (n && ((*d++ = *src++))) n--;
    while (n--) *d++ = '\0';
    return dest;
}

char* strcat(char* dest, const char* src)
{
    ASSERT(dest != NULL);
    ASSERT(src != NULL);
    char* d = dest;
    while (*d) d++;
    while ((*d++ = *src++)) {}
    return dest;
}

char* strncat(char* dest, const char* src, size_t n)
{
    ASSERT(dest != NULL);
    ASSERT(src != NULL);
    char* d = dest;
    while (*d) d++;
    while (n && ((*d++ = *src++))) n--;
    if (n == 0) *d = '\0';
    return dest;
}

char* snprintf(char* str, const size_t size, const char* format, ...)
{
    ASSERT(str != NULL);
    ASSERT(format != NULL);

    if (size == 0) return str;

    va_list args = NULL;
    VA_START(args, format);

    char* ptr = str;
    const char* end = str + size - 1;
    const char* fmt = format;

    while (*fmt && ptr < end)
    {
        if (*fmt != '%')
        {
            *ptr++ = *fmt++;
            continue;
        }

        fmt++;
        if (!*fmt) break;

        int zero_pad = 0;
        if (*fmt == '0') { zero_pad = 1; fmt++; }

        int width = 0;
        while (*fmt >= '0' && *fmt <= '9')
        {
            width = width * 10 + (*fmt - '0');
            fmt++;
        }

        int precision = -1;
        if (*fmt == '.')
        {
            fmt++;
            precision = 0;
            while (*fmt >= '0' && *fmt <= '9')
            {
                precision = precision * 10 + (*fmt - '0');
                fmt++;
            }
        }

        if (*fmt == 'd' || *fmt == 'u')
        {
            const int val = VA_ARG(args, int);
            char tmp[14];
            int_to_str_pad(val, tmp, width, zero_pad);
            for (const char* t = tmp; *t && ptr < end; t++) { *ptr++ = *t; }
        }
        else if (*fmt == 'x' || *fmt == 'X')
        {
            const uint32_t val = VA_ARG(args, uint32_t);
            char tmp[9];
            const int w = (width > 0 && width <= 8) ? width : 8;
            if (*fmt == 'X') { int_to_hex_pad(val, tmp, w, true); }
            else { int_to_hex_pad(val, tmp, w, false); }
            for (const char* t = tmp; *t && ptr < end; t++) { *ptr++ = *t; }
        }
        else if (*fmt == 'p')
        {
            const uint32_t val = VA_ARG(args, uint32_t);
            if (ptr + 1 < end) { *ptr++ = '0'; }
            if (ptr + 1 < end) { *ptr++ = 'x'; }
            char tmp[9];
            int_to_hex_pad(val, tmp, 8, false);
            for (const char* t = tmp; *t && ptr < end; t++) { *ptr++ = *t; }
        }
        else if (*fmt == 's')
        {
            const char* s = VA_ARG(args, const char*);
            if (!s) s = "(null)";
            int copied = 0;
            while (*s && ptr < end && (precision < 0 || copied < precision))
            {
                *ptr++ = *s++;
                copied++;
            }
        }
        else if (*fmt == 'c')
        {
            const char c = (char)VA_ARG(args, int);
            if (ptr < end) { *ptr++ = c; }
        }
        else if (*fmt == '%')
        {
            if (ptr < end) { *ptr++ = '%'; }
        }
        else
        {
            if (ptr < end) { *ptr++ = '%'; }
            if (ptr < end) { *ptr++ = *fmt; }
        }

        fmt++;
    }

    *ptr = '\0';
    VA_END(args);
    return str;
}

void int_to_str_pad(int value, char* str, const int width, const int zero_pad)
{
    ASSERT(str != NULL);
    ASSERT(width >= 0);

    char temp[13];
    int i = 0;
    const int is_negative = (value < 0);

    if (is_negative) { value = -value; }

    if (value == 0)
    {
        temp[i++] = '0';
    }
    else
    {
        while (value > 0 && i < 11)
        {
            temp[i++] = '0' + (value % 10);
            value /= 10;
        }
    }

    for (int a = 0, b = i - 1; a < b; a++, b--)
    {
        const char t = temp[a]; temp[a] = temp[b]; temp[b] = t;
    }
    temp[i] = '\0';

    int out = 0;
    const char pad_char = zero_pad ? '0' : ' ';
    int digits_and_sign = i + (is_negative ? 1 : 0);

    if (zero_pad && is_negative)
    {
        str[out++] = '-';
    }

    while (digits_and_sign++ < width)
    {
        str[out++] = pad_char;
    }

    if (!zero_pad && is_negative)
    {
        str[out++] = '-';
    }

    for (int j = 0; temp[j]; j++)
    {
        str[out++] = temp[j];
    }

    str[out] = '\0';
}

void int_to_hex_pad(uint32_t value, char* str, const int width, const bool uppercase)
{
    ASSERT(str != NULL);
    ASSERT(width > 0 && width <= 8);
    static const char hex_chars_uppercase[] = "0123456789ABCDEF";
    static const char hex_chars_lowercase[] = "0123456789abcdef";
    const char* hex_chars = uppercase ? hex_chars_uppercase : hex_chars_lowercase;

    for (int i = width - 1; i >= 0; i--)
    {
        str[i] = hex_chars[value & 0xF];
        value >>= 4;
    }
    str[width] = '\0';
}

char* itoa(int value, char* str, const int base)
{
    ASSERT(str != NULL);
    ASSERT(base >= 2 && base <= 36);
    static const char digits[] = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ";

    char* ptr = str;
    char* ptr1 = str;

    int is_negative = 0;
    if (value < 0 && base == 10)
    {
        is_negative = 1;
        value = -value;
    }

    do
    {
        const int tmp_value = value;
        value /= base;
        *ptr++ = digits[tmp_value - value * base];
    } while (value);

    if (is_negative)
    {
        *ptr++ = '-';
    }

    *ptr-- = '\0';

    while (ptr1 < ptr)
    {
        const char tmp_char = *ptr;
        *ptr-- = *ptr1;
        *ptr1++ = tmp_char;
    }

    return str;
}

long_t strtol(const char* str, char** endptr, const int base)
{
    ASSERT(str != NULL);
    ASSERT(base >= 2 && base <= 36);

    const char* ptr = str;
    while (*ptr == ' ' || *ptr == '\t') { ptr++; }

    int is_negative = 0;
    if (*ptr == '-')
    {
        is_negative = 1;
        ptr++;
    }
    else if (*ptr == '+')
    {
        ptr++;
    }

    long_t result = 0;
    while (*ptr)
    {
        int digit;
        if (*ptr >= '0' && *ptr <= '9') { digit = *ptr - '0'; }
        else if (*ptr >= 'A' && *ptr <= 'Z') { digit = *ptr - 'A' + 10; }
        else if (*ptr >= 'a' && *ptr <= 'z') { digit = *ptr - 'a' + 10; }
        else { break; }

        if (digit >= base) { break; }

        result = result * base + digit;
        ptr++;
    }

    if (endptr) { *endptr = (char*)ptr; }
    return is_negative ? -result : result;
}
```


-------------------------------

Updated on 2026-12-06 at 13:26:11 +0000
