---
title: acpi_rsdp
summary: RSDP struct (root sys despr ptr). 

---

# acpi_rsdp



RSDP struct (root sys despr ptr). 


`#include <acpi.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| char[8] | **[signature](Classes/structacpi__rsdp#variable-signature)**  |
| uint8_t | **[checksum](Classes/structacpi__rsdp#variable-checksum)**  |
| char[6] | **[oem_id](Classes/structacpi__rsdp#variable-oem-id)**  |
| uint8_t | **[revision](Classes/structacpi__rsdp#variable-revision)**  |
| uint32_t | **[rsdt_address](Classes/structacpi__rsdp#variable-rsdt-address)**  |
| uint32_t | **[length](Classes/structacpi__rsdp#variable-length)**  |
| uint64_t | **[xsdt_address](Classes/structacpi__rsdp#variable-xsdt-address)**  |
| uint8_t | **[extended_checksum](Classes/structacpi__rsdp#variable-extended-checksum)**  |
| uint8_t[3] | **[reserved](Classes/structacpi__rsdp#variable-reserved)**  |

## Public Attributes Documentation

### variable signature

```cpp
char[8] signature;
```


### variable checksum

```cpp
uint8_t checksum;
```


### variable oem_id

```cpp
char[6] oem_id;
```


### variable revision

```cpp
uint8_t revision;
```


### variable rsdt_address

```cpp
uint32_t rsdt_address;
```


### variable length

```cpp
uint32_t length;
```


### variable xsdt_address

```cpp
uint64_t xsdt_address;
```


### variable extended_checksum

```cpp
uint8_t extended_checksum;
```


### variable reserved

```cpp
uint8_t[3] reserved;
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000