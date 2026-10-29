---
title: acpi_madt_io_apic
summary: MADT I/O APIC entry. 

---

# acpi_madt_io_apic



MADT I/O APIC entry. 


`#include <acpi.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct [acpi_madt_entry](Classes/structacpi__madt__entry) | **[header](Classes/structacpi__madt__io__apic#variable-header)**  |
| uint8_t | **[io_apic_id](Classes/structacpi__madt__io__apic#variable-io-apic-id)**  |
| uint8_t | **[reserved](Classes/structacpi__madt__io__apic#variable-reserved)**  |
| uint32_t | **[io_apic_address](Classes/structacpi__madt__io__apic#variable-io-apic-address)**  |
| uint32_t | **[global_system_interrupt_base](Classes/structacpi__madt__io__apic#variable-global-system-interrupt-base)**  |

## Public Attributes Documentation

### variable header

```cpp
struct acpi_madt_entry header;
```


### variable io_apic_id

```cpp
uint8_t io_apic_id;
```


### variable reserved

```cpp
uint8_t reserved;
```


### variable io_apic_address

```cpp
uint32_t io_apic_address;
```


### variable global_system_interrupt_base

```cpp
uint32_t global_system_interrupt_base;
```


-------------------------------

Updated on 2026-10-29 at 06:11:06 +0000