---
title: elf32_sym
summary: ELF32 symbol table entry structure. 

---

# elf32_sym



ELF32 symbol table entry structure. 


`#include <elf.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[st_name](Classes-structelf32__sym#variable-st-name)**  |
| uint32_t | **[st_value](Classes-structelf32__sym#variable-st-value)**  |
| uint32_t | **[st_size](Classes-structelf32__sym#variable-st-size)**  |
| uint8_t | **[st_info](Classes-structelf32__sym#variable-st-info)**  |
| uint8_t | **[st_other](Classes-structelf32__sym#variable-st-other)**  |
| uint16_t | **[st_shndx](Classes-structelf32__sym#variable-st-shndx)**  |

## Public Attributes Documentation

### variable st_name

```cpp
uint32_t st_name;
```


### variable st_value

```cpp
uint32_t st_value;
```


### variable st_size

```cpp
uint32_t st_size;
```


### variable st_info

```cpp
uint8_t st_info;
```


### variable st_other

```cpp
uint8_t st_other;
```


### variable st_shndx

```cpp
uint16_t st_shndx;
```


-------------------------------

Updated on 2026-09-07 at 20:27:30 +0000