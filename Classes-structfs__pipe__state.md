---
title: fs_pipe_state
summary: Struct to represent a pipe state. 

---

# fs_pipe_state



Struct to represent a pipe state. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[used](Classes-structfs__pipe__state#variable-used)**  |
| uint32_t | **[readers](Classes-structfs__pipe__state#variable-readers)**  |
| uint32_t | **[writers](Classes-structfs__pipe__state#variable-writers)**  |
| uint32_t | **[head](Classes-structfs__pipe__state#variable-head)**  |
| uint32_t | **[tail](Classes-structfs__pipe__state#variable-tail)**  |
| char[FS_PIPE_BUFFER] | **[data](Classes-structfs__pipe__state#variable-data)**  |

## Public Attributes Documentation

### variable used

```cpp
bool used;
```


### variable readers

```cpp
uint32_t readers;
```


### variable writers

```cpp
uint32_t writers;
```


### variable head

```cpp
uint32_t head;
```


### variable tail

```cpp
uint32_t tail;
```


### variable data

```cpp
char[FS_PIPE_BUFFER] data;
```


-------------------------------

Updated on 2026-08-31 at 17:54:09 +0000