---
title: kernel/ui/vterm.h

---

# kernel/ui/vterm.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[vterm](Classes/structvterm)** <br>Virtual terminal structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vterm_init](Files/vterm_8h#function-vterm-init)**(void )<br>Initialize the virtual terminal subsystem.  |
| struct [vterm](Classes/structvterm) * | **[vterm_get](Files/vterm_8h#function-vterm-get)**(uint8_t id)<br>Get a virtual terminal by ID.  |
| struct [vterm](Classes/structvterm) * | **[vterm_get_active](Files/vterm_8h#function-vterm-get-active)**(void )<br>Get the currently active terminal.  |
| uint8_t | **[vterm_get_active_id](Files/vterm_8h#function-vterm-get-active-id)**(void )<br>Get the ID of the currently active terminal.  |
| int | **[vterm_switch](Files/vterm_8h#function-vterm-switch)**(uint8_t id)<br>Switch to a different virtual terminal.  |
| void | **[vterm_putchar](Files/vterm_8h#function-vterm-putchar)**(struct [vterm](Classes/structvterm) * vt, char c)<br>Write a character to a virtual terminal.  |
| void | **[vterm_write](Files/vterm_8h#function-vterm-write)**(struct [vterm](Classes/structvterm) * vt, const char * str)<br>Write a string to a virtual terminal.  |
| void | **[vterm_write_dec_u64](Files/vterm_8h#function-vterm-write-dec-u64)**(struct [vterm](Classes/structvterm) * vt, uint64_t val)<br>Write a unsigned decimal number to a virtual terminal.  |
| void | **[vterm_write_dec_s64](Files/vterm_8h#function-vterm-write-dec-s64)**(struct [vterm](Classes/structvterm) * vt, int64_t val)<br>Write a signed decimal number to a virtual terminal.  |
| void | **[vterm_write_float_f32](Files/vterm_8h#function-vterm-write-float-f32)**(struct [vterm](Classes/structvterm) * vt, float32_t val)<br>Write a 32-bit floating-point number to a virtual terminal.  |
| void | **[vterm_write_float_f64](Files/vterm_8h#function-vterm-write-float-f64)**(struct [vterm](Classes/structvterm) * vt, float64_t val)<br>Write a 64-bit floating-point number to a virtual terminal.  |
| void | **[vterm_clear](Files/vterm_8h#function-vterm-clear)**(struct [vterm](Classes/structvterm) * vt)<br>Clear a virtual terminal.  |
| void | **[vterm_set_color](Files/vterm_8h#function-vterm-set-color)**(struct [vterm](Classes/structvterm) * vt, uint8_t fg, uint8_t bg)<br>Set the color for a virtual terminal.  |
| void | **[vterm_set_owner](Files/vterm_8h#function-vterm-set-owner)**(uint8_t id, pid_t pid)<br>Set the owner process of a virtual terminal.  |
| int | **[vterm_get_by_pid](Files/vterm_8h#function-vterm-get-by-pid)**(pid_t pid)<br>Get the terminal assigned to a process.  |
| void | **[vterm_refresh](Files/vterm_8h#function-vterm-refresh)**(void )<br>Refresh the display with the active terminal's buffer.  |
| void | **[vterm_scroll_up](Files/vterm_8h#function-vterm-scroll-up)**(struct [vterm](Classes/structvterm) * vt, uint32_t lines)<br>Scroll the terminal view up (PageUp).  |
| void | **[vterm_scroll_down](Files/vterm_8h#function-vterm-scroll-down)**(struct [vterm](Classes/structvterm) * vt, uint32_t lines)<br>Scroll the terminal view down (PageDown).  |
| void | **[vterm_scroll_reset](Files/vterm_8h#function-vterm-scroll-reset)**(struct [vterm](Classes/structvterm) * vt)<br>Reset scroll position to bottom (current output).  |
| bool | **[vterm_handle_switch](Files/vterm_8h#function-vterm-handle-switch)**(uint8_t scancode)<br>Handle keyboard shortcut for terminal switching and scrolling.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[VTERM_MAX_COUNT](Files/vterm_8h#define-vterm-max-count)** <br>Maximum number of virtual terminals.  |
|  | **[VTERM_WIDTH](Files/vterm_8h#define-vterm-width)** <br>Terminal dimensions.  |
|  | **[VTERM_HEIGHT](Files/vterm_8h#define-vterm-height)**  |
|  | **[VTERM_SCROLLBACK](Files/vterm_8h#define-vterm-scrollback)**  |
|  | **[VTERM_BUFFER_SIZE](Files/vterm_8h#define-vterm-buffer-size)**  |
|  | **[VTERM_VISIBLE_SIZE](Files/vterm_8h#define-vterm-visible-size)**  |
|  | **[VTERM_CONSOLE](Files/vterm_8h#define-vterm-console)** <br>Terminal IDs.  |
|  | **[VTERM_INIT](Files/vterm_8h#define-vterm-init)**  |
|  | **[VTERM_USER1](Files/vterm_8h#define-vterm-user1)**  |
|  | **[VTERM_USER2](Files/vterm_8h#define-vterm-user2)**  |
|  | **[vterm_write_dec](Files/vterm_8h#define-vterm-write-dec)**(vt, value) <br>Write a decimal number to a virtual terminal, automatically selecting the correct function based on the type of value.  |


## Functions Documentation

### function vterm_init

```cpp
void vterm_init(
    void 
)
```

Initialize the virtual terminal subsystem. 

### function vterm_get

```cpp
struct vterm * vterm_get(
    uint8_t id
)
```

Get a virtual terminal by ID. 

**Parameters**: 

  * **id** Terminal ID (0 to VTERM_MAX_COUNT-1) 


**Return**: Pointer to the terminal, or NULL if invalid ID 

### function vterm_get_active

```cpp
struct vterm * vterm_get_active(
    void 
)
```

Get the currently active terminal. 

**Return**: Pointer to the active terminal 

### function vterm_get_active_id

```cpp
uint8_t vterm_get_active_id(
    void 
)
```

Get the ID of the currently active terminal. 

**Return**: Active terminal ID 

### function vterm_switch

```cpp
int vterm_switch(
    uint8_t id
)
```

Switch to a different virtual terminal. 

**Parameters**: 

  * **id** Terminal ID to switch to 


**Return**: 0 on success, -1 on error 

### function vterm_putchar

```cpp
void vterm_putchar(
    struct vterm * vt,
    char c
)
```

Write a character to a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **c** Character to write 


### function vterm_write

```cpp
void vterm_write(
    struct vterm * vt,
    const char * str
)
```

Write a string to a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **str** Null-terminated string to write 


### function vterm_write_dec_u64

```cpp
void vterm_write_dec_u64(
    struct vterm * vt,
    uint64_t val
)
```

Write a unsigned decimal number to a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **val** Value to write 


### function vterm_write_dec_s64

```cpp
void vterm_write_dec_s64(
    struct vterm * vt,
    int64_t val
)
```

Write a signed decimal number to a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **val** Value to write 


### function vterm_write_float_f32

```cpp
void vterm_write_float_f32(
    struct vterm * vt,
    float32_t val
)
```

Write a 32-bit floating-point number to a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **val** Value to write 


### function vterm_write_float_f64

```cpp
void vterm_write_float_f64(
    struct vterm * vt,
    float64_t val
)
```

Write a 64-bit floating-point number to a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **val** Value to write 


### function vterm_clear

```cpp
void vterm_clear(
    struct vterm * vt
)
```

Clear a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 


### function vterm_set_color

```cpp
void vterm_set_color(
    struct vterm * vt,
    uint8_t fg,
    uint8_t bg
)
```

Set the color for a virtual terminal. 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **fg** Foreground color 
  * **bg** Background color 


### function vterm_set_owner

```cpp
void vterm_set_owner(
    uint8_t id,
    pid_t pid
)
```

Set the owner process of a virtual terminal. 

**Parameters**: 

  * **id** Terminal ID 
  * **pid** Owner process ID 


### function vterm_get_by_pid

```cpp
int vterm_get_by_pid(
    pid_t pid
)
```

Get the terminal assigned to a process. 

**Parameters**: 

  * **pid** Process ID 


**Return**: Terminal ID, or -1 if none assigned 

### function vterm_refresh

```cpp
void vterm_refresh(
    void 
)
```

Refresh the display with the active terminal's buffer. 

### function vterm_scroll_up

```cpp
void vterm_scroll_up(
    struct vterm * vt,
    uint32_t lines
)
```

Scroll the terminal view up (PageUp). 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **lines** Number of lines to scroll up 


### function vterm_scroll_down

```cpp
void vterm_scroll_down(
    struct vterm * vt,
    uint32_t lines
)
```

Scroll the terminal view down (PageDown). 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 
  * **lines** Number of lines to scroll down 


### function vterm_scroll_reset

```cpp
void vterm_scroll_reset(
    struct vterm * vt
)
```

Reset scroll position to bottom (current output). 

**Parameters**: 

  * **vt** Pointer to the virtual terminal 


### function vterm_handle_switch

```cpp
bool vterm_handle_switch(
    uint8_t scancode
)
```

Handle keyboard shortcut for terminal switching and scrolling. 

**Parameters**: 

  * **scancode** Raw keyboard scancode 


**Return**: true if the scancode was handled as a switch/scroll command 



## Macros Documentation

### define VTERM_MAX_COUNT

```cpp
#define VTERM_MAX_COUNT 4
```

Maximum number of virtual terminals. 

### define VTERM_WIDTH

```cpp
#define VTERM_WIDTH 80
```

Terminal dimensions. 

### define VTERM_HEIGHT

```cpp
#define VTERM_HEIGHT 25
```


### define VTERM_SCROLLBACK

```cpp
#define VTERM_SCROLLBACK 200
```


### define VTERM_BUFFER_SIZE

```cpp
#define VTERM_BUFFER_SIZE (VTERM_WIDTH * VTERM_SCROLLBACK)
```


### define VTERM_VISIBLE_SIZE

```cpp
#define VTERM_VISIBLE_SIZE (VTERM_WIDTH * VTERM_HEIGHT)
```


### define VTERM_CONSOLE

```cpp
#define VTERM_CONSOLE 0
```

Terminal IDs. 

### define VTERM_INIT

```cpp
#define VTERM_INIT 1
```


### define VTERM_USER1

```cpp
#define VTERM_USER1 2
```


### define VTERM_USER2

```cpp
#define VTERM_USER2 3
```


### define vterm_write_dec

```cpp
#define vterm_write_dec(
    vt,
    value
)
    GENERIC((value),                                \
        unsigned char:      vterm_write_dec_u64,    \
        unsigned short:     vterm_write_dec_u64,    \
        unsigned int:       vterm_write_dec_u64,    \
        unsigned long:      vterm_write_dec_u64,    \
        unsigned long long: vterm_write_dec_u64,    \
        signed char:        vterm_write_dec_s64,    \
        signed short:       vterm_write_dec_s64,    \
        signed int:         vterm_write_dec_s64,    \
        signed long:        vterm_write_dec_s64,    \
        signed long long:   vterm_write_dec_s64,    \
        double:             vterm_write_float_f64,  \
        float:              vterm_write_float_f32   \
    )((vt), (value))
```

Write a decimal number to a virtual terminal, automatically selecting the correct function based on the type of value. 

**Parameters**: 

  * **vt** The virtual terminal to write to 
  * **value** The value to write (can be any integer type) 


## Source code

```cpp
#ifndef KERNEL_VTERM_H
#define KERNEL_VTERM_H

#include "../../shared/types.h"

#define VTERM_MAX_COUNT     4

#define VTERM_WIDTH         80
#define VTERM_HEIGHT        25
#define VTERM_SCROLLBACK    200
#define VTERM_BUFFER_SIZE   (VTERM_WIDTH * VTERM_SCROLLBACK)
#define VTERM_VISIBLE_SIZE  (VTERM_WIDTH * VTERM_HEIGHT)

#define VTERM_CONSOLE       0
#define VTERM_INIT          1
#define VTERM_USER1         2
#define VTERM_USER2         3

struct vterm
{
    uint16_t buffer[VTERM_BUFFER_SIZE];
    uint32_t cursor_row;
    uint32_t cursor_col;
    uint32_t scroll_offset;
    uint32_t total_lines;
    uint8_t color;
    pid_t owner_pid;
    bool active;
    char name[16];
};

void vterm_init(void);

struct vterm* vterm_get(uint8_t id);

struct vterm* vterm_get_active(void);

uint8_t vterm_get_active_id(void);

int vterm_switch(uint8_t id);

void vterm_putchar(struct vterm* vt, char c);

void vterm_write(struct vterm* vt, const char* str);

void vterm_write_dec_u64(struct vterm* vt, uint64_t val);

void vterm_write_dec_s64(struct vterm* vt, int64_t val);

void vterm_write_float_f32(struct vterm* vt, float32_t val);

void vterm_write_float_f64(struct vterm* vt, float64_t val);

#define vterm_write_dec(vt, value)                  \
    GENERIC((value),                                \
        unsigned char:      vterm_write_dec_u64,    \
        unsigned short:     vterm_write_dec_u64,    \
        unsigned int:       vterm_write_dec_u64,    \
        unsigned long:      vterm_write_dec_u64,    \
        unsigned long long: vterm_write_dec_u64,    \
        signed char:        vterm_write_dec_s64,    \
        signed short:       vterm_write_dec_s64,    \
        signed int:         vterm_write_dec_s64,    \
        signed long:        vterm_write_dec_s64,    \
        signed long long:   vterm_write_dec_s64,    \
        double:             vterm_write_float_f64,  \
        float:              vterm_write_float_f32   \
    )((vt), (value))

void vterm_clear(struct vterm* vt);

void vterm_set_color(struct vterm* vt, uint8_t fg, uint8_t bg);

void vterm_set_owner(uint8_t id, pid_t pid);

int vterm_get_by_pid(pid_t pid);

void vterm_refresh(void);

void vterm_scroll_up(struct vterm* vt, uint32_t lines);

void vterm_scroll_down(struct vterm* vt, uint32_t lines);

void vterm_scroll_reset(struct vterm* vt);

bool vterm_handle_switch(uint8_t scancode);

#endif
```


-------------------------------

Updated on 2026-12-14 at 19:32:30 +0000
