---
title: kernel/arch/i686/boot_defines.h

---

# kernel/arch/i686/boot_defines.h



## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PAGE_SIZE](Files-boot__defines_8h#define-page-size)**  |
|  | **[KERNEL_VIRTUAL_BASE](Files-boot__defines_8h#define-kernel-virtual-base)**  |
|  | **[KERNEL_PAGE_NUMBER](Files-boot__defines_8h#define-kernel-page-number)**  |
|  | **[USER_SPACE_END](Files-boot__defines_8h#define-user-space-end)**  |
|  | **[BOOT_MAP_PDES](Files-boot__defines_8h#define-boot-map-pdes)**  |
|  | **[KERNEL_DIRECT_MAP_MB](Files-boot__defines_8h#define-kernel-direct-map-mb)**  |
|  | **[KERNEL_MMIO_VIRT_BASE](Files-boot__defines_8h#define-kernel-mmio-virt-base)**  |
|  | **[KERNEL_MMIO_VIRT_SIZE](Files-boot__defines_8h#define-kernel-mmio-virt-size)**  |
|  | **[PAGE_DIRECTORY_INDEX](Files-boot__defines_8h#define-page-directory-index)**(x)  |
|  | **[PAGE_TABLE_INDEX](Files-boot__defines_8h#define-page-table-index)**(x)  |
|  | **[PAGE_GET_PHYSICAL_ADDRESS](Files-boot__defines_8h#define-page-get-physical-address)**(x)  |
|  | **[PAGE_PRESENT](Files-boot__defines_8h#define-page-present)**  |
|  | **[PAGE_WRITE](Files-boot__defines_8h#define-page-write)**  |
|  | **[PAGE_USER](Files-boot__defines_8h#define-page-user)**  |
|  | **[PAGE_WRITETHROUGH](Files-boot__defines_8h#define-page-writethrough)**  |
|  | **[PAGE_CACHE_DISABLE](Files-boot__defines_8h#define-page-cache-disable)**  |
|  | **[PAGE_ACCESSED](Files-boot__defines_8h#define-page-accessed)**  |
|  | **[PAGE_DIRTY](Files-boot__defines_8h#define-page-dirty)**  |
|  | **[PAGE_SIZE_BIT](Files-boot__defines_8h#define-page-size-bit)**  |
|  | **[PAGE_GLOBAL](Files-boot__defines_8h#define-page-global)**  |
|  | **[PAGE_SHARED](Files-boot__defines_8h#define-page-shared)**  |
|  | **[PAGE_DIRECTORY_ENTRIES](Files-boot__defines_8h#define-page-directory-entries)**  |
|  | **[USER_SPACE_ENTRIES](Files-boot__defines_8h#define-user-space-entries)**  |
|  | **[KERNEL_SPACE_ENTRIES](Files-boot__defines_8h#define-kernel-space-entries)**  |
|  | **[PDE_4MB_MAP](Files-boot__defines_8h#define-pde-4mb-map)**  |
|  | **[MB_ALIGN](Files-boot__defines_8h#define-mb-align)**  |
|  | **[MB_MEMINFO](Files-boot__defines_8h#define-mb-meminfo)**  |
|  | **[MB_VIDEO](Files-boot__defines_8h#define-mb-video)**  |
|  | **[MB_MAGIC](Files-boot__defines_8h#define-mb-magic)**  |
|  | **[MB_FLAGS](Files-boot__defines_8h#define-mb-flags)**  |
|  | **[MB_FLAGS_GFX](Files-boot__defines_8h#define-mb-flags-gfx)**  |
|  | **[MB_CHECKSUM](Files-boot__defines_8h#define-mb-checksum)**  |
|  | **[MB_CHECKSUM_GFX](Files-boot__defines_8h#define-mb-checksum-gfx)**  |
|  | **[CR0_SET_PG](Files-boot__defines_8h#define-cr0-set-pg)**  |
|  | **[CR0_CLEAR_EM](Files-boot__defines_8h#define-cr0-clear-em)**  |
|  | **[CR0_SET_MP_NE](Files-boot__defines_8h#define-cr0-set-mp-ne)**  |
|  | **[CR4_SET_PSE](Files-boot__defines_8h#define-cr4-set-pse)**  |
|  | **[CR4_SET_SSE](Files-boot__defines_8h#define-cr4-set-sse)**  |




## Macros Documentation

### define PAGE_SIZE

```cpp
#define PAGE_SIZE 0x1000
```


### define KERNEL_VIRTUAL_BASE

```cpp
#define KERNEL_VIRTUAL_BASE 0xC0000000
```


### define KERNEL_PAGE_NUMBER

```cpp
#define KERNEL_PAGE_NUMBER (KERNEL_VIRTUAL_BASE >> 22)
```


### define USER_SPACE_END

```cpp
#define USER_SPACE_END 0xBFFFFFFF
```


### define BOOT_MAP_PDES

```cpp
#define BOOT_MAP_PDES 16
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


### define PDE_4MB_MAP

```cpp
#define PDE_4MB_MAP (PAGE_PRESENT | PAGE_WRITE | PAGE_SIZE_BIT)
```


### define MB_ALIGN

```cpp
#define MB_ALIGN (1 << 0)
```


### define MB_MEMINFO

```cpp
#define MB_MEMINFO (1 << 1)
```


### define MB_VIDEO

```cpp
#define MB_VIDEO (1 << 2)
```


### define MB_MAGIC

```cpp
#define MB_MAGIC 0x1BADB002
```


### define MB_FLAGS

```cpp
#define MB_FLAGS (MB_ALIGN | MB_MEMINFO)
```


### define MB_FLAGS_GFX

```cpp
#define MB_FLAGS_GFX (MB_FLAGS | MB_VIDEO)
```


### define MB_CHECKSUM

```cpp
#define MB_CHECKSUM (-(MB_MAGIC + MB_FLAGS))
```


### define MB_CHECKSUM_GFX

```cpp
#define MB_CHECKSUM_GFX (-(MB_MAGIC + MB_FLAGS_GFX))
```


### define CR0_SET_PG

```cpp
#define CR0_SET_PG 0x80000000
```


### define CR0_CLEAR_EM

```cpp
#define CR0_CLEAR_EM 0xFFFFFFF3
```


### define CR0_SET_MP_NE

```cpp
#define CR0_SET_MP_NE 0x22
```


### define CR4_SET_PSE

```cpp
#define CR4_SET_PSE 0x00000010
```


### define CR4_SET_SSE

```cpp
#define CR4_SET_SSE 0x600
```


## Source code

```cpp
#ifndef KERNEL_BOOT_DEFINES_H
#define KERNEL_BOOT_DEFINES_H

#define PAGE_SIZE 0x1000
#define KERNEL_VIRTUAL_BASE 0xC0000000
#define KERNEL_PAGE_NUMBER   (KERNEL_VIRTUAL_BASE >> 22)   // 768 PDE index is wherea kernel begins...
#define USER_SPACE_END 0xBFFFFFFF
#define BOOT_MAP_PDES 16 // 16 * 4MB = 64MB identity mapped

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

#define PDE_4MB_MAP (PAGE_PRESENT | PAGE_WRITE | PAGE_SIZE_BIT)

#define MB_ALIGN (1 << 0)
#define MB_MEMINFO (1 << 1)
#define MB_VIDEO (1 << 2)
#define MB_MAGIC 0x1BADB002

#define MB_FLAGS (MB_ALIGN | MB_MEMINFO) // boot.S
#define MB_FLAGS_GFX (MB_FLAGS | MB_VIDEO) // boot_gfx.S

#define MB_CHECKSUM (-(MB_MAGIC + MB_FLAGS)) // boot.s
#define MB_CHECKSUM_GFX (-(MB_MAGIC + MB_FLAGS_GFX)) // boot_gfx.s

#define CR0_SET_PG 0x80000000
#define CR0_CLEAR_EM 0xFFFFFFF3
#define CR0_SET_MP_NE 0x22
#define CR4_SET_PSE 0x00000010
#define CR4_SET_SSE 0x600

#endif // KERNEL_BOOT_DEFINES_H
```


-------------------------------

Updated on 2026-09-13 at 15:33:07 +0000
