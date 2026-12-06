---
title: e1000_rx_desc_t
summary: E1000 hardware receive descriptor layout. 

---

# e1000_rx_desc_t



E1000 hardware receive descriptor layout. 


`#include <network.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint64_t | **[addr](Classes/structe1000__rx__desc__t#variable-addr)**  |
| uint16_t | **[length](Classes/structe1000__rx__desc__t#variable-length)**  |
| uint16_t | **[checksum](Classes/structe1000__rx__desc__t#variable-checksum)**  |
| uint8_t | **[status](Classes/structe1000__rx__desc__t#variable-status)**  |
| uint8_t | **[errors](Classes/structe1000__rx__desc__t#variable-errors)**  |
| uint16_t | **[special](Classes/structe1000__rx__desc__t#variable-special)**  |

## Public Attributes Documentation

### variable addr

```cpp
uint64_t addr;
```


### variable length

```cpp
uint16_t length;
```


### variable checksum

```cpp
uint16_t checksum;
```


### variable status

```cpp
uint8_t status;
```


### variable errors

```cpp
uint8_t errors;
```


### variable special

```cpp
uint16_t special;
```


-------------------------------

Updated on 2026-12-06 at 13:03:54 +0000