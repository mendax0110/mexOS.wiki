---
title: elf32_header
summary: ELF32 file header structure. 

---

# elf32_header



ELF32 file header structure. 


`#include <elf.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t[16] | **[e_ident](Classes/structelf32__header#variable-e-ident)**  |
| uint16_t | **[e_type](Classes/structelf32__header#variable-e-type)**  |
| uint16_t | **[e_machine](Classes/structelf32__header#variable-e-machine)**  |
| uint32_t | **[e_version](Classes/structelf32__header#variable-e-version)**  |
| uint32_t | **[e_entry](Classes/structelf32__header#variable-e-entry)**  |
| uint32_t | **[e_phoff](Classes/structelf32__header#variable-e-phoff)**  |
| uint32_t | **[e_shoff](Classes/structelf32__header#variable-e-shoff)**  |
| uint32_t | **[e_flags](Classes/structelf32__header#variable-e-flags)**  |
| uint16_t | **[e_ehsize](Classes/structelf32__header#variable-e-ehsize)**  |
| uint16_t | **[e_phentsize](Classes/structelf32__header#variable-e-phentsize)**  |
| uint16_t | **[e_phnum](Classes/structelf32__header#variable-e-phnum)**  |
| uint16_t | **[e_shentsize](Classes/structelf32__header#variable-e-shentsize)**  |
| uint16_t | **[e_shnum](Classes/structelf32__header#variable-e-shnum)**  |
| uint16_t | **[e_shstrndx](Classes/structelf32__header#variable-e-shstrndx)**  |

## Public Attributes Documentation

### variable e_ident

```cpp
uint8_t[16] e_ident;
```


### variable e_type

```cpp
uint16_t e_type;
```


### variable e_machine

```cpp
uint16_t e_machine;
```


### variable e_version

```cpp
uint32_t e_version;
```


### variable e_entry

```cpp
uint32_t e_entry;
```


### variable e_phoff

```cpp
uint32_t e_phoff;
```


### variable e_shoff

```cpp
uint32_t e_shoff;
```


### variable e_flags

```cpp
uint32_t e_flags;
```


### variable e_ehsize

```cpp
uint16_t e_ehsize;
```


### variable e_phentsize

```cpp
uint16_t e_phentsize;
```


### variable e_phnum

```cpp
uint16_t e_phnum;
```


### variable e_shentsize

```cpp
uint16_t e_shentsize;
```


### variable e_shnum

```cpp
uint16_t e_shnum;
```


### variable e_shstrndx

```cpp
uint16_t e_shstrndx;
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000