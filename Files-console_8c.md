---
title: kernel/ui/console.c

---

# kernel/ui/console.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[console_init](Files/console_8c#function-console-init)**(void )<br>Initialize the console.  |
| void | **[console_clear](Files/console_8c#function-console-clear)**(void )<br>Clear the console screen.  |
| void | **[console_putchar](Files/console_8c#function-console-putchar)**(char c)<br>Output a character to the console.  |
| void | **[console_write](Files/console_8c#function-console-write)**(const char * str)<br>Output a string to the console.  |
| void | **[console_write_hex](Files/console_8c#function-console-write-hex)**(uint32_t val)<br>Output a hexadecimal value to the console.  |
| void | **[console_write_dec_s64](Files/console_8c#function-console-write-dec-s64)**(int64_t val)<br>Output a 64-bit signed decimal value to the console.  |
| void | **[console_write_dec_u64](Files/console_8c#function-console-write-dec-u64)**(uint64_t val)<br>Output a 64-bit unsigned decimal value to the console.  |
| void | **[console_write_float_f32](Files/console_8c#function-console-write-float-f32)**(float32_t val)<br>Output a 32-bit floating-point value to the console.  |
| void | **[console_write_float_f64](Files/console_8c#function-console-write-float-f64)**(float64_t val)<br>Output a 64-bit floating-point value to the console.  |
| void | **[console_set_color](Files/console_8c#function-console-set-color)**(uint8_t fg, uint8_t bg)<br>Set the console text color.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[vterm_initialized](Files/console_8c#variable-vterm-initialized)**  |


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


### function console_write_dec_s64

```cpp
void console_write_dec_s64(
    int64_t val
)
```

Output a 64-bit signed decimal value to the console. 

**Parameters**: 

  * **val** The value to output in decimal 


### function console_write_dec_u64

```cpp
void console_write_dec_u64(
    uint64_t val
)
```

Output a 64-bit unsigned decimal value to the console. 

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



## Attributes Documentation

### variable vterm_initialized

```cpp
static uint8_t vterm_initialized = 0;
```



## Source code

```cpp
#include "console.h"
#include "vterm.h"
#include "drivers/char/serial.h"
#include "lib/string.h"

static uint8_t vterm_initialized = 0;

void console_init(void)
{
    serial_init();
    vterm_init();
    vterm_initialized = 1;
}

void console_clear(void)
{
    if (vterm_initialized)
    {
        vterm_clear(vterm_get_active());
    }
}

void console_putchar(const char c)
{
    if (vterm_initialized)
    {
        vterm_putchar(vterm_get_active(), c);
    }
    else
    {
        serial_write(c);
    }
    serial_flush();
}

void console_write(const char* str)
{
    if (vterm_initialized)
    {
        vterm_write(vterm_get_active(), str);
    }
    else
    {
        while (*str)
        {
            serial_write(*str++);
        }
    }
    serial_flush();
}

void console_write_hex(uint32_t val)
{
    console_write("0x");
    char buf[9];
    for (int i = 7; i >= 0; i--)
    {
        const uint8_t digit = val & 0xF;
        buf[i] = digit < 10 ? '0' + digit : 'A' + digit - 10;
        val >>= 4;
    }
    buf[8] = '\0';
    console_write(buf);
}

void console_write_dec_s64(int64_t val)
{
    if (vterm_initialized)
    {
        vterm_write_dec_s64(vterm_get_active(), val);
    }
    else
    {
        if (val < 0)
        {
            serial_write('-');
            val = -val;
        }
        console_write_dec((uint32_t)val);
    }
    serial_flush();
}

void console_write_dec_u64(uint64_t val)
{
    if (vterm_initialized)
    {
        vterm_write_dec_u64(vterm_get_active(), val);
    }
    else
    {
        char buf[21];
        char* ptr = buf + sizeof(buf) - 1;
        *ptr = '\0';

        if (val == 0)
        {
            serial_write('0');
            return;
        }

        while (val > 0)
        {
            *--ptr = '0' + (val % 10);
            val /= 10;
        }
        while (*ptr)
        {
            serial_write(*ptr++);
        }
    }
    serial_flush();
}

void console_write_float_f32(const float32_t val)
{
    if (vterm_initialized)
    {
        vterm_write_float_f32(vterm_get_active(), val);
    }
    else
    {
        char buf[32];
        snprintf(buf, sizeof(buf), "%.6f", val);
        console_write(buf);
    }
}

void console_write_float_f64(const float64_t val)
{
    if (vterm_initialized)
    {
        vterm_write_float_f64(vterm_get_active(), val);
    }
    else
    {
        char buf[32];
        snprintf(buf, sizeof(buf), "%.6f", val);
        console_write(buf);
    }
}

void console_set_color(const uint8_t fg, const uint8_t bg)
{
    if (vterm_initialized)
    {
        vterm_set_color(vterm_get_active(), fg, bg);
    }
}
```


-------------------------------

Updated on 2026-12-06 at 13:36:03 +0000
