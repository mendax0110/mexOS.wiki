---
title: hba_fis
summary: Received FIS structure. 

---

# hba_fis



Received FIS structure. 


`#include <ahci.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t[0x20] | **[dsfis](Classes/structhba__fis#variable-dsfis)**  |
| uint8_t[4] | **[rsv0](Classes/structhba__fis#variable-rsv0)**  |
| uint8_t[0x20] | **[psfis](Classes/structhba__fis#variable-psfis)**  |
| uint8_t[12] | **[rsv1](Classes/structhba__fis#variable-rsv1)**  |
| uint8_t[0x18] | **[rfis](Classes/structhba__fis#variable-rfis)**  |
| uint8_t[4] | **[rsv2](Classes/structhba__fis#variable-rsv2)**  |
| uint8_t[8] | **[sdbfis](Classes/structhba__fis#variable-sdbfis)**  |
| uint8_t[64] | **[ufis](Classes/structhba__fis#variable-ufis)**  |
| uint8_t[96] | **[rsv3](Classes/structhba__fis#variable-rsv3)**  |

## Public Attributes Documentation

### variable dsfis

```cpp
uint8_t[0x20] dsfis;
```


### variable rsv0

```cpp
uint8_t[4] rsv0;
```


### variable psfis

```cpp
uint8_t[0x20] psfis;
```


### variable rsv1

```cpp
uint8_t[12] rsv1;
```


### variable rfis

```cpp
uint8_t[0x18] rfis;
```


### variable rsv2

```cpp
uint8_t[4] rsv2;
```


### variable sdbfis

```cpp
uint8_t[8] sdbfis;
```


### variable ufis

```cpp
uint8_t[64] ufis;
```


### variable rsv3

```cpp
uint8_t[96] rsv3;
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000