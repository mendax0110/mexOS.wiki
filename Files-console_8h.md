---
title: kernel/ui/console.h

---

# kernel/ui/console.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[console_init](Files/console_8h#function-console-init)**(void )<br>Initialize the console.  |
| void | **[console_clear](Files/console_8h#function-console-clear)**(void )<br>Clear the console screen.  |
| void | **[console_putchar](Files/console_8h#function-console-putchar)**(char c)<br>Output a character to the console.  |
| void | **[console_write](Files/console_8h#function-console-write)**(const char * str)<br>Output a string to the console.  |
| void | **[console_write_hex](Files/console_8h#function-console-write-hex)**(uint32_t val)<br>Output a hexadecimal value to the console.  |
| void | **[console_write_dec_u64](Files/console_8h#function-console-write-dec-u64)**(uint64_t val)<br>Output a 64-bit unsigned decimal value to the console.  |
| void | **[console_write_dec_s64](Files/console_8h#function-console-write-dec-s64)**(int64_t val)<br>Output a 64-bit signed decimal value to the console.  |
| void | **[console_write_float_f32](Files/console_8h#function-console-write-float-f32)**(float32_t val)<br>Output a 32-bit floating-point value to the console.  |
| void | **[console_write_float_f64](Files/console_8h#function-console-write-float-f64)**(float64_t val)<br>Output a 64-bit floating-point value to the console.  |
| void | **[console_set_color](Files/console_8h#function-console-set-color)**(uint8_t fg, uint8_t bg)<br>Set the console text color.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[VGA_WIDTH](Files/console_8h#define-vga-width)** <br>VGA text mode constants and color definitions.  |
|  | **[VGA_HEIGHT](Files/console_8h#define-vga-height)**  |
|  | **[VGA_MEMORY](Files/console_8h#define-vga-memory)**  |
|  | **[VGA_BLACK](Files/console_8h#define-vga-black)**  |
|  | **[VGA_BLUE](Files/console_8h#define-vga-blue)**  |
|  | **[VGA_GREEN](Files/console_8h#define-vga-green)**  |
|  | **[VGA_CYAN](Files/console_8h#define-vga-cyan)**  |
|  | **[VGA_RED](Files/console_8h#define-vga-red)**  |
|  | **[VGA_MAGENTA](Files/console_8h#define-vga-magenta)**  |
|  | **[VGA_BROWN](Files/console_8h#define-vga-brown)**  |
|  | **[VGA_LIGHT_GREY](Files/console_8h#define-vga-light-grey)**  |
|  | **[VGA_DARK_GREY](Files/console_8h#define-vga-dark-grey)**  |
|  | **[VGA_LIGHT_BLUE](Files/console_8h#define-vga-light-blue)**  |
|  | **[VGA_LIGHT_GREEN](Files/console_8h#define-vga-light-green)**  |
|  | **[VGA_LIGHT_CYAN](Files/console_8h#define-vga-light-cyan)**  |
|  | **[VGA_LIGHT_RED](Files/console_8h#define-vga-light-red)**  |
|  | **[VGA_LIGHT_MAGENTA](Files/console_8h#define-vga-light-magenta)**  |
|  | **[VGA_LIGHT_BROWN](Files/console_8h#define-vga-light-brown)**  |
|  | **[VGA_WHITE](Files/console_8h#define-vga-white)**  |
|  | **[VGA_YELLOW](Files/console_8h#define-vga-yellow)**  |
|  | **[console_write_dec](Files/console_8h#define-console-write-dec)**(value) <br>Output a value to the console, automatically selecting the correct function based on the type of value.  |


## Functions Documentation

### function console_init

```cpp
void console_init(
    void 
)
```

Initialize the console. 

### function console_clear

```cpp
void console_clear(
    void 
)
```

Clear the console screen. 

### function console_putchar

```cpp
void console_putchar(
    char c
)
```

Output a character to the console. 

**Parameters**: 

  * **c** The character to output 


### function console_write

```cpp
void console_write(
    const char * str
)
```

Output a string to the console. 

**Parameters**: 

  * **str** The null-terminated string to output 


### function console_write_hex

```cpp
void console_write_hex(
    uint32_t val
)
```

Output a hexadecimal value to the console. 

**Parameters**: 

  * **val** The value to output in hexadecimal 


### function console_write_dec_u64

```cpp
void console_write_dec_u64(
    uint64_t val
)
```

Output a 64-bit unsigned decimal value to the console. 

**Parameters**: 

  * **val** The value to output in decimal 


### function console_write_dec_s64

```cpp
void console_write_dec_s64(
    int64_t val
)
```

Output a 64-bit signed decimal value to the console. 

**Parameters**: 

  * **val** The value to output in decimal 


### function console_write_float_f32

```cpp
void console_write_float_f32(
    float32_t val
)
```

Output a 32-bit floating-point value to the console. 

**Parameters**: 

  * **val** The value to output 


### function console_write_float_f64

```cpp
void console_write_float_f64(
    float64_t val
)
```

Output a 64-bit floating-point value to the console. 

**Parameters**: 

  * **val** The value to output 


### function console_set_color

```cpp
void console_set_color(
    uint8_t fg,
    uint8_t bg
)
```

Set the console text color. 

**Parameters**: 

  * **fg** The foreground color 
  * **bg** The background color 




## Macros Documentation

### define VGA_WIDTH

```cpp
#define VGA_WIDTH 80
```

VGA text mode constants and color definitions. 

### define VGA_HEIGHT

```cpp
#define VGA_HEIGHT 25
```


### define VGA_MEMORY

```cpp
#define VGA_MEMORY 0xC00B8000
```


### define VGA_BLACK

```cpp
#define VGA_BLACK 0
```


### define VGA_BLUE

```cpp
#define VGA_BLUE 1
```


### define VGA_GREEN

```cpp
#define VGA_GREEN 2
```


### define VGA_CYAN

```cpp
#define VGA_CYAN 3
```


### define VGA_RED

```cpp
#define VGA_RED 4
```


### define VGA_MAGENTA

```cpp
#define VGA_MAGENTA 5
```


### define VGA_BROWN

```cpp
#define VGA_BROWN 6
```


### define VGA_LIGHT_GREY

```cpp
#define VGA_LIGHT_GREY 7
```


### define VGA_DARK_GREY

```cpp
#define VGA_DARK_GREY 8
```


### define VGA_LIGHT_BLUE

```cpp
#define VGA_LIGHT_BLUE 9
```


### define VGA_LIGHT_GREEN

```cpp
#define VGA_LIGHT_GREEN 10
```


### define VGA_LIGHT_CYAN

```cpp
#define VGA_LIGHT_CYAN 11
```


### define VGA_LIGHT_RED

```cpp
#define VGA_LIGHT_RED 12
```


### define VGA_LIGHT_MAGENTA

```cpp
#define VGA_LIGHT_MAGENTA 13
```


### define VGA_LIGHT_BROWN

```cpp
#define VGA_LIGHT_BROWN 14
```


### define VGA_WHITE

```cpp
#define VGA_WHITE 15
```


### define VGA_YELLOW

```cpp
#define VGA_YELLOW 16
```


### define console_write_dec

```cpp
#define console_write_dec(
    value
)
    GENERIC((value),                                    \
        unsigned char:      console_write_dec_u64,      \
        unsigned short:     console_write_dec_u64,      \
        unsigned int:       console_write_dec_u64,      \
        unsigned long:      console_write_dec_u64,      \
        unsigned long long: console_write_dec_u64,      \
        signed char:        console_write_dec_s64,      \
        signed short:       console_write_dec_s64,      \
        signed int:         console_write_dec_s64,      \
        signed long:        console_write_dec_s64,      \
        signed long long:   console_write_dec_s64,      \
        float:              console_write_float_f32,    \
        double:             console_write_float_f64     \
    )((value))
```

Output a value to the console, automatically selecting the correct function based on the type of value. 

**Parameters**: 

  * **value** The value to output (can be any integer or floating-point type) 


## Source code

```cpp
#ifndef KERNEL_CONSOLE_H
#define KERNEL_CONSOLE_H

#include "../../shared/types.h"

#define VGA_WIDTH   80
#define VGA_HEIGHT  25
#define VGA_MEMORY  0xC00B8000

#define VGA_BLACK        0
#define VGA_BLUE         1
#define VGA_GREEN        2
#define VGA_CYAN         3
#define VGA_RED          4
#define VGA_MAGENTA      5
#define VGA_BROWN        6
#define VGA_LIGHT_GREY   7
#define VGA_DARK_GREY    8
#define VGA_LIGHT_BLUE   9
#define VGA_LIGHT_GREEN  10
#define VGA_LIGHT_CYAN   11
#define VGA_LIGHT_RED    12
#define VGA_LIGHT_MAGENTA 13
#define VGA_LIGHT_BROWN  14
#define VGA_WHITE        15
#define VGA_YELLOW       16

void console_init(void);

void console_clear(void);

void console_putchar(char c);

void console_write(const char* str);

void console_write_hex(uint32_t val);

void console_write_dec_u64(uint64_t val);

void console_write_dec_s64(int64_t val);

void console_write_float_f32(float32_t val);

void console_write_float_f64(float64_t val);

#define console_write_dec(value)                        \
    GENERIC((value),                                    \
        unsigned char:      console_write_dec_u64,      \
        unsigned short:     console_write_dec_u64,      \
        unsigned int:       console_write_dec_u64,      \
        unsigned long:      console_write_dec_u64,      \
        unsigned long long: console_write_dec_u64,      \
        signed char:        console_write_dec_s64,      \
        signed short:       console_write_dec_s64,      \
        signed int:         console_write_dec_s64,      \
        signed long:        console_write_dec_s64,      \
        signed long long:   console_write_dec_s64,      \
        float:              console_write_float_f32,    \
        double:             console_write_float_f64     \
    )((value))

void console_set_color(uint8_t fg, uint8_t bg);

#endif
```


-------------------------------

Updated on 2026-10-29 at 06:11:06 +0000
