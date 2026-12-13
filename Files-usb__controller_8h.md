---
title: kernel/drivers/usb/usb_controller.h

---

# kernel/drivers/usb/usb_controller.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[usb_std_1_t](Classes/structusb__std__1__t)** <br>Represents the USB standard interface for version 1 (UHCI/OHCI).  |
| struct | **[usb_std_2_t](Classes/structusb__std__2__t)** <br>Represents the USB standard interface for version 2 (EHCI).  |
| struct | **[usb_std_abs_ifc_t](Classes/structusb__std__abs__ifc__t)** <br>Interface for USB standard abstraction, combining both version 1 and version 2 interfaces.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[usb_controller_init](Files/usb__controller_8h#function-usb-controller-init)**(void )<br>Initializes the USB controller.  |
| void | **[usb_controller_shutdown](Files/usb__controller_8h#function-usb-controller-shutdown)**(void )<br>Shuts down the USB controller.  |
| void | **[usb_controller_enumerate](Files/usb__controller_8h#function-usb-controller-enumerate)**(const [usb_std_abs_ifc_t](Classes/structusb__std__abs__ifc__t) * usb_ifc)<br>Enumerates the USB controller with the provided interface.  |
| bool | **[usb_controller_detect_bus_change](Files/usb__controller_8h#function-usb-controller-detect-bus-change)**(void )<br>Detects changes in the USB bus, such as device connections or disconnections.  |
| bool | **[usb_controller_eject_device](Files/usb__controller_8h#function-usb-controller-eject-device)**(uint32_t controller_index, uint8_t port_index)<br>Ejects a USB device from the specified controller and port.  |
| bool | **[usb_controller_supports_usb_v1](Files/usb__controller_8h#function-usb-controller-supports-usb-v1)**(void )<br>Checks if the USB controller supports USB version 1.  |
| bool | **[usb_controller_supports_usb_v2](Files/usb__controller_8h#function-usb-controller-supports-usb-v2)**(void )<br>Checks if the USB controller supports USB version 2.  |
| bool | **[usb_controller_reset_port](Files/usb__controller_8h#function-usb-controller-reset-port)**(uint32_t controller_index, uint8_t port_index)<br>Resets a USB port on the specified controller.  |
| bool | **[usb_controller_is_port_enabled](Files/usb__controller_8h#function-usb-controller-is-port-enabled)**(uint32_t controller_index, uint8_t port_index)<br>Checks if a USB port is enabled on the specified controller.  |
| int | **[usb_controller_get_info](Files/usb__controller_8h#function-usb-controller-get-info)**(struct usb_system_info * out_info)<br>Copy read-only controller and connected-port status into a kernel buffer.  |
| bool | **[usb_controller_get_port_status](Files/usb__controller_8h#function-usb-controller-get-port-status)**(uint32_t controller_index, uint8_t port_index, bool * connected, bool * enabled, bool * low_speed)<br>Get the status of a specific USB port on a controller.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[NUMBER_OF_USB_PORTS](Files/usb__controller_8h#define-number-of-usb-ports)**  |
|  | **[USB_PCI_CLASS_SERIAL_BUS](Files/usb__controller_8h#define-usb-pci-class-serial-bus)**  |
|  | **[USB_PCI_SUBCLASS_USB](Files/usb__controller_8h#define-usb-pci-subclass-usb)**  |
|  | **[USB_PCI_PROGIF_UHCI](Files/usb__controller_8h#define-usb-pci-progif-uhci)**  |
|  | **[USB_PCI_PROGIF_OHCI](Files/usb__controller_8h#define-usb-pci-progif-ohci)**  |
|  | **[USB_PCI_PROGIF_EHCI](Files/usb__controller_8h#define-usb-pci-progif-ehci)**  |
|  | **[USB_PCI_PROGIF_XHCI](Files/usb__controller_8h#define-usb-pci-progif-xhci)**  |
|  | **[UHCI_PORTS_PER_CONTROLLER](Files/usb__controller_8h#define-uhci-ports-per-controller)**  |
|  | **[UHCI_PORTSC_BASE_OFFSET](Files/usb__controller_8h#define-uhci-portsc-base-offset)**  |
|  | **[UHCI_PORTSC_CURRENT_CONNECT_STATUS](Files/usb__controller_8h#define-uhci-portsc-current-connect-status)**  |
|  | **[UHCI_PORTSC_CONNECT_STATUS_CHANGE](Files/usb__controller_8h#define-uhci-portsc-connect-status-change)**  |
|  | **[UHCI_PORTSC_PORT_ENABLED](Files/usb__controller_8h#define-uhci-portsc-port-enabled)**  |
|  | **[UHCI_PORTSC_PORT_ENABLE_CHANGE](Files/usb__controller_8h#define-uhci-portsc-port-enable-change)**  |
|  | **[UHCI_PORTSC_RESET](Files/usb__controller_8h#define-uhci-portsc-reset)**  |
|  | **[UHCI_PORTSC_LOW_SPEED_DEVICE](Files/usb__controller_8h#define-uhci-portsc-low-speed-device)**  |


## Functions Documentation

### function usb_controller_init

```cpp
void usb_controller_init(
    void 
)
```

Initializes the USB controller. 

### function usb_controller_shutdown

```cpp
void usb_controller_shutdown(
    void 
)
```

Shuts down the USB controller. 

### function usb_controller_enumerate

```cpp
void usb_controller_enumerate(
    const usb_std_abs_ifc_t * usb_ifc
)
```

Enumerates the USB controller with the provided interface. 

**Parameters**: 

  * **usb_ifc** The USB standard abstraction interface to be used for enumeration 


### function usb_controller_detect_bus_change

```cpp
bool usb_controller_detect_bus_change(
    void 
)
```

Detects changes in the USB bus, such as device connections or disconnections. 

**Return**: true if a change was detected, false otherwise 

### function usb_controller_eject_device

```cpp
bool usb_controller_eject_device(
    uint32_t controller_index,
    uint8_t port_index
)
```

Ejects a USB device from the specified controller and port. 

**Parameters**: 

  * **controller_index** The index of the USB controller 
  * **port_index** The index of the USB port 


**Return**: true if the device was successfully ejected, false otherwise 

### function usb_controller_supports_usb_v1

```cpp
bool usb_controller_supports_usb_v1(
    void 
)
```

Checks if the USB controller supports USB version 1. 

**Return**: true if supported, false otherwise 

### function usb_controller_supports_usb_v2

```cpp
bool usb_controller_supports_usb_v2(
    void 
)
```

Checks if the USB controller supports USB version 2. 

**Return**: true if supported, false otherwise 

### function usb_controller_reset_port

```cpp
bool usb_controller_reset_port(
    uint32_t controller_index,
    uint8_t port_index
)
```

Resets a USB port on the specified controller. 

**Parameters**: 

  * **controller_index** The index of the USB controller 
  * **port_index** The index of the USB port 


**Return**: true if the port was successfully reset, false otherwise 

### function usb_controller_is_port_enabled

```cpp
bool usb_controller_is_port_enabled(
    uint32_t controller_index,
    uint8_t port_index
)
```

Checks if a USB port is enabled on the specified controller. 

**Parameters**: 

  * **controller_index** The index of the USB controller 
  * **port_index** The index of the USB port 


**Return**: true if the port is enabled, false otherwise 

### function usb_controller_get_info

```cpp
int usb_controller_get_info(
    struct usb_system_info * out_info
)
```

Copy read-only controller and connected-port status into a kernel buffer. 

### function usb_controller_get_port_status

```cpp
bool usb_controller_get_port_status(
    uint32_t controller_index,
    uint8_t port_index,
    bool * connected,
    bool * enabled,
    bool * low_speed
)
```

Get the status of a specific USB port on a controller. 

**Parameters**: 

  * **controller_index** The index of the USB controller 
  * **port_index** The index of the USB port 
  * **connected** Pointer to store whether a device is connected 
  * **enabled** Pointer to store whether the port is enabled 
  * **low_speed** Pointer to store whether the connected device is low-speed 


**Return**: true if the status was successfully retrieved, false otherwise 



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


### define UHCI_PORTS_PER_CONTROLLER

```cpp
#define UHCI_PORTS_PER_CONTROLLER 2
```


### define UHCI_PORTSC_BASE_OFFSET

```cpp
#define UHCI_PORTSC_BASE_OFFSET 0x10
```


### define UHCI_PORTSC_CURRENT_CONNECT_STATUS

```cpp
#define UHCI_PORTSC_CURRENT_CONNECT_STATUS (1 << 0)
```


### define UHCI_PORTSC_CONNECT_STATUS_CHANGE

```cpp
#define UHCI_PORTSC_CONNECT_STATUS_CHANGE (1 << 1)
```


### define UHCI_PORTSC_PORT_ENABLED

```cpp
#define UHCI_PORTSC_PORT_ENABLED (1 << 2)
```


### define UHCI_PORTSC_PORT_ENABLE_CHANGE

```cpp
#define UHCI_PORTSC_PORT_ENABLE_CHANGE (1 << 3)
```


### define UHCI_PORTSC_RESET

```cpp
#define UHCI_PORTSC_RESET (1 << 9)
```


### define UHCI_PORTSC_LOW_SPEED_DEVICE

```cpp
#define UHCI_PORTSC_LOW_SPEED_DEVICE (1 << 8)
```


## Source code

```cpp
#ifndef KERNEL_USB_CONTROLLER_H
#define KERNEL_USB_CONTROLLER_H

#include "../shared/types.h"
#include "../../../shared/usb_abi.h"

#define NUMBER_OF_USB_PORTS 4

#define USB_PCI_CLASS_SERIAL_BUS 0x0C
#define USB_PCI_SUBCLASS_USB 0x03

#define USB_PCI_PROGIF_UHCI 0x00
#define USB_PCI_PROGIF_OHCI 0x10
#define USB_PCI_PROGIF_EHCI 0x20
#define USB_PCI_PROGIF_XHCI 0x30

#define UHCI_PORTS_PER_CONTROLLER 2
#define UHCI_PORTSC_BASE_OFFSET 0x10

#define UHCI_PORTSC_CURRENT_CONNECT_STATUS (1 << 0)
#define UHCI_PORTSC_CONNECT_STATUS_CHANGE (1 << 1)
#define UHCI_PORTSC_PORT_ENABLED (1 << 2)
#define UHCI_PORTSC_PORT_ENABLE_CHANGE (1 << 3)
#define UHCI_PORTSC_RESET (1 << 9)
#define UHCI_PORTSC_LOW_SPEED_DEVICE (1 << 8)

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

void usb_controller_enumerate(const usb_std_abs_ifc_t* usb_ifc);

bool usb_controller_detect_bus_change(void);

bool usb_controller_eject_device(uint32_t controller_index, uint8_t port_index);

bool usb_controller_supports_usb_v1(void);

bool usb_controller_supports_usb_v2(void);

bool usb_controller_reset_port(uint32_t controller_index, uint8_t port_index);

bool usb_controller_is_port_enabled(uint32_t controller_index, uint8_t port_index);

int usb_controller_get_info(struct usb_system_info* out_info);

bool usb_controller_get_port_status(uint32_t controller_index, uint8_t port_index, bool* connected, bool* enabled, bool* low_speed);

#endif // KERNEL_USB_CONTROLLER_H
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000
