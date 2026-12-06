---
title: usb_std_1_t
summary: Represents the USB standard interface for version 1 (UHCI/OHCI). 

---

# usb_std_1_t



Represents the USB standard interface for version 1 (UHCI/OHCI). 


`#include <usb_controller.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[is_supported](Classes/structusb__std__1__t#variable-is-supported)**  |
| char *[NUMBER_OF_USB_PORTS] | **[usb_port_names](Classes/structusb__std__1__t#variable-usb-port-names)**  |
| uint32_t[NUMBER_OF_USB_PORTS] | **[usb_port_num](Classes/structusb__std__1__t#variable-usb-port-num)**  |

## Public Attributes Documentation

### variable is_supported

```cpp
bool is_supported;
```


### variable usb_port_names

```cpp
char *[NUMBER_OF_USB_PORTS] usb_port_names;
```


### variable usb_port_num

```cpp
uint32_t[NUMBER_OF_USB_PORTS] usb_port_num;
```


-------------------------------

Updated on 2026-12-06 at 12:47:00 +0000