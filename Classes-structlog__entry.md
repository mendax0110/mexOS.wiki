---
title: log_entry
summary: Log entry structure. 

---

# log_entry



Log entry structure. 


`#include <log.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[sequence](Classes-structlog__entry#variable-sequence)**  |
| uint32_t | **[timestamp](Classes-structlog__entry#variable-timestamp)**  |
| uint8_t | **[level](Classes-structlog__entry#variable-level)**  |
| uint8_t | **[flags](Classes-structlog__entry#variable-flags)**  |
| uint16_t | **[reserved](Classes-structlog__entry#variable-reserved)**  |
| char[LOG_MAX_MSG_LEN] | **[message](Classes-structlog__entry#variable-message)**  |

## Public Attributes Documentation

### variable sequence

```cpp
uint32_t sequence;
```


### variable timestamp

```cpp
uint32_t timestamp;
```


### variable level

```cpp
uint8_t level;
```


### variable flags

```cpp
uint8_t flags;
```


### variable reserved

```cpp
uint16_t reserved;
```


### variable message

```cpp
char[LOG_MAX_MSG_LEN] message;
```


-------------------------------

Updated on 2026-09-25 at 15:14:33 +0000