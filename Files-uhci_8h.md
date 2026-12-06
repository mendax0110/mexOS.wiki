---
title: kernel/drivers/usb/uhci.h

---

# kernel/drivers/usb/uhci.h



## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[uhci_init](Files/uhci_8h#function-uhci-init)**(uint32_t controller_index, uint16_t io_base)<br>Initializes the UHCI controller for the specified controller index and I/O base address.  |
| void | **[uhci_shutdown](Files/uhci_8h#function-uhci-shutdown)**(uint32_t controller_index)<br>Shuts down the UHCI controller for the specified controller index.  |
| int | **[uhci_control_transfer](Files/uhci_8h#function-uhci-control-transfer)**(struct [usb_device](Classes/structusb__device) * device, const uint8_t setup[8], void * data, uint16_t length, uint16_t * actual_length)<br>Performs a UHCI control transfer to the specified USB device using the provided setup packet and data buffer.  |
| int | **[uhci_bulk_transfer](Files/uhci_8h#function-uhci-bulk-transfer)**(struct [usb_device](Classes/structusb__device) * device, uint8_t endpoint_address, void * data, uint32_t length, uint32_t * actual_length)<br>Performs a UHCI bulk transfer to the specified USB device using the provided data buffer.  |


## Functions Documentation

### function uhci_init

```cpp
bool uhci_init(
    uint32_t controller_index,
    uint16_t io_base
)
```

Initializes the UHCI controller for the specified controller index and I/O base address. 

**Parameters**: 

  * **controller_index** The index of the UHCI controller to initialize (0 to UHCI_MAX_CONTROLLERS - 1). 
  * **io_base** The I/O base address of the UHCI controller. 


**Return**: true if initialization is successful, false otherwise. 

### function uhci_shutdown

```cpp
void uhci_shutdown(
    uint32_t controller_index
)
```

Shuts down the UHCI controller for the specified controller index. 

**Parameters**: 

  * **controller_index** The index of the UHCI controller to shut down (0 to UHCI_MAX_CONTROLLERS - 1). 


### function uhci_control_transfer

```cpp
int uhci_control_transfer(
    struct usb_device * device,
    const uint8_t setup[8],
    void * data,
    uint16_t length,
    uint16_t * actual_length
)
```

Performs a UHCI control transfer to the specified USB device using the provided setup packet and data buffer. 

**Parameters**: 

  * **device** The USB device to which the control transfer is directed. 
  * **setup** The setup packet containing the request type, request, value, index, and length for the control transfer. 
  * **data** The data buffer for the control transfer. 
  * **length** The length of the data buffer. 
  * **actual_length** A pointer to a variable that will store the actual length of the data transferred. 


**Return**: 0 on success, -1 on failure. 

### function uhci_bulk_transfer

```cpp
int uhci_bulk_transfer(
    struct usb_device * device,
    uint8_t endpoint_address,
    void * data,
    uint32_t length,
    uint32_t * actual_length
)
```

Performs a UHCI bulk transfer to the specified USB device using the provided data buffer. 

**Parameters**: 

  * **device** The USB device to which the bulk transfer is directed. 
  * **endpoint_address** The address of the endpoint to which the transfer is directed. 
  * **data** The data buffer for the bulk transfer. 
  * **length** The length of the data buffer. 
  * **actual_length** A pointer to a variable that will store the actual length of the data transferred. 


**Return**: 0 on success, -1 on failure. 



## Source code

```cpp
#ifndef KERNEL_UHCI_H
#define KERNEL_UHCI_H

#include "../../../shared/types.h"
#include "usb_device.h"

bool uhci_init(uint32_t controller_index, uint16_t io_base);

void uhci_shutdown(uint32_t controller_index);

int uhci_control_transfer(struct usb_device* device, const uint8_t setup[8], void* data, uint16_t length, uint16_t* actual_length);

int uhci_bulk_transfer(struct usb_device* device, uint8_t endpoint_address, void* data, uint32_t length, uint32_t* actual_length);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:26:11 +0000
