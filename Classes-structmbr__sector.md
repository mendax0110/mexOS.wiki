---
title: mbr_sector
summary: MBR sector structure. 

---

# mbr_sector



MBR sector structure. 


`#include <disk_install.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t[MBR_PARTITION_TABLE_OFFSET] | **[boot_code](Classes/structmbr__sector#variable-boot-code)**  |
| struct [mbr_partition](Classes/structmbr__partition)[4] | **[partitions](Classes/structmbr__sector#variable-partitions)**  |
| uint16_t | **[signature](Classes/structmbr__sector#variable-signature)**  |

## Public Attributes Documentation

### variable boot_code

```cpp
uint8_t[MBR_PARTITION_TABLE_OFFSET] boot_code;
```


### variable partitions

```cpp
struct mbr_partition[4] partitions;
```


### variable signature

```cpp
uint16_t signature;
```


-------------------------------

Updated on 2026-12-06 at 13:26:10 +0000