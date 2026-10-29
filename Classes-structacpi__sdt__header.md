---
title: acpi_sdt_header
summary: ACPI SDT header. 

---

# acpi_sdt_header



ACPI SDT header. 


`#include <acpi.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[signature](Classes/structacpi__sdt__header#variable-signature)**  |
| uint32_t | **[length](Classes/structacpi__sdt__header#variable-length)**  |
| uint8_t | **[revision](Classes/structacpi__sdt__header#variable-revision)**  |
| uint8_t | **[checksum](Classes/structacpi__sdt__header#variable-checksum)**  |
| char[6] | **[oem_id](Classes/structacpi__sdt__header#variable-oem-id)**  |
| char[8] | **[oem_table_id](Classes/structacpi__sdt__header#variable-oem-table-id)**  |
| uint32_t | **[oem_revision](Classes/structacpi__sdt__header#variable-oem-revision)**  |
| uint32_t | **[creator_id](Classes/structacpi__sdt__header#variable-creator-id)**  |
| uint32_t | **[creator_revision](Classes/structacpi__sdt__header#variable-creator-revision)**  |

## Public Attributes Documentation

### variable signature

```cpp
uint32_t signature;
```


### variable length

```cpp
uint32_t length;
```


### variable revision

```cpp
uint8_t revision;
```


### variable checksum

```cpp
uint8_t checksum;
```


### variable oem_id

```cpp
char[6] oem_id;
```


### variable oem_table_id

```cpp
char[8] oem_table_id;
```


### variable oem_revision

```cpp
uint32_t oem_revision;
```


### variable creator_id

```cpp
uint32_t creator_id;
```


### variable creator_revision

```cpp
uint32_t creator_revision;
```


-------------------------------

Updated on 2026-10-29 at 06:11:06 +0000