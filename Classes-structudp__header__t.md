---
title: udp_header_t
summary: UDP header structure (8 bytes). 

---

# udp_header_t



UDP header structure (8 bytes). 


`#include <net_stack.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[source_port](Classes/structudp__header__t#variable-source-port)**  |
| uint16_t | **[dest_port](Classes/structudp__header__t#variable-dest-port)**  |
| uint16_t | **[length](Classes/structudp__header__t#variable-length)**  |
| uint16_t | **[checksum](Classes/structudp__header__t#variable-checksum)**  |

## Public Attributes Documentation

### variable source_port

```cpp
uint16_t source_port;
```


### variable dest_port

```cpp
uint16_t dest_port;
```


### variable length

```cpp
uint16_t length;
```


### variable checksum

```cpp
uint16_t checksum;
```


-------------------------------

Updated on 2026-11-14 at 13:01:25 +0000