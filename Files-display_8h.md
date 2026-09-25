---
title: user/lib/ui/display.h

---

# user/lib/ui/display.h



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[display_send](Files-display_8h#function-display-send)**(const struct display_packet * packet)<br>Sends a display packet to the display server.  |
| int | **[display_poll_event](Files-display_8h#function-display-poll-event)**(const int event_port, struct display_packet * event)<br>Polls for a display event from the display server.  |
| int | **[display_create_event_port](Files-display_8h#function-display-create-event-port)**(void )<br>Creates an event port.  |
| void | **[display_wait_send](Files-display_8h#function-display-wait-send)**(const struct display_packet * packet)<br>Checks display send, if it's smaller than zero, we yield.  |
| struct display_packet | **[display_packet_for](Files-display_8h#function-display-packet-for)**(const uint16_t type, const uint32_t window_id)<br>Creates a display packet for the specified type and window ID.  |
| void | **[display_close_window](Files-display_8h#function-display-close-window)**(const uint32_t window_id)<br>Closes a display window.  |
| void | **[display_clear_text](Files-display_8h#function-display-clear-text)**(const uint32_t window_id)<br>Clears a display window's text.  |
| void | **[display_append_text](Files-display_8h#function-display-append-text)**(const uint32_t window_id, const char * text)<br>Appends text to a display window.  |
| void | **[display_create_window](Files-display_8h#function-display-create-window)**(const int event_port, const int32_t width, const int32_t height, const char * title)<br>Sets the title of a display window.  |
| void | **[display_register_desktop](Files-display_8h#function-display-register-desktop)**(const int event_port)<br>Registers a desktop with the display server.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[NO_SHARED_SURFACE_MEMORY](Files-display_8h#define-no-shared-surface-memory)**  |


## Functions Documentation

### function display_send

```cpp
static inline int display_send(
    const struct display_packet * packet
)
```

Sends a display packet to the display server. 

**Parameters**: 

  * **packet** The packet to send 


**Return**: 0 on success, or a negative error code on failure 

### function display_poll_event

```cpp
static inline int display_poll_event(
    const int event_port,
    struct display_packet * event
)
```

Polls for a display event from the display server. 

**Parameters**: 

  * **event_port** The event port to poll 
  * **event** The display packet 


**Return**: 0 on success, or a negative error code on failure 

### function display_create_event_port

```cpp
static inline int display_create_event_port(
    void 
)
```

Creates an event port. 

**Return**: 0 on success, or a negative error code on failure 

### function display_wait_send

```cpp
static inline void display_wait_send(
    const struct display_packet * packet
)
```

Checks display send, if it's smaller than zero, we yield. 

**Parameters**: 

  * **packet** The packet to send 


### function display_packet_for

```cpp
static inline struct display_packet display_packet_for(
    const uint16_t type,
    const uint32_t window_id
)
```

Creates a display packet for the specified type and window ID. 

**Parameters**: 

  * **type** The type of the display packet 
  * **window_id** The ID of the window 


**Return**: The created display packet 

### function display_close_window

```cpp
static inline void display_close_window(
    const uint32_t window_id
)
```

Closes a display window. 

**Parameters**: 

  * **window_id** The window to close 


### function display_clear_text

```cpp
static inline void display_clear_text(
    const uint32_t window_id
)
```

Clears a display window's text. 

**Parameters**: 

  * **window_id** The window to clear 


### function display_append_text

```cpp
static inline void display_append_text(
    const uint32_t window_id,
    const char * text
)
```

Appends text to a display window. 

**Parameters**: 

  * **window_id** The ID of the window to append text to 
  * **text** The text to append 


### function display_create_window

```cpp
static inline void display_create_window(
    const int event_port,
    const int32_t width,
    const int32_t height,
    const char * title
)
```

Sets the title of a display window. 

**Parameters**: 

  * **event_port** The event port of the window 
  * **width** The width of the window 
  * **height** The height of the window 
  * **title** The title of the window 


### function display_register_desktop

```cpp
static inline void display_register_desktop(
    const int event_port
)
```

Registers a desktop with the display server. 

**Parameters**: 

  * **event_port** The event port to register for desktop events 




## Macros Documentation

### define NO_SHARED_SURFACE_MEMORY

```cpp
#define NO_SHARED_SURFACE_MEMORY (-1)
```


## Source code

```cpp
#ifndef USER_DISPLAY_H
#define USER_DISPLAY_H

#include "../runtime.h"
#include "../shared/display_abi.h"

#define NO_SHARED_SURFACE_MEMORY (-1)

static inline int display_send(const struct display_packet* packet)
{
    struct message message;
    user_memset(&message, 0, sizeof(message));
    message.sender = getpid();
    message.type = packet->type;
    message.len = sizeof(*packet);
    user_memcpy(message.data, packet, sizeof(*packet));
    return send(DISPLAY_SERVER_PORT, &message, IPC_NONBLOCK);
}

static inline int display_poll_event(const int event_port, struct display_packet* event)
{
    struct message message;
    if (!event || recv(event_port, &message, IPC_NONBLOCK) < 0 ||
        message.len < sizeof(*event))
    {
        return 0;
    }
    user_memcpy(event, message.data, sizeof(*event));
    return 1;
}

static inline int display_create_event_port(void)
{
    return port_create();
}

static inline void display_wait_send(const struct display_packet* packet)
{
    while (display_send(packet) < 0) yield();
}

static inline struct display_packet display_packet_for(const uint16_t type, const uint32_t window_id)
{
    struct display_packet packet;
    user_memset(&packet, 0, sizeof(packet));
    packet.type = type;
    packet.window_id = window_id;
    return packet;
}

static inline void display_close_window(const uint32_t window_id)
{
    const struct display_packet _msg = display_packet_for(DISPLAY_CLOSE_WINDOW, window_id);
    display_send(&_msg);
}

static inline void display_clear_text(const uint32_t window_id)
{
    const struct display_packet _msg = display_packet_for(DISPLAY_CLEAR_TEXT, window_id);
    display_send(&_msg);
}

static inline void display_append_text(const uint32_t window_id, const char* text)
{
    if (!text) return;
    struct display_packet _msg = display_packet_for(DISPLAY_APPEND_TEXT, window_id);
    user_strcpy(_msg.text, text);
    display_wait_send(&_msg);
}

static inline void display_create_window(const int event_port, const int32_t width, const int32_t height, const char* title)
{
    struct display_packet _msg = display_packet_for(DISPLAY_CREATE_WINDOW, 0);
    _msg.event_port = event_port;
    _msg.a = NO_SHARED_SURFACE_MEMORY;
    _msg.c = width;
    _msg.d = height;
    user_strcpy(_msg.text, title);
    display_wait_send(&_msg);
}

static inline void display_register_desktop(const int event_port)
{
    struct display_packet _msg = display_packet_for(DISPLAY_REGISTER_DESKTOP, 0);
    _msg.event_port = event_port;
    display_wait_send(&_msg);
}

#endif
```


-------------------------------

Updated on 2026-09-25 at 15:14:33 +0000
