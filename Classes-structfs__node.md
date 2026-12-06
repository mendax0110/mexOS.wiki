---
title: fs_node
summary: Filesystem node structure. 

---

# fs_node



Filesystem node structure. 


`#include <fs.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| char[FS_MAX_NAME] | **[name](Classes/structfs__node#variable-name)**  |
| uint8_t | **[type](Classes/structfs__node#variable-type)**  |
| uint8_t | **[used](Classes/structfs__node#variable-used)**  |
| uint32_t | **[size](Classes/structfs__node#variable-size)**  |
| uint32_t | **[parent_idx](Classes/structfs__node#variable-parent-idx)**  |
| uint8_t[FS_MAX_FILE_SIZE] | **[data](Classes/structfs__node#variable-data)**  |

## Public Attributes Documentation

### variable name

```cpp
char[FS_MAX_NAME] name;
```


### variable type

```cpp
uint8_t type;
```


### variable used

```cpp
uint8_t used;
```


### variable size

```cpp
uint32_t size;
```


### variable parent_idx

```cpp
uint32_t parent_idx;
```


### variable data

```cpp
uint8_t[FS_MAX_FILE_SIZE] data;
```


-------------------------------

Updated on 2026-12-06 at 12:47:00 +0000