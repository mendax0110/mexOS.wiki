---
title: kernel/drivers/usb/usb_device.h

---

# kernel/drivers/usb/usb_device.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[usb_device](Classes/structusb__device)** <br>Represents a USB device connected to the system.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[usb_device_register](Files/usb__device_8h#function-usb-device-register)**(const struct [usb_device](Classes/structusb__device) * device)<br>Registers a USB device with the system.  |
| bool | **[usb_device_unregister](Files/usb__device_8h#function-usb-device-unregister)**(uint32_t controller_index, uint8_t port_index)<br>Unregisters a USB device from the system.  |
| struct [usb_device](Classes/structusb__device) * | **[usb_device_find_by_address](Files/usb__device_8h#function-usb-device-find-by-address)**(uint8_t address)<br>Finds a USB device by its address.  |
| struct [usb_device](Classes/structusb__device) * | **[usb_device_find_by_port](Files/usb__device_8h#function-usb-device-find-by-port)**(uint32_t controller_index, uint8_t port_index)<br>Finds a USB device by its controller and port index.  |
| uint32_t | **[usb_device_get_count](Files/usb__device_8h#function-usb-device-get-count)**(void )<br>Gets the count of registered USB devices.  |
| int | **[usb_device_allocate_address](Files/usb__device_8h#function-usb-device-allocate-address)**(uint8_t * address)<br>Allocates a new USB address for a device.  |
| void | **[usb_device_release_address](Files/usb__device_8h#function-usb-device-release-address)**(uint8_t address)<br>Releases a previously allocated USB address.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[USB_MAX_DEVICES](Files/usb__device_8h#define-usb-max-devices)** <br>Maximum number of USB devices supported by the system.  |
|  | **[USB_MAX_ADDRESS](Files/usb__device_8h#define-usb-max-address)** <br>Maximum USB address value (0-127).  |


## Functions Documentation

### function usb_device_register

```cpp
bool usb_device_register(
    const struct usb_device * device
)
```

Registers a USB device with the system. 

**Parameters**: 

  * **device** Pointer to the USB device structure 


**Return**: true on success, false on failure 

### function usb_device_unregister

```cpp
bool usb_device_unregister(
    uint32_t controller_index,
    uint8_t port_index
)
```

Unregisters a USB device from the system. 

**Parameters**: 

  * **controller_index** The index of the USB controller 
  * **port_index** The index of the USB port 


**Return**: true on success, false on failure 

### function usb_device_find_by_address

```cpp
struct usb_device * usb_device_find_by_address(
    uint8_t address
)
```

Finds a USB device by its address. 

**Parameters**: 

  * **address** The USB address of the device 


**Return**: Pointer to the USB device structure, or NULL if not found 

### function usb_device_find_by_port

```cpp
struct usb_device * usb_device_find_by_port(
    uint32_t controller_index,
    uint8_t port_index
)
```

Finds a USB device by its controller and port index. 

**Parameters**: 

  * **controller_index** The index of the USB controller 
  * **port_index** The index of the USB port 


**Return**: Pointer to the USB device structure, or NULL if not found 

### function usb_device_get_count

```cpp
uint32_t usb_device_get_count(
    void 
)
```

Gets the count of registered USB devices. 

**Return**: The number of registered USB devices 

### function usb_device_allocate_address

```cpp
int usb_device_allocate_address(
    uint8_t * address
)
```

Allocates a new USB address for a device. 

**Parameters**: 

  * **address** Pointer to store the allocated USB address 


**Return**: 0 on success, -1 on failure 

### function usb_device_release_address

```cpp
void usb_device_release_address(
    uint8_t address
)
```

Releases a previously allocated USB address. 

**Parameters**: 

  * **address** The USB address to release 




## Macros Documentation

### define USB_MAX_DEVICES

```cpp
#define USB_MAX_DEVICES 127
```

Maximum number of USB devices supported by the system. 

### define USB_MAX_ADDRESS

```cpp
#define USB_MAX_ADDRESS 127
```

Maximum USB address value (0-127). 

## Source code

```cpp
#ifndef KERNEL_USB_DEVICE_H
#define KERNEL_USB_DEVICE_H

#include "../../../shared/types.h"

#define USB_MAX_DEVICES 127

#define USB_MAX_ADDRESS 127

struct usb_device
{
    uint8_t address;
    uint8_t endpoint0_max_packet_size;
    bool low_speed;
    uint32_t controller_index;
    uint8_t port_index;
    uint16_t vendor_id;
    uint16_t product_id;
    uint8_t device_class;
    uint8_t device_subclass;
    uint8_t device_protocol;
    uint8_t bulk_in_endpoint;
    uint8_t bulk_out_endpoint;
    uint8_t bulk_in_max_packet_size;
    uint8_t bulk_out_max_packet_size;
    uint8_t bulk_in_toggle;
    uint8_t bulk_out_toggle;
};

bool usb_device_register(const struct usb_device* device);

bool usb_device_unregister(uint32_t controller_index, uint8_t port_index);

struct usb_device* usb_device_find_by_address(uint8_t address);

struct usb_device* usb_device_find_by_port(uint32_t controller_index, uint8_t port_index);

uint32_t usb_device_get_count(void);

int usb_device_allocate_address(uint8_t* address);

void usb_device_release_address(uint8_t address);

#endif
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000
