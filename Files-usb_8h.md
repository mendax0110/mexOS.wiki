---
title: kernel/drivers/usb/usb.h

---

# kernel/drivers/usb/usb.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[usb_init](Files-usb_8h#function-usb-init)**(void ) |
| void | **[usb_shutdown](Files-usb_8h#function-usb-shutdown)**(void ) |
| bool | **[usb_is_v1_supported](Files-usb_8h#function-usb-is-v1-supported)**(void ) |
| bool | **[usb_is_v2_supported](Files-usb_8h#function-usb-is-v2-supported)**(void ) |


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
#ifndef KERNEL_USB_H
#define KERNEL_USB_H

#include "../shared/types.h"

void usb_init(void);

void usb_shutdown(void);

bool usb_is_v1_supported(void);

bool usb_is_v2_supported(void);


#endif // KERNEL_USB_H
```


-------------------------------

Updated on 2026-09-27 at 11:56:52 +0000
