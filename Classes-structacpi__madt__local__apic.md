---
title: acpi_madt_local_apic
summary: MADT Local APIC entry. 

---

# acpi_madt_local_apic



MADT Local APIC entry. 


`#include <acpi.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct [acpi_madt_entry](Classes-structacpi__madt__entry) | **[header](Classes-structacpi__madt__local__apic#variable-header)**  |
| uint8_t | **[processor_id](Classes-structacpi__madt__local__apic#variable-processor-id)**  |
| uint8_t | **[apic_id](Classes-structacpi__madt__local__apic#variable-apic-id)**  |
| uint32_t | **[flags](Classes-structacpi__madt__local__apic#variable-flags)**  |

## Public Attributes Documentation

### variable header

```cpp
struct acpi_madt_entry header;
```


### variable processor_id

```cpp
uint8_t processor_id;
```


### variable apic_id

```cpp
uint8_t apic_id;
```


### variable flags

```cpp
uint32_t flags;
```


-------------------------------

Updated on 2026-09-13 at 15:33:07 +0000