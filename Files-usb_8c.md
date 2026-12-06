---
title: kernel/drivers/usb/usb.c

---

# kernel/drivers/usb/usb.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[usb_init](Files/usb_8c#function-usb-init)**(void )<br>Initializes the USB subsystem.  |
| void | **[usb_shutdown](Files/usb_8c#function-usb-shutdown)**(void )<br>Shuts down the USB subsystem.  |
| bool | **[usb_is_v1_supported](Files/usb_8c#function-usb-is-v1-supported)**(void )<br>Checks if USB version 1 is supported.  |
| bool | **[usb_is_v2_supported](Files/usb_8c#function-usb-is-v2-supported)**(void )<br>Checks if USB version 2 is supported.  |


## Functions Documentation

### function usb_init

```cpp
void usb_init(
    void 
)
```

Initializes the USB subsystem. 

### function usb_shutdown

```cpp
void usb_shutdown(
    void 
)
```

Shuts down the USB subsystem. 

### function usb_is_v1_supported

```cpp
bool usb_is_v1_supported(
    void 
)
```

Checks if USB version 1 is supported. 

**Return**: true if USB v1 is supported, false otherwise 

### function usb_is_v2_supported

```cpp
bool usb_is_v2_supported(
    void 
)
```

Checks if USB version 2 is supported. 

**Return**: true if USB v2 is supported, false otherwise 



## Source code

```cpp
#include "usb.h"
#include "usb_controller.h"
#include "lib/log.h"

void usb_init(void)
{
    log_info("Initalizing USB subsystem");
    usb_controller_init();
}

void usb_shutdown(void)
{
    log_info("Shutting down USB subsystem");
    usb_controller_shutdown();
}

bool usb_is_v1_supported(void)
{
    return usb_controller_supports_usb_v1();
}

bool usb_is_v2_supported(void)
{
    return usb_controller_supports_usb_v2();
}
```


-------------------------------

Updated on 2026-12-06 at 13:36:03 +0000
