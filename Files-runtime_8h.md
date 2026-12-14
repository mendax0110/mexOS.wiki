---
title: user/lib/runtime.h

---

# user/lib/runtime.h



## Functions

|                | Name           |
| -------------- | -------------- |
| size_t | **[user_strlen](Files/runtime_8h#function-user-strlen)**(const char * str)<br>Get the length of a string.  |
| int | **[user_strcmp](Files/runtime_8h#function-user-strcmp)**(const char * lhs, const char * rhs)<br>Compare two strings.  |
| int | **[user_memcmp](Files/runtime_8h#function-user-memcmp)**(const void * lhs, const void * rhs, const size_t len)<br>Compare two memory regions.  |
| int | **[user_strncmp](Files/runtime_8h#function-user-strncmp)**(const char * lhs, const char * rhs, const size_t len)<br>Compare two strings up to a maximum number of characters.  |
| void * | **[user_memcpy](Files/runtime_8h#function-user-memcpy)**(void * dest, const void * src, const size_t len)<br>Copy memory from one location to another.  |
| char * | **[user_strcat](Files/runtime_8h#function-user-strcat)**(char * dest, const char * src)<br>Concatenate two strings.  |
| char * | **[user_strcpy](Files/runtime_8h#function-user-strcpy)**(char * dest, const char * src)<br>Copy a string from source to destination.  |
| void * | **[user_memset](Files/runtime_8h#function-user-memset)**(void * dest, const int value, const size_t len)<br>Fill memory with a constant value.  |
| bool | **[user_streq](Files/runtime_8h#function-user-streq)**(const char * lhs, const char * rhs)<br>Check if two strings are equal.  |
| bool | **[user_has_slash](Files/runtime_8h#function-user-has-slash)**(const char * str)<br>Check if a string contains a slash.  |
| void | **[user_print](Files/runtime_8h#function-user-print)**(const char * str)<br>Print a string to the standard output.  |
| int32_t | **[user_clear](Files/runtime_8h#function-user-clear)**(const char * str)<br>Clears terminal screen.  |
| void | **[user_putc](Files/runtime_8h#function-user-putc)**(const char c)<br>Print a single character to the standard output.  |
| void | **[user_print_dec](Files/runtime_8h#function-user-print-dec)**(int num)<br>Print a decimal number to the standard output.  |
| void | **[user_println](Files/runtime_8h#function-user-println)**(const char * str)<br>Print a string followed by a newline to the standard output.  |
| const char * | **[user_get_directory_path](Files/runtime_8h#function-user-get-directory-path)**(void )<br>Get the current working directory path.  |
| int | **[user_read_line](Files/runtime_8h#function-user-read-line)**(char * buffer, size_t size)<br>Read the written text from console.  |
| int | **[user_serial_write_char](Files/runtime_8h#function-user-serial-write-char)**(const char c)<br>Write's a character over the serial console.  |
| int | **[user_serial_read_char](Files/runtime_8h#function-user-serial-read-char)**(void )<br>Reads a character from the serial connection.  |
| int | **[user_serial_try_read_char](Files/runtime_8h#function-user-serial-try-read-char)**(unsigned char * out)<br>Attemtps to read a character without blocking.  |
| bool | **[user_serial_has_data](Files/runtime_8h#function-user-serial-has-data)**(void )<br>Checks if serial connection got any new data.  |


## Functions Documentation

### function user_strlen

```cpp
static inline size_t user_strlen(
    const char * str
)
```

Get the length of a string. 

**Parameters**: 

  * **str** The string to get the length of 


**Return**: The length of the string 

### function user_strcmp

```cpp
static inline int user_strcmp(
    const char * lhs,
    const char * rhs
)
```

Compare two strings. 

**Parameters**: 

  * **lhs** The first string 
  * **rhs** The second string 


**Return**: The difference between the first non-matching characters 

### function user_memcmp

```cpp
static inline int user_memcmp(
    const void * lhs,
    const void * rhs,
    const size_t len
)
```

Compare two memory regions. 

**Parameters**: 

  * **lhs** The first region 
  * **rhs** The second region 
  * **len** The number of bytes to compare 


**Return**: The difference between the first non-matching bytes 

### function user_strncmp

```cpp
static inline int user_strncmp(
    const char * lhs,
    const char * rhs,
    const size_t len
)
```

Compare two strings up to a maximum number of characters. 

**Parameters**: 

  * **lhs** The first string 
  * **rhs** The second string 
  * **len** The maximum number of characters to compare 


**Return**: The difference between the first non-matching characters 

### function user_memcpy

```cpp
static inline void * user_memcpy(
    void * dest,
    const void * src,
    const size_t len
)
```

Copy memory from one location to another. 

**Parameters**: 

  * **dest** The destination buffer 
  * **src** The source buffer 
  * **len** The number of bytes to copy 


**Return**: A pointer to the destination buffer 

### function user_strcat

```cpp
static inline char * user_strcat(
    char * dest,
    const char * src
)
```

Concatenate two strings. 

**Parameters**: 

  * **dest** The destination string 
  * **src** The source string 


**Return**: A pointer to the destination string 

### function user_strcpy

```cpp
static inline char * user_strcpy(
    char * dest,
    const char * src
)
```

Copy a string from source to destination. 

**Parameters**: 

  * **dest** The destination string 
  * **src** The source string 


**Return**: A pointer to the destination string 

### function user_memset

```cpp
static inline void * user_memset(
    void * dest,
    const int value,
    const size_t len
)
```

Fill memory with a constant value. 

**Parameters**: 

  * **dest** The destination buffer 
  * **value** The value to fill with 
  * **len** The number of bytes to fill 


**Return**: A pointer to the destination buffer 

### function user_streq

```cpp
static inline bool user_streq(
    const char * lhs,
    const char * rhs
)
```

Check if two strings are equal. 

**Parameters**: 

  * **lhs** The first string 
  * **rhs** The second string 


**Return**: true if the strings are equal, false otherwise 

### function user_has_slash

```cpp
static inline bool user_has_slash(
    const char * str
)
```

Check if a string contains a slash. 

**Parameters**: 

  * **str** The string to check 


**Return**: true if the string contains a slash, false otherwise 

### function user_print

```cpp
static inline void user_print(
    const char * str
)
```

Print a string to the standard output. 

**Parameters**: 

  * **str** The string to print 


### function user_clear

```cpp
static inline int32_t user_clear(
    const char * str
)
```

Clears terminal screen. 

**Parameters**: 

  * **str** The string to print 


**Return**: The number of bytes written, or -1 on error 

### function user_putc

```cpp
static inline void user_putc(
    const char c
)
```

Print a single character to the standard output. 

**Parameters**: 

  * **c** The character to print 


### function user_print_dec

```cpp
static inline void user_print_dec(
    int num
)
```

Print a decimal number to the standard output. 

**Parameters**: 

  * **num** The number to print 


### function user_println

```cpp
static inline void user_println(
    const char * str
)
```

Print a string followed by a newline to the standard output. 

**Parameters**: 

  * **str** The string to print 


### function user_get_directory_path

```cpp
static inline const char * user_get_directory_path(
    void 
)
```

Get the current working directory path. 

**Return**: The current working directory path, or "/" on root and error 

### function user_read_line

```cpp
static inline int user_read_line(
    char * buffer,
    size_t size
)
```

Read the written text from console. 

**Parameters**: 

  * **buffer** The buffer to store 
  * **size** The size of the text 


**Return**: 0 on success, -1 otherwise 

### function user_serial_write_char

```cpp
static inline int user_serial_write_char(
    const char c
)
```

Write's a character over the serial console. 

**Parameters**: 

  * **c** The char to write 


**Return**: 0 on success, -1 otherwise 

### function user_serial_read_char

```cpp
static inline int user_serial_read_char(
    void 
)
```

Reads a character from the serial connection. 

**Return**: 0 on success, false otherwise 

### function user_serial_try_read_char

```cpp
static inline int user_serial_try_read_char(
    unsigned char * out
)
```

Attemtps to read a character without blocking. 

**Parameters**: 

  * **out** The Destination for the received char 


**Return**: 0 on success, -1 otherwise 

### function user_serial_has_data

```cpp
static inline bool user_serial_has_data(
    void 
)
```

Checks if serial connection got any new data. 

**Return**: true if there is new data, false otherwise 



## Source code

```cpp
#ifndef USER_RUNTIME_H
#define USER_RUNTIME_H

#include "syscall.h"
#include "../shared/string_utils.h"

static inline size_t user_strlen(const char* str)
{
    size_t len = 0;
    while (str[len])
    {
        len++;
    }
    return len;
}

static inline int user_strcmp(const char* lhs, const char* rhs)
{
    while (*lhs && *lhs == *rhs)
    {
        lhs++;
        rhs++;
    }

    return (int)((unsigned char)*lhs - (unsigned char)*rhs);
}

static inline int user_memcmp(const void* lhs, const void* rhs, const size_t len)
{
    const unsigned char* a = lhs;
    const unsigned char* b = rhs;

    for (size_t i = 0; i < len; i++)
    {
        if (a[i] != b[i])
        {
            return (int)a[i] - (int)b[i];
        }
    }

    return 0;
}

static inline int user_strncmp(const char* lhs, const char* rhs, const size_t len)
{
    for (size_t i = 0; i < len; i++)
    {
        if (lhs[i] != rhs[i] || lhs[i] == '\0' || rhs[i] == '\0')
        {
            return (int)((unsigned char)lhs[i] - (unsigned char)rhs[i]);
        }
    }

    return 0;
}

static inline void* user_memcpy(void* dest, const void* src, const size_t len)
{
    unsigned char* d = dest;
    const unsigned char* s = src;

    for (size_t i = 0; i < len; i++)
    {
        d[i] = s[i];
    }

    return dest;
}

static inline char* user_strcat(char* dest, const char* src)
{
    char* d = dest;
    while (*d)
    {
        d++;
    }

    while (*src)
    {
        *d++ = *src++;
    }
    *d = '\0';

    return dest;
}

static inline char* user_strcpy(char* dest, const char* src)
{
    char* d = dest;
    while (*src)
    {
        *d++ = *src++;
    }
    *d = '\0';

    return dest;
}

static inline void* user_memset(void* dest, const int value, const size_t len)
{
    unsigned char* d = dest;
    for (size_t i = 0; i < len; i++)
    {
        d[i] = (unsigned char)value;
    }

    return dest;
}

static inline bool user_streq(const char* lhs, const char* rhs)
{
    return user_strcmp(lhs, rhs) == 0;
}

static inline bool user_has_slash(const char* str)
{
    while (*str)
    {
        if (*str == '/')
        {
            return true;
        }
        str++;
    }

    return false;
}

static inline void user_print(const char* str)
{
    write(STDOUT_FILENO, str, (int)user_strlen(str));
}

static inline int32_t user_clear(const char* str)
{
    return write(STDOUT_FILENO, str, (int)user_strlen(str));
}

static inline void user_putc(const char c)
{
    write(STDOUT_FILENO, &c, 1);
}

static inline void user_print_dec(int num)
{
    if (num == 0)
    {
        write(STDOUT_FILENO, "0", 1);
        return;
    }

    char buf[12];
    int i = 0;
    int neg = 0;

    if (num < 0)
    {
        neg = 1;
        num = -num;
    }

    while (num > 0)
    {
        buf[i++] = (char)('0' + (num % 10));
        num /= 10;
    }

    if (neg)
    {
        buf[i++] = '-';
    }

    char out[12];
    int j = 0;
    while (i > 0)
    {
        out[j++] = buf[--i];
    }

    write(STDOUT_FILENO, out, j);
}

static inline void user_println(const char* str)
{
    user_print(str);
    user_putc('\n');
}

static inline const char* user_get_directory_path(void)
{
    static char cwd[128];
    if (getcwd(cwd, sizeof(cwd)) < 0)
    {
        return "/";
    }
    return cwd;
}

static inline int user_read_line(char* buffer, size_t size)
{
    if (!buffer || size < 2)
    {
        return -1;
    }

    size_t i = 0;

    while (i < size - 1)
    {
        char c;
        const int result = read(STDERR_FILENO, &c, 1);
        if (result <= 0)
        {
            return result == 0 ? (int)i : -1;
        }

        if (c == '\n' || c == '\r')
        {
            break;
        }

        buffer[i++] = c;
    }

    buffer[i] = '\0';
    return (int)i;
}

static inline int user_serial_write_char(const char c)
{
    return serial_write_char(c);
}

static inline int user_serial_read_char(void)
{
    unsigned char c = 0;

    if (serial_read_char(&c) != 0)
    {
        return -1;
    }

    return c;
}

static inline int user_serial_try_read_char(unsigned char* out)
{
    if (!out)
    {
        return -1;
    }

    return serial_poll_char(out);
}

static inline bool user_serial_has_data(void)
{
    // TODO AdrGos00: A separate availability-only syscall would be needed.
    return false;
}

#endif
```


-------------------------------

Updated on 2026-12-14 at 19:32:30 +0000
