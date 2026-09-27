---
title: kernel/drivers/usb/usb_controller.h

---

# kernel/drivers/usb/usb_controller.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[usb_std_1_t](Classes-structusb__std__1__t)**  |
| struct | **[usb_std_2_t](Classes-structusb__std__2__t)**  |
| struct | **[usb_std_abs_ifc_t](Classes-structusb__std__abs__ifc__t)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[usb_controller_init](Files-usb__controller_8h#function-usb-controller-init)**(void ) |
| void | **[usb_controller_shutdown](Files-usb__controller_8h#function-usb-controller-shutdown)**(void ) |
| void | **[usb_controller_enumerate](Files-usb__controller_8h#function-usb-controller-enumerate)**([usb_std_abs_ifc_t](Classes-structusb__std__abs__ifc__t) usb_ifc) |
| bool | **[usb_controller_supports_usb_v1](Files-usb__controller_8h#function-usb-controller-supports-usb-v1)**(void ) |
| bool | **[usb_controller_supports_usb_v2](Files-usb__controller_8h#function-usb-controller-supports-usb-v2)**(void ) |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[NUMBER_OF_USB_PORTS](Files-usb__controller_8h#define-number-of-usb-ports)**  |
|  | **[USB_PCI_CLASS_SERIAL_BUS](Files-usb__controller_8h#define-usb-pci-class-serial-bus)**  |
|  | **[USB_PCI_SUBCLASS_USB](Files-usb__controller_8h#define-usb-pci-subclass-usb)**  |
|  | **[USB_PCI_PROGIF_UHCI](Files-usb__controller_8h#define-usb-pci-progif-uhci)**  |
|  | **[USB_PCI_PROGIF_OHCI](Files-usb__controller_8h#define-usb-pci-progif-ohci)**  |
|  | **[USB_PCI_PROGIF_EHCI](Files-usb__controller_8h#define-usb-pci-progif-ehci)**  |
|  | **[USB_PCI_PROGIF_XHCI](Files-usb__controller_8h#define-usb-pci-progif-xhci)**  |


## Functions Documentation

### function usb_controller_init

```cpp
void usb_controller_init(
    void 
)
```


### function usb_controller_shutdown

```cpp
void usb_controller_shutdown(
    void 
)
```


### function usb_controller_enumerate

```cpp
void usb_controller_enumerate(
    usb_std_abs_ifc_t usb_ifc
)
```


### function usb_controller_supports_usb_v1

```cpp
bool usb_controller_supports_usb_v1(
    void 
)
```


### function usb_controller_supports_usb_v2

```cpp
bool usb_controller_supports_usb_v2(
    void 
)
```




## Macros Documentation

### define NUMBER_OF_USB_PORTS

```cpp
#define NUMBER_OF_USB_PORTS 4
```


### define USB_PCI_CLASS_SERIAL_BUS

```cpp
#define USB_PCI_CLASS_SERIAL_BUS 0x0C
```


### define USB_PCI_SUBCLASS_USB

```cpp
#define USB_PCI_SUBCLASS_USB 0x03
```


### define USB_PCI_PROGIF_UHCI

```cpp
#define USB_PCI_PROGIF_UHCI 0x00
```


### define USB_PCI_PROGIF_OHCI

```cpp
#define USB_PCI_PROGIF_OHCI 0x10
```


### define USB_PCI_PROGIF_EHCI

```cpp
#define USB_PCI_PROGIF_EHCI 0x20
```


### define USB_PCI_PROGIF_XHCI

```cpp
#define USB_PCI_PROGIF_XHCI 0x30
```


## Source code

```cpp
#ifndef KERNEL_USB_CONTROLLER_H
#define KERNEL_USB_CONTROLLER_H

#include "../shared/types.h"

#define NUMBER_OF_USB_PORTS 4

#define USB_PCI_CLASS_SERIAL_BUS 0x0C
#define USB_PCI_SUBCLASS_USB 0x03

#define USB_PCI_PROGIF_UHCI 0x00
#define USB_PCI_PROGIF_OHCI 0x10
#define USB_PCI_PROGIF_EHCI 0x20
#define USB_PCI_PROGIF_XHCI 0x30

typedef struct
{
    bool is_supported;
    char* usb_port_names[NUMBER_OF_USB_PORTS];
    uint32_t usb_port_num[NUMBER_OF_USB_PORTS];
} usb_std_1_t;

typedef struct
{
    bool is_supported;
    char* usb_port_names[NUMBER_OF_USB_PORTS];
    uint32_t usb_port_num[NUMBER_OF_USB_PORTS];
} usb_std_2_t;

typedef struct
{
    usb_std_1_t usb_version_1;
    usb_std_2_t usb_version_2;
} usb_std_abs_ifc_t;

void usb_controller_init(void);

void usb_controller_shutdown(void);

void usb_controller_enumerate(usb_std_abs_ifc_t usb_ifc);

bool usb_controller_supports_usb_v1(void);

bool usb_controller_supports_usb_v2(void);

#endif // KERNEL_USB_CONTROLLER_H
```


-------------------------------

Updated on 2026-09-27 at 11:56:52 +0000
