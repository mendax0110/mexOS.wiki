---
title: kernel/drivers/usb/usb.h

---

# kernel/drivers/usb/usb.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[usb_init](Files/usb_8h#function-usb-init)**(void )<br>Initializes the USB subsystem.  |
| void | **[usb_shutdown](Files/usb_8h#function-usb-shutdown)**(void )<br>Shuts down the USB subsystem.  |
| bool | **[usb_is_v1_supported](Files/usb_8h#function-usb-is-v1-supported)**(void )<br>Checks if USB version 1 is supported.  |
| bool | **[usb_is_v2_supported](Files/usb_8h#function-usb-is-v2-supported)**(void )<br>Checks if USB version 2 is supported.  |
| void | **[usb_print_ports](Files/usb_8h#function-usb-print-ports)**(void )<br>Prints information about all USB ports.  |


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

### function usb_print_ports

```cpp
void usb_print_ports(
    void 
)
```

Prints information about all USB ports. 



## Source code

```cpp
#ifndef KERNEL_USB_H
#define KERNEL_USB_H

#include "../shared/types.h"

void usb_init(void);

void usb_shutdown(void);

bool usb_is_v1_supported(void);

bool usb_is_v2_supported(void);

void usb_print_ports(void);

#endif // KERNEL_USB_H
```


-------------------------------

Updated on 2026-12-06 at 13:26:11 +0000
