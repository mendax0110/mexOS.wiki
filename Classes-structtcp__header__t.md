---
title: tcp_header_t
summary: TCP header structure (20 bytes, no options). 

---

# tcp_header_t



TCP header structure (20 bytes, no options). 


`#include <net_stack.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[source_port](Classes/structtcp__header__t#variable-source-port)**  |
| uint16_t | **[dest_port](Classes/structtcp__header__t#variable-dest-port)**  |
| uint32_t | **[sequence_number](Classes/structtcp__header__t#variable-sequence-number)**  |
| uint32_t | **[acknowledgment_number](Classes/structtcp__header__t#variable-acknowledgment-number)**  |
| uint8_t | **[data_offset_reserved](Classes/structtcp__header__t#variable-data-offset-reserved)**  |
| uint8_t | **[flags](Classes/structtcp__header__t#variable-flags)**  |
| uint16_t | **[window_size](Classes/structtcp__header__t#variable-window-size)**  |
| uint16_t | **[checksum](Classes/structtcp__header__t#variable-checksum)**  |
| uint16_t | **[urgent_pointer](Classes/structtcp__header__t#variable-urgent-pointer)**  |

## Public Attributes Documentation

### variable source_port

```cpp
uint16_t source_port;
```


### variable dest_port

```cpp
uint16_t dest_port;
```


### variable sequence_number

```cpp
uint32_t sequence_number;
```


### variable acknowledgment_number

```cpp
uint32_t acknowledgment_number;
```


### variable data_offset_reserved

```cpp
uint8_t data_offset_reserved;
```


### variable flags

```cpp
uint8_t flags;
```


### variable window_size

```cpp
uint16_t window_size;
```


### variable checksum

```cpp
uint16_t checksum;
```


### variable urgent_pointer

```cpp
uint16_t urgent_pointer;
```


-------------------------------

Updated on 2026-12-06 at 13:41:27 +0000