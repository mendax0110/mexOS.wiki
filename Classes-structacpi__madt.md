---
title: acpi_madt
summary: MADT header (Multiple APIC Description Table). 

---

# acpi_madt



MADT header (Multiple APIC Description Table). 


`#include <acpi.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct [acpi_sdt_header](Classes/structacpi__sdt__header) | **[header](Classes/structacpi__madt#variable-header)**  |
| uint32_t | **[local_apic_address](Classes/structacpi__madt#variable-local-apic-address)**  |
| uint32_t | **[flags](Classes/structacpi__madt#variable-flags)**  |
| uint8_t[] | **[entries](Classes/structacpi__madt#variable-entries)**  |

## Public Attributes Documentation

### variable header

```cpp
struct acpi_sdt_header header;
```


### variable local_apic_address

```cpp
uint32_t local_apic_address;
```


### variable flags

```cpp
uint32_t flags;
```


### variable entries

```cpp
uint8_t[] entries;
```


-------------------------------

Updated on 2026-12-06 at 12:55:28 +0000