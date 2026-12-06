---
title: diskfs_superblock
summary: Superblock structure (fits in 512-byte sector). 

---

# diskfs_superblock



Superblock structure (fits in 512-byte sector). 


`#include <diskfs.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[magic](Classes/structdiskfs__superblock#variable-magic)**  |
| uint32_t | **[version](Classes/structdiskfs__superblock#variable-version)**  |
| uint32_t | **[total_inodes](Classes/structdiskfs__superblock#variable-total-inodes)**  |
| uint32_t | **[total_blocks](Classes/structdiskfs__superblock#variable-total-blocks)**  |
| uint32_t | **[free_inodes](Classes/structdiskfs__superblock#variable-free-inodes)**  |
| uint32_t | **[free_blocks](Classes/structdiskfs__superblock#variable-free-blocks)**  |
| uint32_t | **[root_inode](Classes/structdiskfs__superblock#variable-root-inode)**  |
| uint32_t | **[block_size](Classes/structdiskfs__superblock#variable-block-size)**  |
| uint8_t[480] | **[pad](Classes/structdiskfs__superblock#variable-pad)**  |

## Public Attributes Documentation

### variable magic

```cpp
uint32_t magic;
```


### variable version

```cpp
uint32_t version;
```


### variable total_inodes

```cpp
uint32_t total_inodes;
```


### variable total_blocks

```cpp
uint32_t total_blocks;
```


### variable free_inodes

```cpp
uint32_t free_inodes;
```


### variable free_blocks

```cpp
uint32_t free_blocks;
```


### variable root_inode

```cpp
uint32_t root_inode;
```


### variable block_size

```cpp
uint32_t block_size;
```


### variable pad

```cpp
uint8_t[480] pad;
```


-------------------------------

Updated on 2026-12-06 at 13:36:03 +0000