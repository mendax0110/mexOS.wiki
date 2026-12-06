---
title: hba_mem
summary: HBA Memory structure. 

---

# hba_mem



HBA Memory structure. 


`#include <ahci.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[cap](Classes/structhba__mem#variable-cap)**  |
| uint32_t | **[ghc](Classes/structhba__mem#variable-ghc)**  |
| uint32_t | **[is](Classes/structhba__mem#variable-is)**  |
| uint32_t | **[pi](Classes/structhba__mem#variable-pi)**  |
| uint32_t | **[vs](Classes/structhba__mem#variable-vs)**  |
| uint32_t | **[ccc_ctl](Classes/structhba__mem#variable-ccc-ctl)**  |
| uint32_t | **[ccc_pts](Classes/structhba__mem#variable-ccc-pts)**  |
| uint32_t | **[em_loc](Classes/structhba__mem#variable-em-loc)**  |
| uint32_t | **[em_ctl](Classes/structhba__mem#variable-em-ctl)**  |
| uint32_t | **[cap2](Classes/structhba__mem#variable-cap2)**  |
| uint32_t | **[bohc](Classes/structhba__mem#variable-bohc)**  |
| uint8_t[0xA0-0x2C] | **[rsv](Classes/structhba__mem#variable-rsv)**  |
| uint8_t[0x100-0xA0] | **[vendor](Classes/structhba__mem#variable-vendor)**  |
| struct [hba_port](Classes/structhba__port)[32] | **[ports](Classes/structhba__mem#variable-ports)**  |

## Public Attributes Documentation

### variable cap

```cpp
uint32_t cap;
```


### variable ghc

```cpp
uint32_t ghc;
```


### variable is

```cpp
uint32_t is;
```


### variable pi

```cpp
uint32_t pi;
```


### variable vs

```cpp
uint32_t vs;
```


### variable ccc_ctl

```cpp
uint32_t ccc_ctl;
```


### variable ccc_pts

```cpp
uint32_t ccc_pts;
```


### variable em_loc

```cpp
uint32_t em_loc;
```


### variable em_ctl

```cpp
uint32_t em_ctl;
```


### variable cap2

```cpp
uint32_t cap2;
```


### variable bohc

```cpp
uint32_t bohc;
```


### variable rsv

```cpp
uint8_t[0xA0-0x2C] rsv;
```


### variable vendor

```cpp
uint8_t[0x100-0xA0] vendor;
```


### variable ports

```cpp
struct hba_port[32] ports;
```


-------------------------------

Updated on 2026-12-06 at 13:38:49 +0000