---
title: kernel/drivers/usb/usb_transfer.h

---

# kernel/drivers/usb/usb_transfer.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[usb_setup_packet](Classes/structusb__setup__packet)** <br>Represents a USB setup packet used for control transfers.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[usb_transfer_control](Files/usb__transfer_8h#function-usb-transfer-control)**(struct [usb_device](Classes/structusb__device) * device, const struct [usb_setup_packet](Classes/structusb__setup__packet) * setup, void * data, uint16_t length, uint16_t * actual_length)<br>Performs a USB control transfer to the specified device using the provided setup packet and data buffer.  |
| int | **[usb_bulk_transfer](Files/usb__transfer_8h#function-usb-bulk-transfer)**(struct [usb_device](Classes/structusb__device) * device, uint8_t endpoint_address, void * data, uint32_t length, uint32_t * actual_length)<br>Performs a USB bulk transfer to the specified device using the provided endpoint address and data buffer.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [usb_setup_packet](Classes/structusb__setup__packet) | **[PACKED](Files/usb__transfer_8h#variable-packed)**  |


## Functions Documentation

### function usb_transfer_control

```cpp
int usb_transfer_control(
    struct usb_device * device,
    const struct usb_setup_packet * setup,
    void * data,
    uint16_t length,
    uint16_t * actual_length
)
```

Performs a USB control transfer to the specified device using the provided setup packet and data buffer. 

**Parameters**: 

  * **device** The USB device to which the control transfer is directed. 
  * **setup** The setup packet containing the request type, request, value, index, and length for the control transfer. 
  * **data** The data buffer for the control transfer. 
  * **length** The length of the data buffer. 
  * **actual_length** A pointer to a variable that will store the actual length of the data transferred. 


**Return**: The result of the control transfer. 

### function usb_bulk_transfer

```cpp
int usb_bulk_transfer(
    struct usb_device * device,
    uint8_t endpoint_address,
    void * data,
    uint32_t length,
    uint32_t * actual_length
)
```

Performs a USB bulk transfer to the specified device using the provided endpoint address and data buffer. 

**Parameters**: 

  * **device** The USB device to which the bulk transfer is directed. 
  * **endpoint_address** The address of the endpoint to which the bulk transfer is directed. 
  * **data** The data buffer for the bulk transfer. 
  * **length** The length of the data buffer. 
  * **actual_length** A pointer to a variable that will store the actual length of the data transferred. 


**Return**: The result of the bulk transfer. 


## Attributes Documentation

### variable PACKED

```cpp
struct usb_setup_packet PACKED;
```



## Source code

```cpp
#ifndef KERNEL_USB_TRANSFER_H
#define KERNEL_USB_TRANSFER_H

#include "usb_device.h"

struct usb_setup_packet
{
    uint8_t request_type;
    uint8_t request;
    uint16_t value;
    uint16_t index;
    uint16_t length;
} PACKED;

int usb_transfer_control(struct usb_device* device, const struct usb_setup_packet* setup, void* data, uint16_t length, uint16_t* actual_length);

int usb_bulk_transfer(struct usb_device* device, uint8_t endpoint_address, void* data, uint32_t length, uint32_t* actual_length);

#endif // KERNEL_USB_TRANSFER_H
```


-------------------------------

Updated on 2026-12-06 at 13:40:46 +0000
