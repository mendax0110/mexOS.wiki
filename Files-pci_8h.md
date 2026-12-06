---
title: kernel/drivers/bus/pci.h

---

# kernel/drivers/bus/pci.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[pci_device](Classes/structpci__device)** <br>PCI device structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[pci_init](Files/pci_8h#function-pci-init)**(void )<br>Initialize PCI subsystem and enumerate all devices.  |
| uint8_t | **[pci_config_read_byte](Files/pci_8h#function-pci-config-read-byte)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset)<br>Read 8-bit value from PCI configuration space.  |
| uint16_t | **[pci_config_read_word](Files/pci_8h#function-pci-config-read-word)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset)<br>Read 16-bit value from PCI configuration space.  |
| uint32_t | **[pci_config_read_dword](Files/pci_8h#function-pci-config-read-dword)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset)<br>Read 32-bit value from PCI configuration space.  |
| void | **[pci_config_write_byte](Files/pci_8h#function-pci-config-write-byte)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint8_t value)<br>Write 8-bit value to PCI configuration space.  |
| void | **[pci_config_write_word](Files/pci_8h#function-pci-config-write-word)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint16_t value)<br>Write 16-bit value to PCI configuration space.  |
| void | **[pci_config_write_dword](Files/pci_8h#function-pci-config-write-dword)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint32_t value)<br>Write 32-bit value to PCI configuration space.  |
| struct [pci_device](Classes/structpci__device) * | **[pci_get_devices](Files/pci_8h#function-pci-get-devices)**(void )<br>Get linked list of all detected PCI devices.  |
| struct [pci_device](Classes/structpci__device) * | **[pci_find_device_by_class](Files/pci_8h#function-pci-find-device-by-class)**(uint8_t class_code, uint8_t subclass)<br>Find first PCI device matching class and subclass.  |
| struct [pci_device](Classes/structpci__device) * | **[pci_find_device_by_id](Files/pci_8h#function-pci-find-device-by-id)**(uint16_t vendor_id, uint16_t device_id)<br>Find first PCI device matching vendor and device ID.  |
| uint32_t | **[pci_get_bar](Files/pci_8h#function-pci-get-bar)**(struct [pci_device](Classes/structpci__device) * dev, uint8_t bar_index, uint8_t * is_io)<br>Get Base Address Register (BAR) value and type.  |
| void | **[pci_enable_bus_mastering](Files/pci_8h#function-pci-enable-bus-mastering)**(struct [pci_device](Classes/structpci__device) * dev)<br>Enable PCI bus mastering for device.  |
| void | **[pci_list_devices](Files/pci_8h#function-pci-list-devices)**(void )<br>Print all detected PCI devices to console.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PCI_CONFIG_ADDRESS](Files/pci_8h#define-pci-config-address)**  |
|  | **[PCI_CONFIG_DATA](Files/pci_8h#define-pci-config-data)**  |
|  | **[PCI_VENDOR_INVALID](Files/pci_8h#define-pci-vendor-invalid)**  |
|  | **[PCI_MAX_BUS](Files/pci_8h#define-pci-max-bus)**  |
|  | **[PCI_MAX_DEVICE](Files/pci_8h#define-pci-max-device)**  |
|  | **[PCI_MAX_FUNCTION](Files/pci_8h#define-pci-max-function)**  |
|  | **[PCI_REG_VENDOR_ID](Files/pci_8h#define-pci-reg-vendor-id)**  |
|  | **[PCI_REG_DEVICE_ID](Files/pci_8h#define-pci-reg-device-id)**  |
|  | **[PCI_REG_COMMAND](Files/pci_8h#define-pci-reg-command)**  |
|  | **[PCI_REG_STATUS](Files/pci_8h#define-pci-reg-status)**  |
|  | **[PCI_REG_REVISION](Files/pci_8h#define-pci-reg-revision)**  |
|  | **[PCI_REG_PROG_IF](Files/pci_8h#define-pci-reg-prog-if)**  |
|  | **[PCI_REG_SUBCLASS](Files/pci_8h#define-pci-reg-subclass)**  |
|  | **[PCI_REG_CLASS](Files/pci_8h#define-pci-reg-class)**  |
|  | **[PCI_REG_CACHE_LINE](Files/pci_8h#define-pci-reg-cache-line)**  |
|  | **[PCI_REG_LATENCY](Files/pci_8h#define-pci-reg-latency)**  |
|  | **[PCI_REG_HEADER_TYPE](Files/pci_8h#define-pci-reg-header-type)**  |
|  | **[PCI_REG_BIST](Files/pci_8h#define-pci-reg-bist)**  |
|  | **[PCI_REG_BAR0](Files/pci_8h#define-pci-reg-bar0)**  |
|  | **[PCI_REG_BAR1](Files/pci_8h#define-pci-reg-bar1)**  |
|  | **[PCI_REG_BAR2](Files/pci_8h#define-pci-reg-bar2)**  |
|  | **[PCI_REG_BAR3](Files/pci_8h#define-pci-reg-bar3)**  |
|  | **[PCI_REG_BAR4](Files/pci_8h#define-pci-reg-bar4)**  |
|  | **[PCI_REG_BAR5](Files/pci_8h#define-pci-reg-bar5)**  |
|  | **[PCI_REG_INTERRUPT_LINE](Files/pci_8h#define-pci-reg-interrupt-line)**  |
|  | **[PCI_REG_INTERRUPT_PIN](Files/pci_8h#define-pci-reg-interrupt-pin)**  |
|  | **[PCI_CLASS_UNCLASSIFIED](Files/pci_8h#define-pci-class-unclassified)**  |
|  | **[PCI_CLASS_MASS_STORAGE](Files/pci_8h#define-pci-class-mass-storage)**  |
|  | **[PCI_CLASS_NETWORK](Files/pci_8h#define-pci-class-network)**  |
|  | **[PCI_CLASS_DISPLAY](Files/pci_8h#define-pci-class-display)**  |
|  | **[PCI_CLASS_MULTIMEDIA](Files/pci_8h#define-pci-class-multimedia)**  |
|  | **[PCI_CLASS_MEMORY](Files/pci_8h#define-pci-class-memory)**  |
|  | **[PCI_CLASS_BRIDGE](Files/pci_8h#define-pci-class-bridge)**  |
|  | **[PCI_CLASS_COMMUNICATION](Files/pci_8h#define-pci-class-communication)**  |
|  | **[PCI_CLASS_PERIPHERAL](Files/pci_8h#define-pci-class-peripheral)**  |
|  | **[PCI_CLASS_INPUT](Files/pci_8h#define-pci-class-input)**  |
|  | **[PCI_CLASS_DOCKING](Files/pci_8h#define-pci-class-docking)**  |
|  | **[PCI_CLASS_PROCESSOR](Files/pci_8h#define-pci-class-processor)**  |
|  | **[PCI_CLASS_SERIAL_BUS](Files/pci_8h#define-pci-class-serial-bus)**  |
|  | **[PCI_SUBCLASS_IDE](Files/pci_8h#define-pci-subclass-ide)**  |
|  | **[PCI_BAR_TYPE_MEMORY](Files/pci_8h#define-pci-bar-type-memory)**  |
|  | **[PCI_BAR_TYPE_IO](Files/pci_8h#define-pci-bar-type-io)**  |


## Functions Documentation

### function pci_init

```cpp
void pci_init(
    void 
)
```

Initialize PCI subsystem and enumerate all devices. 

### function pci_config_read_byte

```cpp
uint8_t pci_config_read_byte(
    uint8_t bus,
    uint8_t device,
    uint8_t function,
    uint8_t offset
)
```

Read 8-bit value from PCI configuration space. 

**Parameters**: 

  * **bus** PCI bus number (0-255) 
  * **device** PCI device number (0-31) 
  * **function** PCI function number (0-7) 
  * **offset** Register offset (0-255) 


**Return**: uint8_t Configuration space value 

### function pci_config_read_word

```cpp
uint16_t pci_config_read_word(
    uint8_t bus,
    uint8_t device,
    uint8_t function,
    uint8_t offset
)
```

Read 16-bit value from PCI configuration space. 

**Parameters**: 

  * **bus** PCI bus number (0-255) 
  * **device** PCI device number (0-31) 
  * **function** PCI function number (0-7) 
  * **offset** Register offset (0-254, must be 2-byte aligned) 


**Return**: uint16_t Configuration space value 

### function pci_config_read_dword

```cpp
uint32_t pci_config_read_dword(
    uint8_t bus,
    uint8_t device,
    uint8_t function,
    uint8_t offset
)
```

Read 32-bit value from PCI configuration space. 

**Parameters**: 

  * **bus** PCI bus number (0-255) 
  * **device** PCI device number (0-31) 
  * **function** PCI function number (0-7) 
  * **offset** Register offset (0-252, must be 4-byte aligned) 


**Return**: uint32_t Configuration space value 

### function pci_config_write_byte

```cpp
void pci_config_write_byte(
    uint8_t bus,
    uint8_t device,
    uint8_t function,
    uint8_t offset,
    uint8_t value
)
```

Write 8-bit value to PCI configuration space. 

**Parameters**: 

  * **bus** PCI bus number (0-255) 
  * **device** PCI device number (0-31) 
  * **function** PCI function number (0-7) 
  * **offset** Register offset (0-255) 
  * **value** Value to write 


### function pci_config_write_word

```cpp
void pci_config_write_word(
    uint8_t bus,
    uint8_t device,
    uint8_t function,
    uint8_t offset,
    uint16_t value
)
```

Write 16-bit value to PCI configuration space. 

**Parameters**: 

  * **bus** PCI bus number (0-255) 
  * **device** PCI device number (0-31) 
  * **function** PCI function number (0-7) 
  * **offset** Register offset (0-254, must be 2-byte aligned) 
  * **value** Value to write 


### function pci_config_write_dword

```cpp
void pci_config_write_dword(
    uint8_t bus,
    uint8_t device,
    uint8_t function,
    uint8_t offset,
    uint32_t value
)
```

Write 32-bit value to PCI configuration space. 

**Parameters**: 

  * **bus** PCI bus number (0-255) 
  * **device** PCI device number (0-31) 
  * **function** PCI function number (0-7) 
  * **offset** Register offset (0-252, must be 4-byte aligned) 
  * **value** Value to write 


### function pci_get_devices

```cpp
struct pci_device * pci_get_devices(
    void 
)
```

Get linked list of all detected PCI devices. 

**Return**: struct pci_device* Pointer to first device in list, NULL if none 

### function pci_find_device_by_class

```cpp
struct pci_device * pci_find_device_by_class(
    uint8_t class_code,
    uint8_t subclass
)
```

Find first PCI device matching class and subclass. 

**Parameters**: 

  * **class_code** PCI class code 
  * **subclass** PCI subclass code 


**Return**: struct pci_device* Pointer to device, NULL if not found 

### function pci_find_device_by_id

```cpp
struct pci_device * pci_find_device_by_id(
    uint16_t vendor_id,
    uint16_t device_id
)
```

Find first PCI device matching vendor and device ID. 

**Parameters**: 

  * **vendor_id** PCI vendor ID 
  * **device_id** PCI device ID 


**Return**: struct pci_device* Pointer to device, NULL if not found 

### function pci_get_bar

```cpp
uint32_t pci_get_bar(
    struct pci_device * dev,
    uint8_t bar_index,
    uint8_t * is_io
)
```

Get Base Address Register (BAR) value and type. 

**Parameters**: 

  * **dev** PCI device pointer 
  * **bar_index** BAR index (0-5) 
  * **is_io** Output parameter: 1 if I/O BAR, 0 if memory BAR 


**Return**: uint32_t BAR base address (I/O port or physical memory address) 

### function pci_enable_bus_mastering

```cpp
void pci_enable_bus_mastering(
    struct pci_device * dev
)
```

Enable PCI bus mastering for device. 

**Parameters**: 

  * **dev** PCI device pointer 


### function pci_list_devices

```cpp
void pci_list_devices(
    void 
)
```

Print all detected PCI devices to console. 



## Macros Documentation

### define PCI_CONFIG_ADDRESS

```cpp
#define PCI_CONFIG_ADDRESS 0xCF8
```


### define PCI_CONFIG_DATA

```cpp
#define PCI_CONFIG_DATA 0xCFC
```


### define PCI_VENDOR_INVALID

```cpp
#define PCI_VENDOR_INVALID 0xFFFF
```


### define PCI_MAX_BUS

```cpp
#define PCI_MAX_BUS 256
```


### define PCI_MAX_DEVICE

```cpp
#define PCI_MAX_DEVICE 32
```


### define PCI_MAX_FUNCTION

```cpp
#define PCI_MAX_FUNCTION 8
```


### define PCI_REG_VENDOR_ID

```cpp
#define PCI_REG_VENDOR_ID 0x00
```


### define PCI_REG_DEVICE_ID

```cpp
#define PCI_REG_DEVICE_ID 0x02
```


### define PCI_REG_COMMAND

```cpp
#define PCI_REG_COMMAND 0x04
```


### define PCI_REG_STATUS

```cpp
#define PCI_REG_STATUS 0x06
```


### define PCI_REG_REVISION

```cpp
#define PCI_REG_REVISION 0x08
```


### define PCI_REG_PROG_IF

```cpp
#define PCI_REG_PROG_IF 0x09
```


### define PCI_REG_SUBCLASS

```cpp
#define PCI_REG_SUBCLASS 0x0A
```


### define PCI_REG_CLASS

```cpp
#define PCI_REG_CLASS 0x0B
```


### define PCI_REG_CACHE_LINE

```cpp
#define PCI_REG_CACHE_LINE 0x0C
```


### define PCI_REG_LATENCY

```cpp
#define PCI_REG_LATENCY 0x0D
```


### define PCI_REG_HEADER_TYPE

```cpp
#define PCI_REG_HEADER_TYPE 0x0E
```


### define PCI_REG_BIST

```cpp
#define PCI_REG_BIST 0x0F
```


### define PCI_REG_BAR0

```cpp
#define PCI_REG_BAR0 0x10
```


### define PCI_REG_BAR1

```cpp
#define PCI_REG_BAR1 0x14
```


### define PCI_REG_BAR2

```cpp
#define PCI_REG_BAR2 0x18
```


### define PCI_REG_BAR3

```cpp
#define PCI_REG_BAR3 0x1C
```


### define PCI_REG_BAR4

```cpp
#define PCI_REG_BAR4 0x20
```


### define PCI_REG_BAR5

```cpp
#define PCI_REG_BAR5 0x24
```


### define PCI_REG_INTERRUPT_LINE

```cpp
#define PCI_REG_INTERRUPT_LINE 0x3C
```


### define PCI_REG_INTERRUPT_PIN

```cpp
#define PCI_REG_INTERRUPT_PIN 0x3D
```


### define PCI_CLASS_UNCLASSIFIED

```cpp
#define PCI_CLASS_UNCLASSIFIED 0x00
```


### define PCI_CLASS_MASS_STORAGE

```cpp
#define PCI_CLASS_MASS_STORAGE 0x01
```


### define PCI_CLASS_NETWORK

```cpp
#define PCI_CLASS_NETWORK 0x02
```


### define PCI_CLASS_DISPLAY

```cpp
#define PCI_CLASS_DISPLAY 0x03
```


### define PCI_CLASS_MULTIMEDIA

```cpp
#define PCI_CLASS_MULTIMEDIA 0x04
```


### define PCI_CLASS_MEMORY

```cpp
#define PCI_CLASS_MEMORY 0x05
```


### define PCI_CLASS_BRIDGE

```cpp
#define PCI_CLASS_BRIDGE 0x06
```


### define PCI_CLASS_COMMUNICATION

```cpp
#define PCI_CLASS_COMMUNICATION 0x07
```


### define PCI_CLASS_PERIPHERAL

```cpp
#define PCI_CLASS_PERIPHERAL 0x08
```


### define PCI_CLASS_INPUT

```cpp
#define PCI_CLASS_INPUT 0x09
```


### define PCI_CLASS_DOCKING

```cpp
#define PCI_CLASS_DOCKING 0x0A
```


### define PCI_CLASS_PROCESSOR

```cpp
#define PCI_CLASS_PROCESSOR 0x0B
```


### define PCI_CLASS_SERIAL_BUS

```cpp
#define PCI_CLASS_SERIAL_BUS 0x0C
```


### define PCI_SUBCLASS_IDE

```cpp
#define PCI_SUBCLASS_IDE 0x01
```


### define PCI_BAR_TYPE_MEMORY

```cpp
#define PCI_BAR_TYPE_MEMORY 0
```


### define PCI_BAR_TYPE_IO

```cpp
#define PCI_BAR_TYPE_IO 1
```


## Source code

```cpp
#ifndef KERNEL_PCI_H
#define KERNEL_PCI_H

#include "../../../shared/types.h"

#define PCI_CONFIG_ADDRESS 0xCF8
#define PCI_CONFIG_DATA 0xCFC

#define PCI_VENDOR_INVALID 0xFFFF

#define PCI_MAX_BUS 256
#define PCI_MAX_DEVICE 32
#define PCI_MAX_FUNCTION 8

#define PCI_REG_VENDOR_ID 0x00
#define PCI_REG_DEVICE_ID 0x02
#define PCI_REG_COMMAND 0x04
#define PCI_REG_STATUS 0x06
#define PCI_REG_REVISION 0x08
#define PCI_REG_PROG_IF 0x09
#define PCI_REG_SUBCLASS 0x0A
#define PCI_REG_CLASS 0x0B
#define PCI_REG_CACHE_LINE 0x0C
#define PCI_REG_LATENCY 0x0D
#define PCI_REG_HEADER_TYPE 0x0E
#define PCI_REG_BIST 0x0F
#define PCI_REG_BAR0 0x10
#define PCI_REG_BAR1 0x14
#define PCI_REG_BAR2 0x18
#define PCI_REG_BAR3 0x1C
#define PCI_REG_BAR4 0x20
#define PCI_REG_BAR5 0x24
#define PCI_REG_INTERRUPT_LINE 0x3C
#define PCI_REG_INTERRUPT_PIN 0x3D

#define PCI_CLASS_UNCLASSIFIED 0x00
#define PCI_CLASS_MASS_STORAGE 0x01
#define PCI_CLASS_NETWORK 0x02
#define PCI_CLASS_DISPLAY 0x03
#define PCI_CLASS_MULTIMEDIA 0x04
#define PCI_CLASS_MEMORY 0x05
#define PCI_CLASS_BRIDGE 0x06
#define PCI_CLASS_COMMUNICATION 0x07
#define PCI_CLASS_PERIPHERAL 0x08
#define PCI_CLASS_INPUT 0x09
#define PCI_CLASS_DOCKING 0x0A
#define PCI_CLASS_PROCESSOR 0x0B
#define PCI_CLASS_SERIAL_BUS 0x0C

#define PCI_SUBCLASS_IDE 0x01

#define PCI_BAR_TYPE_MEMORY 0
#define PCI_BAR_TYPE_IO 1

struct pci_device
{
    uint8_t bus;
    uint8_t device;
    uint8_t function;
    uint16_t vendor_id;
    uint16_t device_id;
    uint8_t class_code;
    uint8_t subclass;
    uint8_t prog_if;
    uint8_t revision;
    uint8_t interrupt_line;
    uint8_t interrupt_pin;
    uint32_t bar[6];
    struct pci_device* next;
};

void pci_init(void);

uint8_t pci_config_read_byte(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset);

uint16_t pci_config_read_word(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset);

uint32_t pci_config_read_dword(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset);

void pci_config_write_byte(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint8_t value);

void pci_config_write_word(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint16_t value);

void pci_config_write_dword(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint32_t value);

struct pci_device* pci_get_devices(void);

struct pci_device* pci_find_device_by_class(uint8_t class_code, uint8_t subclass);

struct pci_device* pci_find_device_by_id(uint16_t vendor_id, uint16_t device_id);

uint32_t pci_get_bar(struct pci_device* dev, uint8_t bar_index, uint8_t* is_io);

void pci_enable_bus_mastering(struct pci_device* dev);

void pci_list_devices(void);

#endif // KERNEL_PCI_H
```


-------------------------------

Updated on 2026-12-06 at 13:00:36 +0000
