---
title: mbr_partition
summary: MBR partition entry structure. 

---

# mbr_partition



MBR partition entry structure. 


`#include <disk_install.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[status](Classes/structmbr__partition#variable-status)**  |
| uint8_t[3] | **[first_chs](Classes/structmbr__partition#variable-first-chs)**  |
| uint8_t | **[type](Classes/structmbr__partition#variable-type)**  |
| uint8_t[3] | **[last_chs](Classes/structmbr__partition#variable-last-chs)**  |
| uint32_t | **[first_lba](Classes/structmbr__partition#variable-first-lba)**  |
| uint32_t | **[sector_count](Classes/structmbr__partition#variable-sector-count)**  |

## Public Attributes Documentation

### variable status

```cpp
uint8_t status;
```


### variable first_chs

```cpp
uint8_t[3] first_chs;
```


### variable type

```cpp
uint8_t type;
```


### variable last_chs

```cpp
uint8_t[3] last_chs;
```


### variable first_lba

```cpp
uint32_t first_lba;
```


### variable sector_count

```cpp
uint32_t sector_count;
```


-------------------------------

Updated on 2026-12-06 at 13:40:46 +0000