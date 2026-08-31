---
title: user/lib/display.h

---

# user/lib/display.h



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[display_send](Files/display_8h#function-display-send)**(const struct display_packet * packet)<br>Sends a display packet to the display server.  |
| int | **[display_poll_event](Files/display_8h#function-display-poll-event)**(const int event_port, struct display_packet * event)<br>Polls for a display event from the display server.  |
| int | **[display_create_event_port](Files/display_8h#function-display-create-event-port)**(void )<br>Creates a event port.  |
| void | **[display_wait_send](Files/display_8h#function-display-wait-send)**(const struct display_packet * packet)<br>Checks display send, if it's smaller than zero, we yield.  |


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

Creates a event port. 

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




## Source code

```cpp
#ifndef USER_DISPLAY_H
#define USER_DISPLAY_H

#include "runtime.h"
#include "../shared/display_abi.h"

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

#endif
```


-------------------------------

Updated on 2026-08-31 at 17:33:48 +0000
