---
title: kernel/mm/pmm.h

---

# kernel/mm/pmm.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[pmm_init](Files/pmm_8h#function-pmm-init)**(uint32_t mem_size, uint32_t bitmap_addr)<br>Initialize the Physical Memory Manager (PMM).  |
| void | **[pmm_init_region](Files/pmm_8h#function-pmm-init-region)**(uint32_t base, uint32_t size)<br>Initialize a memory region for PMM.  |
| void | **[pmm_deinit_region](Files/pmm_8h#function-pmm-deinit-region)**(uint32_t base, uint32_t size)<br>Deinitialize a memory region from PMM.  |
| void * | **[pmm_alloc_block](Files/pmm_8h#function-pmm-alloc-block)**(void )<br>Allocate a single memory block.  |
| void | **[pmm_free_block](Files/pmm_8h#function-pmm-free-block)**(void * p)<br>Free a single memory block.  |
| void * | **[pmm_alloc_blocks](Files/pmm_8h#function-pmm-alloc-blocks)**(uint32_t count)<br>Allocate multiple contiguous memory blocks.  |
| void | **[pmm_free_blocks](Files/pmm_8h#function-pmm-free-blocks)**(void * p, uint32_t count)<br>Free multiple contiguous memory blocks.  |
| uint32_t | **[pmm_get_memory_size](Files/pmm_8h#function-pmm-get-memory-size)**(void )<br>Get the total memory size managed by PMM.  |
| uint32_t | **[pmm_get_block_count](Files/pmm_8h#function-pmm-get-block-count)**(void )<br>Get the total number of memory blocks managed by PMM.  |
| uint32_t | **[pmm_get_used_block_count](Files/pmm_8h#function-pmm-get-used-block-count)**(void )<br>Get the number of used memory blocks.  |
| uint32_t | **[pmm_get_free_block_count](Files/pmm_8h#function-pmm-get-free-block-count)**(void )<br>Get the number of free memory blocks.  |
| void | **[pmm_shutdown](Files/pmm_8h#function-pmm-shutdown)**(void )<br>Shutdown the Physical Memory Manager (PMM).  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PMM_BLOCK_SIZE](Files/pmm_8h#define-pmm-block-size)** <br>Physical Memory Manager (PMM) constants.  |
|  | **[PMM_BLOCKS_PER_BYTE](Files/pmm_8h#define-pmm-blocks-per-byte)**  |


## Functions Documentation

### function pmm_init

```cpp
void pmm_init(
    uint32_t mem_size,
    uint32_t bitmap_addr
)
```

Initialize the Physical Memory Manager (PMM). 

**Parameters**: 

  * **mem_size** Total memory size in bytes 
  * **bitmap_addr** The address to store the PMM bitmap 


### function pmm_init_region

```cpp
void pmm_init_region(
    uint32_t base,
    uint32_t size
)
```

Initialize a memory region for PMM. 

**Parameters**: 

  * **base** The base address of the region 
  * **size** The size of the region in bytes 


### function pmm_deinit_region

```cpp
void pmm_deinit_region(
    uint32_t base,
    uint32_t size
)
```

Deinitialize a memory region from PMM. 

**Parameters**: 

  * **base** The base address of the region 
  * **size** The size of the region in bytes 


### function pmm_alloc_block

```cpp
void * pmm_alloc_block(
    void 
)
```

Allocate a single memory block. 

**Return**: Pointer to the allocated block, or NULL on failure 

### function pmm_free_block

```cpp
void pmm_free_block(
    void * p
)
```

Free a single memory block. 

**Parameters**: 

  * **p** Pointer to the block to free 


### function pmm_alloc_blocks

```cpp
void * pmm_alloc_blocks(
    uint32_t count
)
```

Allocate multiple contiguous memory blocks. 

**Parameters**: 

  * **count** Number of blocks to allocate 


**Return**: Pointer to the allocated blocks, or NULL on failure 

### function pmm_free_blocks

```cpp
void pmm_free_blocks(
    void * p,
    uint32_t count
)
```

Free multiple contiguous memory blocks. 

**Parameters**: 

  * **p** Pointer to the blocks to free 
  * **count** Number of blocks to free 


### function pmm_get_memory_size

```cpp
uint32_t pmm_get_memory_size(
    void 
)
```

Get the total memory size managed by PMM. 

**Return**: Total memory size in bytes 

### function pmm_get_block_count

```cpp
uint32_t pmm_get_block_count(
    void 
)
```

Get the total number of memory blocks managed by PMM. 

**Return**: Total number of blocks 

### function pmm_get_used_block_count

```cpp
uint32_t pmm_get_used_block_count(
    void 
)
```

Get the number of used memory blocks. 

**Return**: Number of used blocks 

### function pmm_get_free_block_count

```cpp
uint32_t pmm_get_free_block_count(
    void 
)
```

Get the number of free memory blocks. 

**Return**: Number of free blocks 

### function pmm_shutdown

```cpp
void pmm_shutdown(
    void 
)
```

Shutdown the Physical Memory Manager (PMM). 



## Macros Documentation

### define PMM_BLOCK_SIZE

```cpp
#define PMM_BLOCK_SIZE 4096
```

Physical Memory Manager (PMM) constants. 

### define PMM_BLOCKS_PER_BYTE

```cpp
#define PMM_BLOCKS_PER_BYTE 8
```


## Source code

```cpp
#ifndef KERNEL_PMM_H
#define KERNEL_PMM_H

#include "../../shared/types.h"

#define PMM_BLOCK_SIZE   4096
#define PMM_BLOCKS_PER_BYTE 8

void pmm_init(uint32_t mem_size, uint32_t bitmap_addr);

void pmm_init_region(uint32_t base, uint32_t size);

void pmm_deinit_region(uint32_t base, uint32_t size);

void* pmm_alloc_block(void);

void pmm_free_block(void* p);

void* pmm_alloc_blocks(uint32_t count);

void pmm_free_blocks(void* p, uint32_t count);

uint32_t pmm_get_memory_size(void);

uint32_t pmm_get_block_count(void);

uint32_t pmm_get_used_block_count(void);

uint32_t pmm_get_free_block_count(void);

void pmm_shutdown(void);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:36:03 +0000
