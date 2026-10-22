---
title: diskfs_dirent
summary: Directory entry structure (32 bytes). 

---

# diskfs_dirent



Directory entry structure (32 bytes). 


`#include <diskfs.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[inode](Classes/structdiskfs__dirent#variable-inode)**  |
| char[DISKFS_MAX_FILENAME] | **[name](Classes/structdiskfs__dirent#variable-name)**  |

## Public Attributes Documentation

### variable inode

```cpp
uint32_t inode;
```


### variable name

```cpp
char[DISKFS_MAX_FILENAME] name;
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000