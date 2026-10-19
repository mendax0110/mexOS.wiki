---
title: t_log_storage
summary: Log storage structure for persistent logging. 

---

# t_log_storage



Log storage structure for persistent logging. 


`#include <log.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[magic](Classes-structt__log__storage#variable-magic)**  |
| uint32_t | **[version](Classes-structt__log__storage#variable-version)**  |
| uint32_t | **[count](Classes-structt__log__storage#variable-count)**  |
| uint32_t | **[sequence](Classes-structt__log__storage#variable-sequence)**  |
| uint32_t | **[total_written](Classes-structt__log__storage#variable-total-written)**  |
| uint32_t | **[dropped](Classes-structt__log__storage#variable-dropped)**  |

## Public Attributes Documentation

### variable magic

```cpp
uint32_t magic;
```


### variable version

```cpp
uint32_t version;
```


### variable count

```cpp
uint32_t count;
```


### variable sequence

```cpp
uint32_t sequence;
```


### variable total_written

```cpp
uint32_t total_written;
```


### variable dropped

```cpp
uint32_t dropped;
```


-------------------------------

Updated on 2026-10-19 at 18:12:16 +0000