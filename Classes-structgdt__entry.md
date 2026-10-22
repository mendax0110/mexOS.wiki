---
title: gdt_entry
summary: GDT entry structure. 

---

# gdt_entry



GDT entry structure. 


`#include <gdt.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[limit_low](Classes/structgdt__entry#variable-limit-low)**  |
| uint16_t | **[base_low](Classes/structgdt__entry#variable-base-low)**  |
| uint8_t | **[base_mid](Classes/structgdt__entry#variable-base-mid)**  |
| uint8_t | **[access](Classes/structgdt__entry#variable-access)**  |
| uint8_t | **[granularity](Classes/structgdt__entry#variable-granularity)**  |
| uint8_t | **[base_high](Classes/structgdt__entry#variable-base-high)**  |

## Public Attributes Documentation

### variable limit_low

```cpp
uint16_t limit_low;
```


### variable base_low

```cpp
uint16_t base_low;
```


### variable base_mid

```cpp
uint8_t base_mid;
```


### variable access

```cpp
uint8_t access;
```


### variable granularity

```cpp
uint8_t granularity;
```


### variable base_high

```cpp
uint8_t base_high;
```


-------------------------------

Updated on 2026-10-22 at 18:46:14 +0000