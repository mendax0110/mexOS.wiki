---
title: kernel/ui/vterm.c

---

# kernel/ui/vterm.c



## Functions

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[vga_entry_color](Files/vterm_8c#function-vga-entry-color)**(const uint8_t fg, const uint8_t bg) |
| uint16_t | **[vga_entry](Files/vterm_8c#function-vga-entry)**(const unsigned char c, const uint8_t color) |
| void | **[vterm_init](Files/vterm_8c#function-vterm-init)**(void )<br>Initialize the virtual terminal subsystem.  |
| struct [vterm](Classes/structvterm) * | **[vterm_get](Files/vterm_8c#function-vterm-get)**(uint8_t id)<br>Get a virtual terminal by ID.  |
| struct [vterm](Classes/structvterm) * | **[vterm_get_active](Files/vterm_8c#function-vterm-get-active)**(void )<br>Get the currently active terminal.  |
| uint8_t | **[vterm_get_active_id](Files/vterm_8c#function-vterm-get-active-id)**(void )<br>Get the ID of the currently active terminal.  |
| int | **[vterm_switch](Files/vterm_8c#function-vterm-switch)**(uint8_t id)<br>Switch to a different virtual terminal.  |
| void | **[vterm_scroll](Files/vterm_8c#function-vterm-scroll)**(struct [vterm](Classes/structvterm) * vt) |
| void | **[vterm_putchar_internal](Files/vterm_8c#function-vterm-putchar-internal)**(struct [vterm](Classes/structvterm) * vt, const char c, const bool do_refresh) |
| void | **[vterm_putchar](Files/vterm_8c#function-vterm-putchar)**(struct [vterm](Classes/structvterm) * vt, char c)<br>Write a character to a virtual terminal.  |
| void | **[vterm_write](Files/vterm_8c#function-vterm-write)**(struct [vterm](Classes/structvterm) * vt, const char * str)<br>Write a string to a virtual terminal.  |
| void | **[vterm_write_dec_u64](Files/vterm_8c#function-vterm-write-dec-u64)**(struct [vterm](Classes/structvterm) * vt, uint64_t val)<br>Write a unsigned decimal number to a virtual terminal.  |
| void | **[vterm_write_dec_s64](Files/vterm_8c#function-vterm-write-dec-s64)**(struct [vterm](Classes/structvterm) * vt, int64_t val)<br>Write a signed decimal number to a virtual terminal.  |
| void | **[vterm_write_float_f32](Files/vterm_8c#function-vterm-write-float-f32)**(struct [vterm](Classes/structvterm) * vt, float32_t val)<br>Write a 32-bit floating-point number to a virtual terminal.  |
| void | **[vterm_write_float_f64](Files/vterm_8c#function-vterm-write-float-f64)**(struct [vterm](Classes/structvterm) * vt, float64_t val)<br>Write a 64-bit floating-point number to a virtual terminal.  |
| void | **[vterm_clear](Files/vterm_8c#function-vterm-clear)**(struct [vterm](Classes/structvterm) * vt)<br>Clear a virtual terminal.  |
| void | **[vterm_set_color](Files/vterm_8c#function-vterm-set-color)**(struct [vterm](Classes/structvterm) * vt, uint8_t fg, uint8_t bg)<br>Set the color for a virtual terminal.  |
| void | **[vterm_set_owner](Files/vterm_8c#function-vterm-set-owner)**(uint8_t id, pid_t pid)<br>Set the owner process of a virtual terminal.  |
| int | **[vterm_get_by_pid](Files/vterm_8c#function-vterm-get-by-pid)**(pid_t pid)<br>Get the terminal assigned to a process.  |
| void | **[vterm_refresh](Files/vterm_8c#function-vterm-refresh)**(void )<br>Refresh the display with the active terminal's buffer.  |
| void | **[vterm_scroll_up](Files/vterm_8c#function-vterm-scroll-up)**(struct [vterm](Classes/structvterm) * vt, uint32_t lines)<br>Scroll the terminal view up (PageUp).  |
| void | **[vterm_scroll_down](Files/vterm_8c#function-vterm-scroll-down)**(struct [vterm](Classes/structvterm) * vt, uint32_t lines)<br>Scroll the terminal view down (PageDown).  |
| void | **[vterm_scroll_reset](Files/vterm_8c#function-vterm-scroll-reset)**(struct [vterm](Classes/structvterm) * vt)<br>Reset scroll position to bottom (current output).  |
| bool | **[vterm_handle_switch](Files/vterm_8c#function-vterm-handle-switch)**(uint8_t scancode)<br>Handle keyboard shortcut for terminal switching and scrolling.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [vterm](Classes/structvterm)[VTERM_MAX_COUNT] | **[terminals](Files/vterm_8c#variable-terminals)**  |
| uint8_t | **[active_terminal](Files/vterm_8c#variable-active-terminal)**  |
| uint16_t * | **[vga_buffer](Files/vterm_8c#variable-vga-buffer)**  |
| const char *[VTERM_MAX_COUNT] | **[terminal_names](Files/vterm_8c#variable-terminal-names)**  |
| uint8_t | **[ctrl_pressed](Files/vterm_8c#variable-ctrl-pressed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[VGA_MEMORY](Files/vterm_8c#define-vga-memory)**  |
|  | **[SCANCODE_PAGEUP](Files/vterm_8c#define-scancode-pageup)**  |
|  | **[SCANCODE_PAGEDOWN](Files/vterm_8c#define-scancode-pagedown)**  |
|  | **[SCANCODE_HOME](Files/vterm_8c#define-scancode-home)**  |
|  | **[SCANCODE_END](Files/vterm_8c#define-scancode-end)**  |
|  | **[SCANCODE_CTRL_PRESS](Files/vterm_8c#define-scancode-ctrl-press)**  |
|  | **[SCANCODE_CTRL_RELEASE](Files/vterm_8c#define-scancode-ctrl-release)**  |
|  | **[SCANCODE_1](Files/vterm_8c#define-scancode-1)**  |
|  | **[SCANCODE_2](Files/vterm_8c#define-scancode-2)**  |
|  | **[SCANCODE_3](Files/vterm_8c#define-scancode-3)**  |
|  | **[SCANCODE_4](Files/vterm_8c#define-scancode-4)**  |


## Functions Documentation

### function vga_entry_color

```cpp
static uint8_t vga_entry_color(
    const uint8_t fg,
    const uint8_t bg
)
```


### function vga_entry

```cpp
static uint16_t vga_entry(
    const unsigned char c,
    const uint8_t color
)
```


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

### function vterm_scroll

```cpp
static void vterm_scroll(
    struct vterm * vt
)
```


### function vterm_putchar_internal

```cpp
static void vterm_putchar_internal(
    struct vterm * vt,
    const char c,
    const bool do_refresh
)
```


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


## Attributes Documentation

### variable terminals

```cpp
static struct vterm[VTERM_MAX_COUNT] terminals;
```


### variable active_terminal

```cpp
static uint8_t active_terminal = 0;
```


### variable vga_buffer

```cpp
static uint16_t * vga_buffer = (uint16_t*)VGA_MEMORY;
```


### variable terminal_names

```cpp
static const char *[VTERM_MAX_COUNT] terminal_names = {
        "console",
        "init",
        "user1",
        "user2"
};
```


### variable ctrl_pressed

```cpp
static uint8_t ctrl_pressed = 0;
```



## Macros Documentation

### define VGA_MEMORY

```cpp
#define VGA_MEMORY 0xC00B8000
```


### define SCANCODE_PAGEUP

```cpp
#define SCANCODE_PAGEUP 0x49
```


### define SCANCODE_PAGEDOWN

```cpp
#define SCANCODE_PAGEDOWN 0x51
```


### define SCANCODE_HOME

```cpp
#define SCANCODE_HOME 0x47
```


### define SCANCODE_END

```cpp
#define SCANCODE_END 0x4F
```


### define SCANCODE_CTRL_PRESS

```cpp
#define SCANCODE_CTRL_PRESS 0x1D
```


### define SCANCODE_CTRL_RELEASE

```cpp
#define SCANCODE_CTRL_RELEASE 0x9D
```


### define SCANCODE_1

```cpp
#define SCANCODE_1 0x3B
```


### define SCANCODE_2

```cpp
#define SCANCODE_2 0x3C
```


### define SCANCODE_3

```cpp
#define SCANCODE_3 0x3D
```


### define SCANCODE_4

```cpp
#define SCANCODE_4 0x3E
```


## Source code

```cpp
#include "vterm.h"
#include "drivers/char/serial.h"
#include "lib/log.h"
#include "lib/string.h"
#include "arch/i686/arch.h"

#define VGA_MEMORY 0xC00B8000

static struct vterm terminals[VTERM_MAX_COUNT];
static uint8_t active_terminal = 0;
static uint16_t* vga_buffer = (uint16_t*)VGA_MEMORY;

static const char* terminal_names[VTERM_MAX_COUNT] = {
        "console",
        "init",
        "user1",
        "user2"
};

static uint8_t ctrl_pressed = 0;

#define SCANCODE_PAGEUP   0x49
#define SCANCODE_PAGEDOWN 0x51
#define SCANCODE_HOME     0x47
#define SCANCODE_END      0x4F
#define SCANCODE_CTRL_PRESS 0x1D
#define SCANCODE_CTRL_RELEASE 0x9D
#define SCANCODE_1 0x3B
#define SCANCODE_2 0x3C
#define SCANCODE_3 0x3D
#define SCANCODE_4 0x3E


static uint8_t vga_entry_color(const uint8_t fg, const uint8_t bg)
{
    return fg | (bg << 4);
}

static uint16_t vga_entry(const unsigned char c, const uint8_t color)
{
    return (uint16_t)c | ((uint16_t)color << 8);
}

void vterm_init(void)
{
    log_info("Initializing virtual terminals");

    for (int i = 0; i < VTERM_MAX_COUNT; i++)
    {
        struct vterm* vt = &terminals[i];

        memset(vt->buffer, 0, sizeof(vt->buffer));
        vt->cursor_row = 0;
        vt->cursor_col = 0;
        vt->scroll_offset = 0;
        vt->total_lines = 0;
        vt->color = vga_entry_color(7, 0);
        vt->owner_pid = -1;
        vt->active = (i == 0);
        strncpy(vt->name, terminal_names[i], 15);
        vt->name[15] = '\0';

        for (int j = 0; j < VTERM_BUFFER_SIZE; j++)
        {
            vt->buffer[j] = vga_entry(' ', vt->color);
        }
    }

    active_terminal = 0;
    vterm_refresh();

    log_info("Virtual terminals initialized (4 terminals, 200 line scrollback)");
}

struct vterm* vterm_get(const uint8_t id)
{
    if (id >= VTERM_MAX_COUNT)
    {
        return NULL;
    }
    return &terminals[id];
}

struct vterm* vterm_get_active(void)
{
    return &terminals[active_terminal];
}

uint8_t vterm_get_active_id(void)
{
    return active_terminal;
}

int vterm_switch(const uint8_t id)
{
    if (id >= VTERM_MAX_COUNT)
    {
        return -1;
    }

    if (id == active_terminal)
    {
        return 0;
    }

    terminals[active_terminal].active = false;
    active_terminal = id;
    terminals[active_terminal].active = true;

    vterm_refresh();

    return 0;
}

static void vterm_scroll(struct vterm* vt)
{
    for (uint32_t y = 0; y < VTERM_SCROLLBACK - 1; y++)
    {
        for (uint32_t x = 0; x < VTERM_WIDTH; x++)
        {
            vt->buffer[y * VTERM_WIDTH + x] = vt->buffer[((y + 1) * VTERM_WIDTH) + x];
        }
    }

    for (uint32_t x = 0; x < VTERM_WIDTH; x++)
    {
        vt->buffer[((VTERM_SCROLLBACK - 1) * VTERM_WIDTH) + x] = vga_entry(' ', vt->color);
    }

    if (vt->total_lines < VTERM_SCROLLBACK)
    {
        vt->total_lines++;
    }

    vt->cursor_row = VTERM_SCROLLBACK - 1;
    vt->scroll_offset = 0;
}

static void vterm_putchar_internal(struct vterm* vt, const char c, const bool do_refresh)
{
    if (vt == NULL)
    {
        return;
    }

    vt->scroll_offset = 0;

    if (c == '\f')
    {
        vterm_clear(vt);
        if (do_refresh)
        {
            vterm_refresh();
            return;
        }
    }

    if (c == '\n')
    {
        vt->cursor_col = 0;
        if (++vt->cursor_row >= VTERM_SCROLLBACK)
        {
            vterm_scroll(vt);
        }
        if (vt->total_lines < vt->cursor_row + 1)
        {
            vt->total_lines = vt->cursor_row + 1;
        }
    }
    else if (c == '\r')
    {
        vt->cursor_col = 0;
    }
    else if (c == '\b')
    {
        if (vt->cursor_col > 0)
        {
            vt->cursor_col--;
            vt->buffer[(vt->cursor_row * VTERM_WIDTH) + vt->cursor_col] = vga_entry(' ', vt->color);
        }
    }
    else if (c == '\t')
    {
        vt->cursor_col = (vt->cursor_col + 8) & ~7;
        if (vt->cursor_col >= VTERM_WIDTH)
        {
            vt->cursor_col = 0;
            if (++vt->cursor_row >= VTERM_SCROLLBACK)
            {
                vterm_scroll(vt);
            }
        }
    }
    else if (c >= 0x20 && c < 0x7F)
    {
        vt->buffer[(vt->cursor_row * VTERM_WIDTH) + vt->cursor_col] = vga_entry(c, vt->color);
        if (++vt->cursor_col >= VTERM_WIDTH)
        {
            vt->cursor_col = 0;
            if (++vt->cursor_row >= VTERM_SCROLLBACK)
            {
                vterm_scroll(vt);
            }
        }
        if (vt->total_lines < vt->cursor_row + 1)
        {
            vt->total_lines = vt->cursor_row + 1;
        }
    }

    if (do_refresh && vt->active)
    {
        vterm_refresh();
    }
}

void vterm_putchar(struct vterm* vt, const char c)
{
    serial_write(c);
    vterm_putchar_internal(vt, c, true);
}

void vterm_write(struct vterm* vt, const char* str)
{
    if (vt == NULL || str == NULL)
    {
        return;
    }

    while (*str)
    {
        serial_write(*str);
        vterm_putchar_internal(vt, *str++, false);
    }

    if (vt->active)
    {
        vterm_refresh();
    }
}

void vterm_write_dec_u64(struct vterm* vt, uint64_t val)
{
    if (vt == NULL)
    {
        return;
    }

    char buf[21];
    char* ptr = buf + sizeof(buf) - 1;
    *ptr = '\0';

    if (val == 0)
    {
        vterm_putchar(vt, '0');
        return;
    }

    while (val > 0)
    {
        *--ptr = '0' + (val % 10);
        val /= 10;
    }

    vterm_write(vt, ptr);
}

void vterm_write_dec_s64(struct vterm* vt, const int64_t val)
{
    if (vt == NULL)
    {
        return;
    }

    if (val < 0)
    {
        vterm_putchar(vt, '-');

        const uint64_t magnitude = (uint64_t)(-(val + 1)) + 1;
        vterm_write_dec_u64(vt, magnitude);
        return;
    }

    vterm_write_dec_u64(vt, (uint64_t)val);
}

void vterm_write_float_f32(struct vterm* vt, const float32_t val)
{
    if (vt == NULL)
    {
        return;
    }

    char buf[32];
    snprintf(buf, sizeof(buf), "%.6f", val);
    vterm_write(vt, buf);
}

void vterm_write_float_f64(struct vterm* vt, const float64_t val)
{
    if (vt == NULL)
    {
        return;
    }

    char buf[32];
    snprintf(buf, sizeof(buf), "%.6f", val);
    vterm_write(vt, buf);
}

void vterm_clear(struct vterm* vt)
{
    if (vt == NULL)
    {
        return;
    }

    for (int i = 0; i < VTERM_BUFFER_SIZE; i++)
    {
        vt->buffer[i] = vga_entry(' ', vt->color);
    }

    vt->cursor_row = 0;
    vt->cursor_col = 0;
    vt->scroll_offset = 0;
    vt->total_lines = 0;

    if (vt->active)
    {
        vterm_refresh();
    }
}

void vterm_set_color(struct vterm* vt, const uint8_t fg, const uint8_t bg)
{
    if (vt == NULL)
    {
        return;
    }

    vt->color = vga_entry_color(fg, bg);
}

void vterm_set_owner(const uint8_t id, const pid_t pid)
{
    if (id >= VTERM_MAX_COUNT)
    {
        return;
    }

    terminals[id].owner_pid = pid;
}

int vterm_get_by_pid(const pid_t pid)
{
    for (int i = 0; i < VTERM_MAX_COUNT; i++)
    {
        if (terminals[i].owner_pid == pid)
        {
            return i;
        }
    }
    return -1;
}

void vterm_refresh(void)
{
    struct vterm* vt = &terminals[active_terminal];

    uint32_t view_start = 0;
    if (vt->scroll_offset == 0)
    {
        if (vt->cursor_row >= VTERM_HEIGHT)
        {
            view_start = (vt->cursor_row - VTERM_HEIGHT + 1) * VTERM_WIDTH;
        }
        else
        {
            view_start = 0;
        }
    }
    else
    {
        uint32_t current_view_end = vt->cursor_row + 1;
        if (current_view_end < VTERM_HEIGHT)
        {
            current_view_end = VTERM_HEIGHT;
        }
        const uint32_t max_offset = current_view_end > VTERM_HEIGHT ? current_view_end - VTERM_HEIGHT : 0;
        if (vt->scroll_offset > max_offset)
        {
            vt->scroll_offset = max_offset;
        }
        view_start = (current_view_end - VTERM_HEIGHT - vt->scroll_offset) * VTERM_WIDTH;
    }

    memcpy(vga_buffer, vt->buffer + view_start, VTERM_VISIBLE_SIZE * sizeof(uint16_t));

    if (vt->scroll_offset == 0)
    {
        uint32_t visible_row = vt->cursor_row;
        if (visible_row >= VTERM_HEIGHT)
        {
            visible_row = VTERM_HEIGHT - 1;
        }
        const uint16_t cursor_pos = visible_row * VTERM_WIDTH + vt->cursor_col;
        outb(0x3D4, 0x0F);
        outb(0x3D5, (uint8_t)(cursor_pos & 0xFF));
        outb(0x3D4, 0x0E);
        outb(0x3D5, (uint8_t)((cursor_pos >> 8) & 0xFF));
    }
    else
    {
        outb(0x3D4, 0x0F);
        outb(0x3D5, 0xFF);
        outb(0x3D4, 0x0E);
        outb(0x3D5, 0xFF);
    }
}

void vterm_scroll_up(struct vterm* vt, const uint32_t lines)
{
    if (vt == NULL)
    {
        return;
    }

    uint32_t current_view_end = vt->cursor_row + 1;
    if (current_view_end < VTERM_HEIGHT)
    {
        current_view_end = VTERM_HEIGHT;
    }
    const uint32_t max_offset = current_view_end > VTERM_HEIGHT ? current_view_end - VTERM_HEIGHT : 0;

    vt->scroll_offset += lines;
    if (vt->scroll_offset > max_offset)
    {
        vt->scroll_offset = max_offset;
    }

    if (vt->active)
    {
        vterm_refresh();
    }
}

void vterm_scroll_down(struct vterm* vt, const uint32_t lines)
{
    if (vt == NULL)
    {
        return;
    }

    if (vt->scroll_offset >= lines)
    {
        vt->scroll_offset -= lines;
    }
    else
    {
        vt->scroll_offset = 0;
    }

    if (vt->active)
    {
        vterm_refresh();
    }
}

void vterm_scroll_reset(struct vterm* vt)
{
    if (vt == NULL)
    {
        return;
    }

    vt->scroll_offset = 0;

    if (vt->active)
    {
        vterm_refresh();
    }
}

bool vterm_handle_switch(const uint8_t scancode)
{
    if (scancode == SCANCODE_CTRL_PRESS)
    {
        ctrl_pressed = 1;
        return false;
    }

    if (scancode == SCANCODE_CTRL_RELEASE)
    {
        ctrl_pressed = 0;
        return false;
    }

    struct vterm* vt = vterm_get_active();

    if (scancode == SCANCODE_PAGEUP)
    {
        vterm_scroll_up(vt, VTERM_HEIGHT - 1);
        return true;
    }

    if (scancode == SCANCODE_PAGEDOWN)
    {
        vterm_scroll_down(vt, VTERM_HEIGHT - 1);
        return true;
    }

    if (scancode == SCANCODE_HOME && ctrl_pressed)
    {
        if (vt)
        {
            uint32_t current_view_end = vt->cursor_row + 1;
            if (current_view_end < VTERM_HEIGHT)
            {
                current_view_end = VTERM_HEIGHT;
            }
            vt->scroll_offset = current_view_end > VTERM_HEIGHT ? current_view_end - VTERM_HEIGHT : 0;
            vterm_refresh();
        }
        return true;
    }

    if (scancode == SCANCODE_END && ctrl_pressed)
    {
        vterm_scroll_reset(vt);
        return true;
    }

    if (!ctrl_pressed)
    {
        return false;
    }

    uint8_t new_term = 0xFF;
    switch (scancode)
    {
        case SCANCODE_1: new_term = 0; break;  // F1
        case SCANCODE_2: new_term = 1; break;  // F2
        case SCANCODE_3: new_term = 2; break;  // F3
        case SCANCODE_4: new_term = 3; break;  // F4
        default: return false;
    }

    if (new_term < VTERM_MAX_COUNT && new_term != active_terminal)
    {
        log_info_fmt("Switching to terminal %d", new_term);
        vterm_switch(new_term);
        return true;
    }

    return false;
}
```


-------------------------------

Updated on 2026-12-06 at 13:03:54 +0000
