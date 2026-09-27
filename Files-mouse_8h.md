---
title: kernel/drivers/input/mouse.h

---

# kernel/drivers/input/mouse.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[mouse_init](Files-mouse_8h#function-mouse-init)**(void )<br>Initializes the PS2 mouse.  |
| int | **[mouse_try_get_state](Files-mouse_8h#function-mouse-try-get-state)**(struct mouse_state * state)<br>Non-blocking read of current state of cursor/button state.  |
| void | **[mouse_shutdown](Files-mouse_8h#function-mouse-shutdown)**(void )<br>Shutdown the mouse driver.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[MOUSE_DATA_PORT](Files-mouse_8h#define-mouse-data-port)**  |
|  | **[MOUSE_STATUS_PORT](Files-mouse_8h#define-mouse-status-port)**  |


## Functions Documentation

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



## Macros Documentation

### define MOUSE_DATA_PORT

```cpp
#define MOUSE_DATA_PORT 0x60
```


### define MOUSE_STATUS_PORT

```cpp
#define MOUSE_STATUS_PORT 0x64
```


## Source code

```cpp
#ifndef KERNEL_MOUSE_H
#define KERNEL_MOUSE_H

#include "../shared/types.h"
#include "../shared/video_abi.h"

#define MOUSE_DATA_PORT 0x60
#define MOUSE_STATUS_PORT 0x64

void mouse_init(void);

int mouse_try_get_state(struct mouse_state* state);

void mouse_shutdown(void);

#endif // KERNEL_MOUSE_H
```


-------------------------------

Updated on 2026-09-27 at 11:56:52 +0000
