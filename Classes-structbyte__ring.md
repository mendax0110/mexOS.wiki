---
title: byte_ring
summary: Ring buffer structure for pseudo-terminal input/output. 

---

# byte_ring



Ring buffer structure for pseudo-terminal input/output. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| char[PTY_BUFFER_SIZE] | **[data](Classes/structbyte__ring#variable-data)**  |
| uint32_t | **[head](Classes/structbyte__ring#variable-head)**  |
| uint32_t | **[tail](Classes/structbyte__ring#variable-tail)**  |

## Public Attributes Documentation

### variable data

```cpp
char[PTY_BUFFER_SIZE] data;
```


### variable head

```cpp
uint32_t head;
```


### variable tail

```cpp
uint32_t tail;
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000