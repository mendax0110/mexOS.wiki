---
title: multiboot_info_min
summary: Struct to represent the min multiboot info. 

---

# multiboot_info_min



Struct to represent the min multiboot info. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[flags](Classes/structmultiboot__info__min#variable-flags)**  |
| uint32_t | **[mem_lower](Classes/structmultiboot__info__min#variable-mem-lower)**  |
| uint32_t | **[mem_upper](Classes/structmultiboot__info__min#variable-mem-upper)**  |
| uint32_t | **[boot_device](Classes/structmultiboot__info__min#variable-boot-device)**  |
| uint32_t | **[cmdline](Classes/structmultiboot__info__min#variable-cmdline)**  |
| uint32_t | **[mods_count](Classes/structmultiboot__info__min#variable-mods-count)**  |
| uint32_t | **[mods_addr](Classes/structmultiboot__info__min#variable-mods-addr)**  |
| struct [multiboot_elf_shdr_info](Classes/structmultiboot__elf__shdr__info) | **[elf_sec](Classes/structmultiboot__info__min#variable-elf-sec)**  |

## Public Attributes Documentation

### variable flags

```cpp
uint32_t flags;
```


### variable mem_lower

```cpp
uint32_t mem_lower;
```


### variable mem_upper

```cpp
uint32_t mem_upper;
```


### variable boot_device

```cpp
uint32_t boot_device;
```


### variable cmdline

```cpp
uint32_t cmdline;
```


### variable mods_count

```cpp
uint32_t mods_count;
```


### variable mods_addr

```cpp
uint32_t mods_addr;
```


### variable elf_sec

```cpp
struct multiboot_elf_shdr_info elf_sec;
```


-------------------------------

Updated on 2026-08-31 at 17:33:48 +0000