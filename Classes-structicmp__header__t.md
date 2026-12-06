---
title: icmp_header_t
summary: ICMP header structure (8 bytes). 

---

# icmp_header_t



ICMP header structure (8 bytes). 


`#include <net_stack.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[type](Classes/structicmp__header__t#variable-type)**  |
| uint8_t | **[code](Classes/structicmp__header__t#variable-code)**  |
| uint16_t | **[checksum](Classes/structicmp__header__t#variable-checksum)**  |
| uint32_t | **[rest_of_header](Classes/structicmp__header__t#variable-rest-of-header)**  |

## Public Attributes Documentation

### variable type

```cpp
uint8_t type;
```


### variable code

```cpp
uint8_t code;
```


### variable checksum

```cpp
uint16_t checksum;
```


### variable rest_of_header

```cpp
uint32_t rest_of_header;
```


-------------------------------

Updated on 2026-12-06 at 13:28:10 +0000