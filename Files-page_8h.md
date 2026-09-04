---
title: kernel/mm/page.h

---

# kernel/mm/page.h



## Types

|                | Name           |
| -------------- | -------------- |
| typedef uint32_t page_directory_t[[PAGE_DIRECTORY_ENTRIES](Files-page_8h#define-page-directory-entries)](4096) | **[ALIGNED](Files-page_8h#typedef-aligned)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PAGE_SIZE](Files-page_8h#define-page-size)**  |
|  | **[KERNEL_VIRTUAL_BASE](Files-page_8h#define-kernel-virtual-base)**  |
|  | **[USER_SPACE_END](Files-page_8h#define-user-space-end)**  |
|  | **[KERNEL_PAGE_NUMBER](Files-page_8h#define-kernel-page-number)**  |
|  | **[KERNEL_DIRECT_MAP_MB](Files-page_8h#define-kernel-direct-map-mb)**  |
|  | **[KERNEL_MMIO_VIRT_BASE](Files-page_8h#define-kernel-mmio-virt-base)**  |
|  | **[KERNEL_MMIO_VIRT_SIZE](Files-page_8h#define-kernel-mmio-virt-size)**  |
|  | **[PAGE_DIRECTORY_INDEX](Files-page_8h#define-page-directory-index)**(x)  |
|  | **[PAGE_TABLE_INDEX](Files-page_8h#define-page-table-index)**(x)  |
|  | **[PAGE_GET_PHYSICAL_ADDRESS](Files-page_8h#define-page-get-physical-address)**(x)  |
|  | **[PAGE_PRESENT](Files-page_8h#define-page-present)**  |
|  | **[PAGE_WRITE](Files-page_8h#define-page-write)**  |
|  | **[PAGE_USER](Files-page_8h#define-page-user)**  |
|  | **[PAGE_WRITETHROUGH](Files-page_8h#define-page-writethrough)**  |
|  | **[PAGE_CACHE_DISABLE](Files-page_8h#define-page-cache-disable)**  |
|  | **[PAGE_ACCESSED](Files-page_8h#define-page-accessed)**  |
|  | **[PAGE_DIRTY](Files-page_8h#define-page-dirty)**  |
|  | **[PAGE_SIZE_BIT](Files-page_8h#define-page-size-bit)**  |
|  | **[PAGE_GLOBAL](Files-page_8h#define-page-global)**  |
|  | **[PAGE_SHARED](Files-page_8h#define-page-shared)**  |
|  | **[PAGE_DIRECTORY_ENTRIES](Files-page_8h#define-page-directory-entries)**  |
|  | **[USER_SPACE_ENTRIES](Files-page_8h#define-user-space-entries)**  |
|  | **[KERNEL_SPACE_ENTRIES](Files-page_8h#define-kernel-space-entries)**  |

## Types Documentation

### typedef ALIGNED

```cpp
typedef uint32_t page_table_t[PAGE_DIRECTORY_ENTRIES] ALIGNED(4096);
```





## Macros Documentation

### define PAGE_SIZE

```cpp
#define PAGE_SIZE 0x1000
```


### define KERNEL_VIRTUAL_BASE

```cpp
#define KERNEL_VIRTUAL_BASE 0xC0000000
```


### define USER_SPACE_END

```cpp
#define USER_SPACE_END 0xBFFFFFFF
```


### define KERNEL_PAGE_NUMBER

```cpp
#define KERNEL_PAGE_NUMBER (KERNEL_VIRTUAL_BASE >> 22)
```


### define KERNEL_DIRECT_MAP_MB

```cpp
#define KERNEL_DIRECT_MAP_MB 128
```


### define KERNEL_MMIO_VIRT_BASE

```cpp
#define KERNEL_MMIO_VIRT_BASE (KERNEL_VIRTUAL_BASE + KERNEL_DIRECT_MAP_MB * 1024U * 1024U)
```


### define KERNEL_MMIO_VIRT_SIZE

```cpp
#define KERNEL_MMIO_VIRT_SIZE 0x08000000U
```


### define PAGE_DIRECTORY_INDEX

```cpp
#define PAGE_DIRECTORY_INDEX(
    x
)
(((x) >> 22) & 0x3FF)
```


### define PAGE_TABLE_INDEX

```cpp
#define PAGE_TABLE_INDEX(
    x
)
(((x) >> 12) & 0x3FF)
```


### define PAGE_GET_PHYSICAL_ADDRESS

```cpp
#define PAGE_GET_PHYSICAL_ADDRESS(
    x
)
(*(x) & ~0xFFF)
```


### define PAGE_PRESENT

```cpp
#define PAGE_PRESENT 0x001
```


### define PAGE_WRITE

```cpp
#define PAGE_WRITE 0x002
```


### define PAGE_USER

```cpp
#define PAGE_USER 0x004
```


### define PAGE_WRITETHROUGH

```cpp
#define PAGE_WRITETHROUGH 0x008
```


### define PAGE_CACHE_DISABLE

```cpp
#define PAGE_CACHE_DISABLE 0x010
```


### define PAGE_ACCESSED

```cpp
#define PAGE_ACCESSED 0x020
```


### define PAGE_DIRTY

```cpp
#define PAGE_DIRTY 0x040
```


### define PAGE_SIZE_BIT

```cpp
#define PAGE_SIZE_BIT 0x080
```


### define PAGE_GLOBAL

```cpp
#define PAGE_GLOBAL 0x100
```


### define PAGE_SHARED

```cpp
#define PAGE_SHARED 0x200
```


### define PAGE_DIRECTORY_ENTRIES

```cpp
#define PAGE_DIRECTORY_ENTRIES 1024
```


### define USER_SPACE_ENTRIES

```cpp
#define USER_SPACE_ENTRIES 768
```


### define KERNEL_SPACE_ENTRIES

```cpp
#define KERNEL_SPACE_ENTRIES 256
```


## Source code

```cpp
#ifndef KERNEL_PAGE_H
#define KERNEL_PAGE_H

#include "../../shared/types.h"

#define PAGE_SIZE 0x1000

#define KERNEL_VIRTUAL_BASE 0xC0000000
#define USER_SPACE_END 0xBFFFFFFF

#define KERNEL_PAGE_NUMBER   (KERNEL_VIRTUAL_BASE >> 22)   // 768 PDE index is wherea kernel begins...
#define KERNEL_DIRECT_MAP_MB 128

#define KERNEL_MMIO_VIRT_BASE (KERNEL_VIRTUAL_BASE + KERNEL_DIRECT_MAP_MB * 1024U * 1024U)
#define KERNEL_MMIO_VIRT_SIZE 0x08000000U

#define PAGE_DIRECTORY_INDEX(x) (((x) >> 22) & 0x3FF)
#define PAGE_TABLE_INDEX(x) (((x) >> 12) & 0x3FF)
#define PAGE_GET_PHYSICAL_ADDRESS(x) (*(x) & ~0xFFF)

#define PAGE_PRESENT       0x001
#define PAGE_WRITE         0x002
#define PAGE_USER          0x004
#define PAGE_WRITETHROUGH  0x008
#define PAGE_CACHE_DISABLE 0x010
#define PAGE_ACCESSED      0x020
#define PAGE_DIRTY         0x040
#define PAGE_SIZE_BIT      0x080
#define PAGE_GLOBAL        0x100
#define PAGE_SHARED        0x200

#define PAGE_DIRECTORY_ENTRIES 1024
#define USER_SPACE_ENTRIES 768
#define KERNEL_SPACE_ENTRIES 256

typedef uint32_t page_directory_t[PAGE_DIRECTORY_ENTRIES] ALIGNED(4096);
typedef uint32_t page_table_t[PAGE_DIRECTORY_ENTRIES] ALIGNED(4096);

#endif // KERNEL_PAGE_H
```


-------------------------------

Updated on 2026-09-04 at 21:29:53 +0000
