---
title: diskfs_inode
summary: Inode structure (512 bytes). 

---

# diskfs_inode



Inode structure (512 bytes). 


`#include <diskfs.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[type](Classes/structdiskfs__inode#variable-type)**  |
| uint32_t | **[size](Classes/structdiskfs__inode#variable-size)**  |
| uint32_t[DISKFS_DIRECT_BLOCKS] | **[blocks](Classes/structdiskfs__inode#variable-blocks)**  |
| uint32_t | **[ctime](Classes/structdiskfs__inode#variable-ctime)**  |
| uint32_t | **[mtime](Classes/structdiskfs__inode#variable-mtime)**  |
| uint32_t | **[parent_inode](Classes/structdiskfs__inode#variable-parent-inode)**  |
| uint8_t[12] | **[pad](Classes/structdiskfs__inode#variable-pad)**  |

## Public Attributes Documentation

### variable type

```cpp
uint32_t type;
```


### variable size

```cpp
uint32_t size;
```


### variable blocks

```cpp
uint32_t[DISKFS_DIRECT_BLOCKS] blocks;
```


### variable ctime

```cpp
uint32_t ctime;
```


### variable mtime

```cpp
uint32_t mtime;
```


### variable parent_inode

```cpp
uint32_t parent_inode;
```


### variable pad

```cpp
uint8_t[12] pad;
```


-------------------------------

Updated on 2026-11-01 at 19:06:38 +0000