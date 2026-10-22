---
title: kernel/drivers/bus/pci.c

---

# kernel/drivers/bus/pci.c



## Functions

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[pci_config_read_byte](Files/pci_8c#function-pci-config-read-byte)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset)<br>Read 8-bit value from PCI configuration space.  |
| uint16_t | **[pci_config_read_word](Files/pci_8c#function-pci-config-read-word)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset)<br>Read 16-bit value from PCI configuration space.  |
| uint32_t | **[pci_config_read_dword](Files/pci_8c#function-pci-config-read-dword)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset)<br>Read 32-bit value from PCI configuration space.  |
| void | **[pci_config_write_byte](Files/pci_8c#function-pci-config-write-byte)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint8_t value)<br>Write 8-bit value to PCI configuration space.  |
| void | **[pci_config_write_word](Files/pci_8c#function-pci-config-write-word)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint16_t value)<br>Write 16-bit value to PCI configuration space.  |
| void | **[pci_config_write_dword](Files/pci_8c#function-pci-config-write-dword)**(uint8_t bus, uint8_t device, uint8_t function, uint8_t offset, uint32_t value)<br>Write 32-bit value to PCI configuration space.  |
| void | **[pci_check_function](Files/pci_8c#function-pci-check-function)**(const uint8_t bus, const uint8_t device, const uint8_t function) |
| void | **[pci_check_device](Files/pci_8c#function-pci-check-device)**(const uint8_t bus, const uint8_t device) |
| void | **[pci_check_bus](Files/pci_8c#function-pci-check-bus)**(const uint8_t bus) |
| void | **[pci_init](Files/pci_8c#function-pci-init)**(void )<br>Initialize PCI subsystem and enumerate all devices.  |
| struct [pci_device](Classes/structpci__device) * | **[pci_get_devices](Files/pci_8c#function-pci-get-devices)**(void )<br>Get linked list of all detected PCI devices.  |
| struct [pci_device](Classes/structpci__device) * | **[pci_find_device_by_class](Files/pci_8c#function-pci-find-device-by-class)**(uint8_t class_code, uint8_t subclass)<br>Find first PCI device matching class and subclass.  |
| struct [pci_device](Classes/structpci__device) * | **[pci_find_device_by_id](Files/pci_8c#function-pci-find-device-by-id)**(uint16_t vendor_id, uint16_t device_id)<br>Find first PCI device matching vendor and device ID.  |
| uint32_t | **[pci_get_bar](Files/pci_8c#function-pci-get-bar)**(struct [pci_device](Classes/structpci__device) * dev, uint8_t bar_index, uint8_t * is_io)<br>Get Base Address Register (BAR) value and type.  |
| void | **[pci_enable_bus_mastering](Files/pci_8c#function-pci-enable-bus-mastering)**(struct [pci_device](Classes/structpci__device) * dev)<br>Enable PCI bus mastering for device.  |
| void | **[pci_list_devices](Files/pci_8c#function-pci-list-devices)**(void )<br>Print all detected PCI devices to console.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [pci_device](Classes/structpci__device) * | **[pci_device_list](Files/pci_8c#variable-pci-device-list)**  |
| const char *[] | **[pci_class_names](Files/pci_8c#variable-pci-class-names)**  |


## Functions Documentation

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


### function pci_check_function

```cpp
static void pci_check_function(
    const uint8_t bus,
    const uint8_t device,
    const uint8_t function
)
```


### function pci_check_device

```cpp
static void pci_check_device(
    const uint8_t bus,
    const uint8_t device
)
```


### function pci_check_bus

```cpp
static void pci_check_bus(
    const uint8_t bus
)
```


### function pci_init

```cpp
void pci_init(
    void 
)
```

Initialize PCI subsystem and enumerate all devices. 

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


## Attributes Documentation

### variable pci_device_list

```cpp
static struct pci_device * pci_device_list = NULL;
```


### variable pci_class_names

```cpp
static const char *[] pci_class_names =
{
    "Unclassified",
    "Mass Storage",
    "Network",
    "Display",
    "Multimedia",
    "Memory",
    "Bridge",
    "Communication",
    "Peripheral",
    "Input Device",
    "Docking Station",
    "Processor",
    "Serial Bus",
    "Wireless",
    "Intelligent I/O",
    "Satellite",
    "Encryption",
    "Signal Processing"
};
```



## Source code

```cpp
#include "pci.h"
#include "arch/i686/arch.h"
#include "lib/log.h"
#include "mm/heap.h"

static struct pci_device* pci_device_list = NULL;

static const char* pci_class_names[] =
{
    "Unclassified",
    "Mass Storage",
    "Network",
    "Display",
    "Multimedia",
    "Memory",
    "Bridge",
    "Communication",
    "Peripheral",
    "Input Device",
    "Docking Station",
    "Processor",
    "Serial Bus",
    "Wireless",
    "Intelligent I/O",
    "Satellite",
    "Encryption",
    "Signal Processing"
};

uint8_t pci_config_read_byte(const uint8_t bus, const uint8_t device, const uint8_t function, const uint8_t offset)
{
    const uint32_t address = ((bus << 16) | (device << 11) | (function << 8) | (offset & 0xFC) | 0x80000000);
    outl(PCI_CONFIG_ADDRESS, address);
    return (uint8_t)((inl(PCI_CONFIG_DATA) >> ((offset & 3) * 8)) & 0xFF);
}

uint16_t pci_config_read_word(const uint8_t bus, const uint8_t device, const uint8_t function, const uint8_t offset)
{
    const uint32_t address = ((bus << 16) | (device << 11) | (function << 8) | (offset & 0xFC) | 0x80000000);
    outl(PCI_CONFIG_ADDRESS, address);
    return (uint16_t)((inl(PCI_CONFIG_DATA) >> ((offset & 2) * 8)) & 0xFFFF);
}

uint32_t pci_config_read_dword(const uint8_t bus, const uint8_t device, const uint8_t function, const uint8_t offset)
{
    const uint32_t address = ((bus << 16) | (device << 11) | (function << 8) | (offset & 0xFC) | 0x80000000);
    outl(PCI_CONFIG_ADDRESS, address);
    return inl(PCI_CONFIG_DATA);
}

void pci_config_write_byte(const uint8_t bus, const uint8_t device, const uint8_t function, const uint8_t offset, const uint8_t value)
{
    const uint32_t address = ((bus << 16) | (device << 11) | (function << 8) | (offset & 0xFC) | 0x80000000);
    outl(PCI_CONFIG_ADDRESS, address);
    uint32_t data = inl(PCI_CONFIG_DATA);
    const uint8_t shift = (offset & 3) * 8;
    data &= ~(0xFF << shift);
    data |= ((uint32_t)value << shift);
    outl(PCI_CONFIG_DATA, data);
}

void pci_config_write_word(const uint8_t bus, const uint8_t device, const uint8_t function, const uint8_t offset, const uint16_t value)
{
    const uint32_t address = ((bus << 16) | (device << 11) | (function << 8) | (offset & 0xFC) | 0x80000000);
    outl(PCI_CONFIG_ADDRESS, address);
    uint32_t data = inl(PCI_CONFIG_DATA);
    const uint8_t shift = (offset & 2) * 8;
    data &= ~(0xFFFF << shift);
    data |= ((uint32_t)value << shift);
    outl(PCI_CONFIG_DATA, data);
}

void pci_config_write_dword(const uint8_t bus, const uint8_t device, const uint8_t function, const uint8_t offset, const uint32_t value)
{
    const uint32_t address = ((bus << 16) | (device << 11) | (function << 8) | (offset & 0xFC) | 0x80000000);
    outl(PCI_CONFIG_ADDRESS, address);
    outl(PCI_CONFIG_DATA, value);
}

static void pci_check_function(const uint8_t bus, const uint8_t device, const uint8_t function)
{
    const uint16_t vendor_id = pci_config_read_word(bus, device, function, PCI_REG_VENDOR_ID);

    if (vendor_id == PCI_VENDOR_INVALID)
    {
        log_error_fmt("Invalid vendor ID for %d:%d.%d", bus, device, function);
        return;
    }

    struct pci_device* dev = kmalloc(sizeof(struct pci_device));
    if (!dev)
    {
        log_error_fmt("Failed to allocate memory for device %d:%d.%d", bus, device, function);
        return;
    }

    memset(dev, 0, sizeof(struct pci_device));

    dev->bus = bus;
    dev->device = device;
    dev->function = function;
    dev->vendor_id = vendor_id;
    dev->device_id = pci_config_read_word(bus, device, function, PCI_REG_DEVICE_ID);
    dev->class_code = pci_config_read_byte(bus, device, function, PCI_REG_CLASS);
    dev->subclass = pci_config_read_byte(bus, device, function, PCI_REG_SUBCLASS);
    dev->prog_if = pci_config_read_byte(bus, device, function, PCI_REG_PROG_IF);
    dev->revision = pci_config_read_byte(bus, device, function, PCI_REG_REVISION);
    dev->interrupt_line = pci_config_read_byte(bus, device, function, PCI_REG_INTERRUPT_LINE);
    dev->interrupt_pin = pci_config_read_byte(bus, device, function, PCI_REG_INTERRUPT_PIN);

    for (int i = 0; i < 6; i++)
    {
        dev->bar[i] = pci_config_read_dword(bus, device, function, PCI_REG_BAR0 + (i * 4));
    }

    dev->next = pci_device_list;
    pci_device_list = dev;

    log_info_fmt("%d:%d.%d - Vendor: 0x%x Device: 0x%x Class: 0x%x Sub: 0x%x",
                 bus, device, function, vendor_id, dev->device_id,
                 dev->class_code, dev->subclass);
}

static void pci_check_device(const uint8_t bus, const uint8_t device)
{
    uint16_t vendor_id = pci_config_read_word(bus, device, 0, PCI_REG_VENDOR_ID);

    if (vendor_id == PCI_VENDOR_INVALID)
    {
        log_error_fmt("Invalid vendor ID for %d:%d", bus, device);
        return;
    }

    pci_check_function(bus, device, 0);

    const uint8_t header_type = pci_config_read_byte(bus, device, 0, PCI_REG_HEADER_TYPE);
    if (header_type & 0x80)
    {
        for (uint8_t function = 1; function < PCI_MAX_FUNCTION; function++)
        {
            vendor_id = pci_config_read_word(bus, device, function, PCI_REG_VENDOR_ID);
            if (vendor_id != PCI_VENDOR_INVALID)
            {
                pci_check_function(bus, device, function);
            }
        }
    }
}

static void pci_check_bus(const uint8_t bus)
{
    for (uint8_t device = 0; device < PCI_MAX_DEVICE; device++)
    {
        pci_check_device(bus, device);
    }
}

void pci_init(void)
{
    log_info("Initializing PCI bus enumeration");

    pci_device_list = NULL;

    const uint8_t header_type = pci_config_read_byte(0, 0, 0, PCI_REG_HEADER_TYPE);

    if ((header_type & 0x80) == 0)
    {
        pci_check_bus(0);
    }
    else
    {
        for (uint8_t function = 0; function < PCI_MAX_FUNCTION; function++)
        {
            const uint16_t vendor_id = pci_config_read_word(0, 0, function, PCI_REG_VENDOR_ID);
            if (vendor_id != PCI_VENDOR_INVALID)
            {
                pci_check_bus(function);
            }
        }
    }

    int count = 0;
    const struct pci_device* dev = pci_device_list;
    while (dev)
    {
        count++;
        dev = dev->next;
    }

    log_info_fmt("Total devices found: %d", count);
}

struct pci_device* pci_get_devices(void)
{
    return pci_device_list;
}

struct pci_device* pci_find_device_by_class(const uint8_t class_code, const uint8_t subclass)
{
    struct pci_device* dev = pci_device_list;

    while (dev)
    {
        if (dev->class_code == class_code && dev->subclass == subclass)
        {
            return dev;
        }
        dev = dev->next;
    }

    return NULL;
}

struct pci_device* pci_find_device_by_id(const uint16_t vendor_id, const uint16_t device_id)
{
    struct pci_device* dev = pci_device_list;

    while (dev)
    {
        if (dev->vendor_id == vendor_id && dev->device_id == device_id)
        {
            return dev;
        }
        dev = dev->next;
    }

    return NULL;
}

uint32_t pci_get_bar(struct pci_device* dev, const uint8_t bar_index, uint8_t* is_io)
{
    if (!dev || bar_index >= 6)
    {
        return 0;
    }

    const uint32_t bar = dev->bar[bar_index];

    if (bar & 1)
    {
        if (is_io)
        {
            *is_io = 1;
        }
        return bar & 0xFFFFFFFC;
    }

    if (is_io)
    {
        *is_io = 0;
    }
    return bar & 0xFFFFFFF0;
}

void pci_enable_bus_mastering(struct pci_device* dev)
{
    if (!dev)
    {
        return;
    }

    uint16_t command = pci_config_read_word(dev->bus, dev->device, dev->function, PCI_REG_COMMAND);
    command |= 0x04;
    pci_config_write_word(dev->bus, dev->device, dev->function, PCI_REG_COMMAND, command);

    log_info_fmt("Enabled bus mastering for %d:%d.%d", dev->bus, dev->device, dev->function);
}

void pci_list_devices(void)
{
    const struct pci_device* dev = pci_device_list;
    int count = 0;

    log_info("\nPCI Devices:\n");
    log_info("============\n");

    while (dev)
    {
        const char* class_name = "Unknown";
        if (dev->class_code < 18)
        {
            class_name = pci_class_names[dev->class_code];
        }

        log_info_fmt("%d:%d.%d - Vendor: 0x%x Device: 0x%x Class: 0x%x Sub: 0x%x",
                     dev->bus, dev->device, dev->function,
                     dev->vendor_id, dev->device_id,
                     dev->class_code, dev->subclass);
        log_info_fmt("Class Name: %s", class_name);
        count++;
        dev = dev->next;
    }

    log_info_fmt("Total devices listed: %d", count);
}
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000
