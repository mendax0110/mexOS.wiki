---
title: hba_cmd_tbl
summary: Command Table. 

---

# hba_cmd_tbl



Command Table. 


`#include <ahci.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t[64] | **[cfis](Classes-structhba__cmd__tbl#variable-cfis)**  |
| uint8_t[16] | **[acmd](Classes-structhba__cmd__tbl#variable-acmd)**  |
| uint8_t[48] | **[rsv](Classes-structhba__cmd__tbl#variable-rsv)**  |
| struct [hba_prdt_entry](Classes-structhba__prdt__entry)[1] | **[prdt_entry](Classes-structhba__cmd__tbl#variable-prdt-entry)**  |

## Public Attributes Documentation

### variable cfis

```cpp
uint8_t[64] cfis;
```


### variable acmd

```cpp
uint8_t[16] acmd;
```


### variable rsv

```cpp
uint8_t[48] rsv;
```


### variable prdt_entry

```cpp
struct hba_prdt_entry[1] prdt_entry;
```


-------------------------------

Updated on 2026-09-13 at 15:33:07 +0000