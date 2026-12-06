---
title: kernel/drivers/input/keyboard.c

---

# kernel/drivers/input/keyboard.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[keyboard_process_scancode](Files/keyboard_8c#function-keyboard-process-scancode)**(const uint8_t scancode) |
| void | **[keyboard_poll_controller](Files/keyboard_8c#function-keyboard-poll-controller)**(void ) |
| void | **[keyboard_callback](Files/keyboard_8c#function-keyboard-callback)**(struct [registers](Classes/structregisters) * regs) |
| void | **[keyboard_init](Files/keyboard_8c#function-keyboard-init)**(void )<br>Initialize the keyboard driver.  |
| int | **[keyboard_has_data](Files/keyboard_8c#function-keyboard-has-data)**(void )<br>Check if there is data available in the keyboard buffer.  |
| int | **[keyboard_try_getchar](Files/keyboard_8c#function-keyboard-try-getchar)**(unsigned char * out)<br>Try to get a character from keyboard or serial input without blocking.  |
| unsigned char | **[keyboard_getchar](Files/keyboard_8c#function-keyboard-getchar)**(void )<br>Get a character from the keyboard buffer.  |
| void | **[keyboard_shutdown](Files/keyboard_8c#function-keyboard-shutdown)**(void )<br>Shutdown the keyboard driver.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| unsigned char[KEYBOARD_BUFFER_SIZE] | **[key_buffer](Files/keyboard_8c#variable-key-buffer)**  |
| volatile uint32_t | **[buffer_head](Files/keyboard_8c#variable-buffer-head)**  |
| volatile uint32_t | **[buffer_tail](Files/keyboard_8c#variable-buffer-tail)**  |
| const char[] | **[scancode_ascii](Files/keyboard_8c#variable-scancode-ascii)**  |
| const char[] | **[scancode_shift](Files/keyboard_8c#variable-scancode-shift)**  |
| uint8_t | **[shift_pressed](Files/keyboard_8c#variable-shift-pressed)**  |
| uint8_t | **[extended_scancode](Files/keyboard_8c#variable-extended-scancode)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[I8042_STATUS_OUTPUT_FULL](Files/keyboard_8c#define-i8042-status-output-full)**  |
|  | **[I8042_STATUS_AUX_DATA](Files/keyboard_8c#define-i8042-status-aux-data)**  |


## Functions Documentation

### function keyboard_process_scancode

```cpp
static void keyboard_process_scancode(
    const uint8_t scancode
)
```


### function keyboard_poll_controller

```cpp
static void keyboard_poll_controller(
    void 
)
```


### function keyboard_callback

```cpp
static void keyboard_callback(
    struct registers * regs
)
```


### function keyboard_init

```cpp
void keyboard_init(
    void 
)
```

Initialize the keyboard driver. 

### function keyboard_has_data

```cpp
int keyboard_has_data(
    void 
)
```

Check if there is data available in the keyboard buffer. 

**Return**: Non-zero if data is available, zero otherwise 

### function keyboard_try_getchar

```cpp
int keyboard_try_getchar(
    unsigned char * out
)
```

Try to get a character from keyboard or serial input without blocking. 

**Parameters**: 

  * **out** Destination for the received character 


**Return**: 1 if a character was written, 0 if no input is pending 

### function keyboard_getchar

```cpp
unsigned char keyboard_getchar(
    void 
)
```

Get a character from the keyboard buffer. 

**Return**: The character, or 0 if no data is available 

### function keyboard_shutdown

```cpp
void keyboard_shutdown(
    void 
)
```

Shutdown the keyboard driver. 


## Attributes Documentation

### variable key_buffer

```cpp
static unsigned char[KEYBOARD_BUFFER_SIZE] key_buffer;
```


### variable buffer_head

```cpp
static volatile uint32_t buffer_head = 0;
```


### variable buffer_tail

```cpp
static volatile uint32_t buffer_tail = 0;
```


### variable scancode_ascii

```cpp
static const char[] scancode_ascii =
{
    0, 27, '1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '-', '=', '\b',
    '\t', 'q', 'w', 'e', 'r', 't', 'y', 'u', 'i', 'o', 'p', '[', ']', '\n',
    0, 'a', 's', 'd', 'f', 'g', 'h', 'j', 'k', 'l', ';', '\'', '`',
    0, '\\', 'z', 'x', 'c', 'v', 'b', 'n', 'm', ',', '.', '/', 0,
    '*', 0, ' ', 0
};
```


### variable scancode_shift

```cpp
static const char[] scancode_shift =
{
    0, 27, '!', '@', '#', '$', '%', '^', '&', '*', '(', ')', '_', '+', '\b',
    '\t', 'Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P', '{', '}', '\n',
    0, 'A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L', ':', '"', '~',
    0, '|', 'Z', 'X', 'C', 'V', 'B', 'N', 'M', '<', '>', '?', 0,
    '*', 0, ' ', 0
};
```


### variable shift_pressed

```cpp
static uint8_t shift_pressed = 0;
```


### variable extended_scancode

```cpp
static uint8_t extended_scancode = 0;
```



## Macros Documentation

### define I8042_STATUS_OUTPUT_FULL

```cpp
#define I8042_STATUS_OUTPUT_FULL 0x01
```


### define I8042_STATUS_AUX_DATA

```cpp
#define I8042_STATUS_AUX_DATA 0x20
```


## Source code

```cpp
#include "keyboard.h"
#include "ui/vterm.h"
#include "arch/i686/arch.h"
#include "arch/i686/idt.h"
#include "drivers/network/network.h"
#include "sched/sched.h"
#include "drivers/char/serial.h"
#include "ui/console.h"
#include "lib/string.h"

static unsigned char key_buffer[KEYBOARD_BUFFER_SIZE];
static volatile uint32_t buffer_head = 0;
static volatile uint32_t buffer_tail = 0;

static const char scancode_ascii[] =
{
    0, 27, '1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '-', '=', '\b',
    '\t', 'q', 'w', 'e', 'r', 't', 'y', 'u', 'i', 'o', 'p', '[', ']', '\n',
    0, 'a', 's', 'd', 'f', 'g', 'h', 'j', 'k', 'l', ';', '\'', '`',
    0, '\\', 'z', 'x', 'c', 'v', 'b', 'n', 'm', ',', '.', '/', 0,
    '*', 0, ' ', 0
};

static const char scancode_shift[] =
{
    0, 27, '!', '@', '#', '$', '%', '^', '&', '*', '(', ')', '_', '+', '\b',
    '\t', 'Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P', '{', '}', '\n',
    0, 'A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L', ':', '"', '~',
    0, '|', 'Z', 'X', 'C', 'V', 'B', 'N', 'M', '<', '>', '?', 0,
    '*', 0, ' ', 0
};

static uint8_t shift_pressed = 0;
static uint8_t extended_scancode = 0;

#define I8042_STATUS_OUTPUT_FULL 0x01
#define I8042_STATUS_AUX_DATA    0x20

static void keyboard_process_scancode(const uint8_t scancode)
{
    if (scancode == KEY_EXTENDED)
    {
        extended_scancode = 1;
        return;
    }

    if (scancode == KEY_LEFT_SHIFT ||
        scancode == KEY_RIGHT_SHIFT)
    {
        shift_pressed = 1;
        extended_scancode = 0;
        return;
    }
    if (scancode == KEY_LEFT_SHIFT_RELEASE ||
        scancode == KEY_RIGHT_SHIFT_RELEASE)
    {
        shift_pressed = 0;
        extended_scancode = 0;
        return;
    }

    if (extended_scancode && (scancode & KEY_RELEASE_MASK))
    {
        // Let vterm_handle_switch see modifier key releases (e.g. Ctrl 0x9D)
        // so it can clear its tracked state before we discard the scancode.
        extended_scancode = 0;
        vterm_handle_switch(scancode);
        return;
    }

    if (scancode & KEY_RELEASE_MASK)
    {
        vterm_handle_switch(scancode);
        extended_scancode = 0;
        return;
    }

    if (extended_scancode)
    {
        extended_scancode = 0;
        char special_key = 0;

        switch (scancode)
        {
            case 0x48: special_key = KEY_ARROW_UP; break;
            case 0x50: special_key = KEY_ARROW_DOWN; break;
            case 0x4B: special_key = KEY_ARROW_LEFT; break;
            case 0x4D: special_key = KEY_ARROW_RIGHT; break;
            case 0x47: special_key = KEY_HOME; break;
            case 0x4F: special_key = KEY_END; break;
        }

        if (special_key)
        {
            const uint32_t next_tail = (buffer_tail + 1) % KEYBOARD_BUFFER_SIZE;
            if (next_tail != buffer_head)
            {
                key_buffer[buffer_tail] = special_key;
                buffer_tail = next_tail;
            }
        }
        else
        {
            vterm_handle_switch(scancode);
        }
        return;
    }

    if (vterm_handle_switch(scancode))
    {
        return;
    }

    if (scancode < sizeof(scancode_ascii))
    {
        const char c = shift_pressed ? scancode_shift[scancode] : scancode_ascii[scancode];
        if (c)
        {
            const uint32_t next_tail = (buffer_tail + 1) % KEYBOARD_BUFFER_SIZE;
            if (next_tail != buffer_head)
            {
                key_buffer[buffer_tail] = c;
                buffer_tail = next_tail;
            }
        }
    }
}

static void keyboard_poll_controller(void)
{
    for (int i = 0; i < 32; i++)
    {
        const uint8_t status = inb(KEYBOARD_STATUS_PORT);
        if ((status & I8042_STATUS_OUTPUT_FULL) == 0 ||
            (status & I8042_STATUS_AUX_DATA) != 0)
        {
            return;
        }
        keyboard_process_scancode(inb(KEYBOARD_DATA_PORT));
    }
}

static void keyboard_callback(struct registers* regs)
{
    UNUSED(regs, "use registers in future");
    const uint8_t status = inb(KEYBOARD_STATUS_PORT);
    if ((status & I8042_STATUS_OUTPUT_FULL) == 0 ||
        (status & I8042_STATUS_AUX_DATA) != 0)
    {
        return;
    }
    keyboard_process_scancode(inb(KEYBOARD_DATA_PORT));
}

void keyboard_init(void)
{
    buffer_head = 0;
    buffer_tail = 0;
    register_interrupt_handler(33, keyboard_callback);
}

int keyboard_has_data(void)
{
    network_poll();
    keyboard_poll_controller();
    return buffer_head != buffer_tail;
}

int keyboard_try_getchar(unsigned char* out)
{
    if (!out)
    {
        return 0;
    }

    network_poll();
    keyboard_poll_controller();

    if (buffer_head != buffer_tail)
    {
        *out = key_buffer[buffer_head];
        buffer_head = (buffer_head + 1) % KEYBOARD_BUFFER_SIZE;
        return 1;
    }

    if (serial_has_data())
    {
        unsigned char c = serial_read_char();
        if (c == '\r') c = '\n';
        *out = c;
        return 1;
    }

    return 0;
}

unsigned char keyboard_getchar(void)
{
    while (buffer_head == buffer_tail)
    {
        network_poll();
        keyboard_poll_controller();
        if (buffer_head != buffer_tail)
        {
            break;
        }

        // Also accept input from the serial port so the shell is usable
        // from the host terminal when QEMU is started with -nographic.
        if (serial_has_data())
        {
            unsigned char c = serial_read_char();
            // Translate CR -> LF so serial terminals work naturally.
            if (c == '\r') c = '\n';
            return c;
        }
        sched_yield();
    }
    const unsigned char c = key_buffer[buffer_head];
    buffer_head = (buffer_head + 1) % KEYBOARD_BUFFER_SIZE;
    return c;
}

void keyboard_shutdown(void)
{
    outb(KEYBOARD_STATUS_PORT, KEYBOARD_DISABLE); // Disable keyboard
    char msg[64];
    snprintf(msg, sizeof(msg), "%s: keyboard driver shutdown complete\n", __FUNCTION__);
    console_write(msg);
}
```


-------------------------------

Updated on 2026-12-06 at 13:32:59 +0000
