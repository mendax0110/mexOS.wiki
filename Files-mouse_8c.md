---
title: kernel/drivers/input/mouse.c

---

# kernel/drivers/input/mouse.c



## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[mouse_wait_write](Files/mouse_8c#function-mouse-wait-write)**(void ) |
| bool | **[mouse_wait_read](Files/mouse_8c#function-mouse-wait-read)**(void ) |
| bool | **[controller_command](Files/mouse_8c#function-controller-command)**(const uint8_t command) |
| bool | **[controller_write_data](Files/mouse_8c#function-controller-write-data)**(const uint8_t data) |
| bool | **[mouse_read_data](Files/mouse_8c#function-mouse-read-data)**(uint8_t * data) |
| void | **[controller_flush_output](Files/mouse_8c#function-controller-flush-output)**(void ) |
| bool | **[mouse_send](Files/mouse_8c#function-mouse-send)**(const uint8_t command) |
| void | **[clamp_cursor](Files/mouse_8c#function-clamp-cursor)**(void ) |
| void | **[mouse_process_byte](Files/mouse_8c#function-mouse-process-byte)**(const uint8_t data) |
| void | **[mouse_poll_controller](Files/mouse_8c#function-mouse-poll-controller)**(void ) |
| void | **[mouse_callback](Files/mouse_8c#function-mouse-callback)**(struct [registers](Classes/structregisters) * regs) |
| void | **[mouse_init](Files/mouse_8c#function-mouse-init)**(void )<br>Initializes the PS2 mouse.  |
| int | **[mouse_try_get_state](Files/mouse_8c#function-mouse-try-get-state)**(struct mouse_state * state)<br>Non-blocking read of current state of cursor/button state.  |
| void | **[mouse_shutdown](Files/mouse_8c#function-mouse-shutdown)**(void )<br>Shutdown the mouse driver.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| int32_t | **[cursor_x](Files/mouse_8c#variable-cursor-x)**  |
| int32_t | **[cursor_y](Files/mouse_8c#variable-cursor-y)**  |
| uint8_t | **[button_state](Files/mouse_8c#variable-button-state)**  |
| volatile uint32_t | **[state_dirty](Files/mouse_8c#variable-state-dirty)**  |
| bool | **[mouse_available](Files/mouse_8c#variable-mouse-available)**  |
| uint8_t[3] | **[packet](Files/mouse_8c#variable-packet)**  |
| uint8_t | **[packet_index](Files/mouse_8c#variable-packet-index)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[MOUSE_ACK](Files/mouse_8c#define-mouse-ack)**  |
|  | **[MOUSE_RESEND](Files/mouse_8c#define-mouse-resend)**  |
|  | **[MOUSE_STATUS_OUTPUT_FULL](Files/mouse_8c#define-mouse-status-output-full)**  |
|  | **[MOUSE_STATUS_INPUT_FULL](Files/mouse_8c#define-mouse-status-input-full)**  |
|  | **[MOUSE_STATUS_AUX_DATA](Files/mouse_8c#define-mouse-status-aux-data)**  |
|  | **[MOUSE_COMMAND_PORT](Files/mouse_8c#define-mouse-command-port)**  |
|  | **[MOUSE_TIMEOUT](Files/mouse_8c#define-mouse-timeout)**  |


## Functions Documentation

### function mouse_wait_write

```cpp
static bool mouse_wait_write(
    void 
)
```


### function mouse_wait_read

```cpp
static bool mouse_wait_read(
    void 
)
```


### function controller_command

```cpp
static bool controller_command(
    const uint8_t command
)
```


### function controller_write_data

```cpp
static bool controller_write_data(
    const uint8_t data
)
```


### function mouse_read_data

```cpp
static bool mouse_read_data(
    uint8_t * data
)
```


### function controller_flush_output

```cpp
static void controller_flush_output(
    void 
)
```


### function mouse_send

```cpp
static bool mouse_send(
    const uint8_t command
)
```


### function clamp_cursor

```cpp
static void clamp_cursor(
    void 
)
```


### function mouse_process_byte

```cpp
static void mouse_process_byte(
    const uint8_t data
)
```


### function mouse_poll_controller

```cpp
static void mouse_poll_controller(
    void 
)
```


### function mouse_callback

```cpp
static void mouse_callback(
    struct registers * regs
)
```


### function mouse_init

```cpp
void mouse_init(
    void 
)
```

Initializes the PS2 mouse. 

### function mouse_try_get_state

```cpp
int mouse_try_get_state(
    struct mouse_state * state
)
```

Non-blocking read of current state of cursor/button state. 

**Parameters**: 

  * **state** Pointer to the mouse state structure 


**Return**: 1 always (state is always valid) 

### function mouse_shutdown

```cpp
void mouse_shutdown(
    void 
)
```

Shutdown the mouse driver. 


## Attributes Documentation

### variable cursor_x

```cpp
static int32_t cursor_x = 0;
```


### variable cursor_y

```cpp
static int32_t cursor_y = 0;
```


### variable button_state

```cpp
static uint8_t button_state = 0;
```


### variable state_dirty

```cpp
static volatile uint32_t state_dirty = 0;
```


### variable mouse_available

```cpp
static bool mouse_available = false;
```


### variable packet

```cpp
static uint8_t[3] packet;
```


### variable packet_index

```cpp
static uint8_t packet_index = 0;
```



## Macros Documentation

### define MOUSE_ACK

```cpp
#define MOUSE_ACK 0xFA
```


### define MOUSE_RESEND

```cpp
#define MOUSE_RESEND 0xFE
```


### define MOUSE_STATUS_OUTPUT_FULL

```cpp
#define MOUSE_STATUS_OUTPUT_FULL 0x01
```


### define MOUSE_STATUS_INPUT_FULL

```cpp
#define MOUSE_STATUS_INPUT_FULL 0x02
```


### define MOUSE_STATUS_AUX_DATA

```cpp
#define MOUSE_STATUS_AUX_DATA 0x20
```


### define MOUSE_COMMAND_PORT

```cpp
#define MOUSE_COMMAND_PORT 0x64
```


### define MOUSE_TIMEOUT

```cpp
#define MOUSE_TIMEOUT 100000
```


## Source code

```cpp
#include "mouse.h"
#include "arch/i686/arch.h"
#include "arch/i686/idt.h"
#include "drivers/video/vesa.h"
#include "ui/console.h"
#include "lib/string.h"
#include "lib/log.h"

#define MOUSE_ACK 0xFA
#define MOUSE_RESEND 0xFE
#define MOUSE_STATUS_OUTPUT_FULL 0x01
#define MOUSE_STATUS_INPUT_FULL  0x02
#define MOUSE_STATUS_AUX_DATA    0x20
#define MOUSE_COMMAND_PORT 0x64
#define MOUSE_TIMEOUT 100000

static int32_t cursor_x = 0;
static int32_t cursor_y = 0;
static uint8_t button_state = 0;
static volatile uint32_t state_dirty = 0;
static bool mouse_available = false;

static uint8_t packet[3];
static uint8_t packet_index = 0;

static bool mouse_wait_write(void)
{
    for (int timeout = MOUSE_TIMEOUT; timeout > 0; timeout--)
    {
        if ((inb(MOUSE_STATUS_PORT) & MOUSE_STATUS_INPUT_FULL) == 0)
        {
            return true;
        }
    }
    return false;
}

static bool mouse_wait_read(void)
{
    for (int timeout = MOUSE_TIMEOUT; timeout > 0; timeout--)
    {
        if (inb(MOUSE_STATUS_PORT) & MOUSE_STATUS_OUTPUT_FULL)
        {
            return true;
        }
    }
    return false;
}

static bool controller_command(const uint8_t command)
{
    if (!mouse_wait_write()) return false;
    outb(MOUSE_COMMAND_PORT, command);
    return true;
}

static bool controller_write_data(const uint8_t data)
{
    if (!mouse_wait_write()) return false;
    outb(MOUSE_DATA_PORT, data);
    return true;
}

static bool mouse_read_data(uint8_t* data)
{
    if (!data || !mouse_wait_read()) return false;
    *data = inb(MOUSE_DATA_PORT);
    return true;
}

static void controller_flush_output(void)
{
    for (int i = 0; i < 32; i++)
    {
        if ((inb(MOUSE_STATUS_PORT) & MOUSE_STATUS_OUTPUT_FULL) == 0) return;
        (void)inb(MOUSE_DATA_PORT);
    }
}

static bool mouse_send(const uint8_t command)
{
    for (int attempt = 0; attempt < 3; attempt++)
    {
        if (!controller_command(0xD4) || !controller_write_data(command))
        {
            return false;
        }

        uint8_t response = 0;
        if (!mouse_read_data(&response))
        {
            return false;
        }
        if (response == MOUSE_ACK)
        {
            return true;
        }
        if (response != MOUSE_RESEND)
        {
            return false;
        }
    }
    return false;
}

static void clamp_cursor(void)
{
    const int32_t max_x = vesa_get_width() > 0 ? (int32_t)vesa_get_width() - 1 : 0;
    const int32_t max_y = vesa_get_height() > 0 ? (int32_t)vesa_get_height() - 1 : 0;

    if (cursor_x < 0) cursor_x = 0;
    if (cursor_y < 0) cursor_y = 0;
    if (cursor_x > max_x) cursor_x = max_x;
    if (cursor_y > max_y) cursor_y = max_y;
}

static void mouse_process_byte(const uint8_t data)
{
    if (packet_index == 0 && (data & 0x08) == 0)
    {
        return;
    }

    packet[packet_index++] = data;
    if (packet_index < 3)
    {
        return;
    }

    packet_index = 0;

    const uint8_t flags = packet[0];

    if (flags & 0xC0)
    {
        return;
    }

    int16_t dx = packet[1];
    int16_t dy = packet[2];

    if (flags & 0x10) dx = (int16_t)(dx - 256);
    if (flags & 0x20) dy = (int16_t)(dy - 256);

    cursor_x += dx;
    cursor_y -= dy;
    clamp_cursor();

    const uint8_t new_buttons = flags & 0x07;
    if (new_buttons != button_state || dx != 0 || dy != 0)
    {
        state_dirty = 1;
    }

    button_state = new_buttons;
}

static void mouse_poll_controller(void)
{
    for (int i = 0; i < 32; i++)
    {
        const uint8_t status = inb(MOUSE_STATUS_PORT);
        if ((status & MOUSE_STATUS_OUTPUT_FULL) == 0 ||
            (status & MOUSE_STATUS_AUX_DATA) == 0)
        {
            return;
        }
        mouse_process_byte(inb(MOUSE_DATA_PORT));
    }
}

static void mouse_callback(struct registers* regs)
{
    UNUSED(regs, "use registers in future");
    const uint8_t status = inb(MOUSE_STATUS_PORT);
    if ((status & MOUSE_STATUS_OUTPUT_FULL) == 0 ||
        (status & MOUSE_STATUS_AUX_DATA) == 0)
    {
        return;
    }
    mouse_process_byte(inb(MOUSE_DATA_PORT));
}

void mouse_init(void)
{
    mouse_available = false;
    packet_index = 0;

    if (!controller_command(0xAD) || !controller_command(0xA7))
    {
        log_error("PS/2 controller did not accept disable commands");
        return;
    }
    controller_flush_output();

    if (!controller_command(0xA8) || !controller_command(0xAE))
    {
        log_error("PS/2 controller did not enable its ports");
        return;
    }

    uint8_t config = 0;
    if (!controller_command(0x20) || !mouse_read_data(&config))
    {
        log_error("PS/2 controller configuration read failed");
        return;
    }
    config |= 0x02;
    config |= 0x01;
    config &= (uint8_t)~0x20;
    config &= (uint8_t)~0x10;

    if (!controller_command(0x60) || !controller_write_data(config))
    {
        log_error("PS/2 controller configuration write failed");
        return;
    }

    if (!mouse_send(0xF6) || !mouse_send(0xF4))
    {
        log_error("No PS/2 auxiliary pointing device responded");
        return;
    }

    register_interrupt_handler(44, mouse_callback);

    cursor_x = (int32_t)vesa_get_width() / 2;
    cursor_y = (int32_t)vesa_get_height() / 2;
    button_state = 0;
    state_dirty = 1;
    packet_index = 0;
    mouse_available = true;
    log_info("PS/2 pointing device enabled");
}

int mouse_try_get_state(struct mouse_state* state)
{
    if (!state || !mouse_available)
    {
        return 0;
    }

    mouse_poll_controller();

    if (state_dirty)
    {
        state->x = cursor_x;
        state->y = cursor_y;
        state->buttons = button_state;
        state->moved = 1;
        state_dirty = 0;
    }
    else
    {
        state->x = cursor_x;
        state->y = cursor_y;
        state->buttons = button_state;
        state->moved = 0;
    }

    return 1;
}

void mouse_shutdown(void)
{
    mouse_available = false;
    char msg[64];
    snprintf(msg, sizeof(msg), "%s: mouse driver shutdown complete\n", __FUNCTION__);
    console_write(msg);
}
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000
