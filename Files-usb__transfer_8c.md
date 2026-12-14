---
title: kernel/drivers/usb/usb_transfer.c

---

# kernel/drivers/usb/usb_transfer.c



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[usb_transfer_control](Files/usb__transfer_8c#function-usb-transfer-control)**(struct [usb_device](Classes/structusb__device) * device, const struct [usb_setup_packet](Classes/structusb__setup__packet) * setup, void * data, uint16_t length, uint16_t * actual_length)<br>Performs a USB control transfer to the specified device using the provided setup packet and data buffer.  |
| int | **[usb_bulk_transfer](Files/usb__transfer_8c#function-usb-bulk-transfer)**(struct [usb_device](Classes/structusb__device) * device, uint8_t endpoint_address, void * data, uint32_t length, uint32_t * actual_length)<br>Performs a USB bulk transfer to the specified device using the provided endpoint address and data buffer.  |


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



## Source code

```cpp
#include "usb_transfer.h"
#include "uhci.h"

int usb_transfer_control(struct usb_device* device, const struct usb_setup_packet* setup, void* data, const uint16_t length, uint16_t* actual_length)
{
    if (!device || !setup || setup->length != length)
    {
        return -1;
    }

    const uint8_t setup_bytes[8] = {
        setup->request_type,
        setup->request,
        (uint8_t)setup->value,
        (uint8_t)(setup->value >> 8),
        (uint8_t)setup->index,
        (uint8_t)(setup->index >> 8),
        (uint8_t)setup->length,
        (uint8_t)(setup->length >> 8),
    };

    return uhci_control_transfer(device, setup_bytes, data, length, actual_length);
}

int usb_bulk_transfer(struct usb_device* device, const uint8_t endpoint_address, void* data, const uint32_t length, uint32_t* actual_length)
{
    return uhci_bulk_transfer(device, endpoint_address, data, length, actual_length);
}
```


-------------------------------

Updated on 2026-12-14 at 19:32:30 +0000
