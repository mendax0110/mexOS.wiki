---
title: kernel/drivers/usb/usb.c

---

# kernel/drivers/usb/usb.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[usb_init](Files-usb_8c#function-usb-init)**(void ) |
| void | **[usb_shutdown](Files-usb_8c#function-usb-shutdown)**(void ) |
| bool | **[usb_is_v1_supported](Files-usb_8c#function-usb-is-v1-supported)**(void ) |
| bool | **[usb_is_v2_supported](Files-usb_8c#function-usb-is-v2-supported)**(void ) |


## Functions Documentation

### function usb_init

```cpp
void usb_init(
    void 
)
```


### function usb_shutdown

```cpp
void usb_shutdown(
    void 
)
```


### function usb_is_v1_supported

```cpp
bool usb_is_v1_supported(
    void 
)
```


### function usb_is_v2_supported

```cpp
bool usb_is_v2_supported(
    void 
)
```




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

Updated on 2026-09-27 at 11:56:52 +0000
