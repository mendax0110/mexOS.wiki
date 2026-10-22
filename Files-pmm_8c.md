---
title: kernel/mm/pmm.c

---

# kernel/mm/pmm.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[bitmap_set](Files/pmm_8c#function-bitmap-set)**(const uint32_t bit) |
| void | **[bitmap_unset](Files/pmm_8c#function-bitmap-unset)**(const uint32_t bit) |
| int | **[bitmap_test](Files/pmm_8c#function-bitmap-test)**(const uint32_t bit) |
| int | **[bitmap_first_free](Files/pmm_8c#function-bitmap-first-free)**(void ) |
| int | **[bitmap_first_free_s](Files/pmm_8c#function-bitmap-first-free-s)**(const uint32_t size) |
| void | **[pmm_init](Files/pmm_8c#function-pmm-init)**(uint32_t mem_size, uint32_t bitmap_addr)<br>Initialize the Physical Memory Manager (PMM).  |
| void | **[pmm_init_region](Files/pmm_8c#function-pmm-init-region)**(uint32_t base, uint32_t size)<br>Initialize a memory region for PMM.  |
| void | **[pmm_deinit_region](Files/pmm_8c#function-pmm-deinit-region)**(uint32_t base, uint32_t size)<br>Deinitialize a memory region from PMM.  |
| void * | **[pmm_alloc_block](Files/pmm_8c#function-pmm-alloc-block)**(void )<br>Allocate a single memory block.  |
| void | **[pmm_free_block](Files/pmm_8c#function-pmm-free-block)**(void * p)<br>Free a single memory block.  |
| void * | **[pmm_alloc_blocks](Files/pmm_8c#function-pmm-alloc-blocks)**(uint32_t count)<br>Allocate multiple contiguous memory blocks.  |
| void | **[pmm_free_blocks](Files/pmm_8c#function-pmm-free-blocks)**(void * p, uint32_t count)<br>Free multiple contiguous memory blocks.  |
| void | **[pmm_shutdown](Files/pmm_8c#function-pmm-shutdown)**(void )<br>Shutdown the Physical Memory Manager (PMM).  |
| uint32_t | **[pmm_get_memory_size](Files/pmm_8c#function-pmm-get-memory-size)**(void )<br>Get the total memory size managed by PMM.  |
| uint32_t | **[pmm_get_block_count](Files/pmm_8c#function-pmm-get-block-count)**(void )<br>Get the total number of memory blocks managed by PMM.  |
| uint32_t | **[pmm_get_used_block_count](Files/pmm_8c#function-pmm-get-used-block-count)**(void )<br>Get the number of used memory blocks.  |
| uint32_t | **[pmm_get_free_block_count](Files/pmm_8c#function-pmm-get-free-block-count)**(void )<br>Get the number of free memory blocks.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t * | **[pmm_bitmap](Files/pmm_8c#variable-pmm-bitmap)** <br>Physical Memory Manager (PMM) variables.  |
| uint32_t | **[pmm_bitmap_size](Files/pmm_8c#variable-pmm-bitmap-size)**  |
| uint32_t | **[pmm_memory_size](Files/pmm_8c#variable-pmm-memory-size)**  |
| uint32_t | **[pmm_used_blocks](Files/pmm_8c#variable-pmm-used-blocks)**  |
| uint32_t | **[pmm_max_blocks](Files/pmm_8c#variable-pmm-max-blocks)**  |


## Functions Documentation

### function bitmap_set

```cpp
static void bitmap_set(
    const uint32_t bit
)
```


### function bitmap_unset

```cpp
static void bitmap_unset(
    const uint32_t bit
)
```


### function bitmap_test

```cpp
static int bitmap_test(
    const uint32_t bit
)
```


### function bitmap_first_free

```cpp
static int bitmap_first_free(
    void 
)
```


### function bitmap_first_free_s

```cpp
static int bitmap_first_free_s(
    const uint32_t size
)
```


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


### function pmm_shutdown

```cpp
void pmm_shutdown(
    void 
)
```

Shutdown the Physical Memory Manager (PMM). 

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


## Attributes Documentation

### variable pmm_bitmap

```cpp
static uint32_t * pmm_bitmap = 0;
```

Physical Memory Manager (PMM) variables. 

### variable pmm_bitmap_size

```cpp
static uint32_t pmm_bitmap_size = 0;
```


### variable pmm_memory_size

```cpp
static uint32_t pmm_memory_size = 0;
```


### variable pmm_used_blocks

```cpp
static uint32_t pmm_used_blocks = 0;
```


### variable pmm_max_blocks

```cpp
static uint32_t pmm_max_blocks = 0;
```



## Source code

```cpp
#include "pmm.h"
#include "alloc_track.h"
#include "lib/string.h"
#include "include/addr.h"
#include "arch/i686/arch.h"
#include "lib/log.h"
#include "ui/console.h"

static uint32_t* pmm_bitmap = 0;
static uint32_t pmm_bitmap_size = 0;
static uint32_t pmm_memory_size = 0;
static uint32_t pmm_used_blocks = 0;
static uint32_t pmm_max_blocks = 0;

static void bitmap_set(const uint32_t bit)
{
    pmm_bitmap[bit / 32] |= (1 << (bit % 32));
}

static void bitmap_unset(const uint32_t bit)
{
    pmm_bitmap[bit / 32] &= ~(1 << (bit % 32));
}

static int bitmap_test(const uint32_t bit)
{
    return (pmm_bitmap[bit / 32] & (1U << (bit % 32))) != 0;
}

static int bitmap_first_free(void)
{
    for (uint32_t i = 0; i < pmm_max_blocks / 32; i++)
    {
        if (pmm_bitmap[i] != UINT32_INVALID)
        {
            for (int j = 0; j < 32; j++)
            {
                const uint32_t bit = 1U << j;
                if (!(pmm_bitmap[i] & bit))
                {
                    return (int)(i * 32 + j);
                }
            }
        }
    }
    return -1;
}

static int bitmap_first_free_s(const uint32_t size)
{
    if (size == 0) { return -1; }
    if (size == 1) { return bitmap_first_free(); }

    for (uint32_t i = 0; i < pmm_max_blocks / 32; i++)
    {
        if (pmm_bitmap[i] != UINT32_INVALID)
        {
            for (int j = 0; j < 32; j++)
            {
                const int bit = 1 << j;
                if (!(pmm_bitmap[i] & bit))
                {
                    const uint32_t start = i * 32 + j;
                    uint32_t free = 0;
                    for (uint32_t k = 0; k < size; k++)
                    {
                        if (!bitmap_test(start + k)){ free++; }
                        if (free == size) { return (int)start; }
                    }
                }
            }
        }
    }
    return -1;
}

void pmm_init(const uint32_t mem_size, const uint32_t bitmap_addr)
{
    pmm_memory_size = mem_size;
    pmm_bitmap = PTR_FROM_U32_TYPED_STRICT(uint32_t, bitmap_addr);
    pmm_max_blocks = mem_size / PMM_BLOCK_SIZE;
    pmm_bitmap_size = pmm_max_blocks / PMM_BLOCKS_PER_BYTE;
    pmm_used_blocks = pmm_max_blocks;
    memset(pmm_bitmap, 0xFF, pmm_bitmap_size);
}

void pmm_init_region(const uint32_t base, const uint32_t size)
{
    int align = (int)base / PMM_BLOCK_SIZE;
    int blocks = (int)size / PMM_BLOCK_SIZE;

    for (; blocks > 0; blocks--)
    {
        bitmap_unset(align++);
        pmm_used_blocks--;
    }
    bitmap_set(0);  // nullptr protection
}

void pmm_deinit_region(const uint32_t base, const uint32_t size)
{
    int align = (int)base / PMM_BLOCK_SIZE;
    int blocks = (int)size / PMM_BLOCK_SIZE;

    for (; blocks > 0; blocks--)
    {
        bitmap_set(align++);
        pmm_used_blocks++;
    }
}

void* pmm_alloc_block(void)
{
    void* result = 0;
    CRITICAL_SECTION
    {
        if (pmm_get_free_block_count() == 0) { result = 0; break; }

        const int frame = bitmap_first_free();
        if (frame == -1) { result = 0; break; }

        bitmap_set(frame);
        pmm_used_blocks++;

        const uint32_t addr = (uint32_t)(frame * PMM_BLOCK_SIZE);
        result = PTR_FROM_U32(addr);
    }

    if (result)
    {
        TRACK_ADD(result, PMM_BLOCK_SIZE, ALLOC_SRC_PMM_BLOCK);
    }
    return result;
}

void pmm_free_block(void* p)
{
    CRITICAL_SECTION
    {
        const uint32_t addr = PTR_TO_U32(p);
        const uint32_t frame_u = addr / PMM_BLOCK_SIZE;
        if (frame_u >= pmm_get_block_count())
        {
            log_error_fmt("Attempted to free invalid block at address 0x%x (frame %u out of range)", addr, frame_u);
            break;
        }
        const int frame = (int)frame_u;
        bitmap_unset(frame);
        pmm_used_blocks--;
        TRACK_REMOVE(p, ALLOC_SRC_PMM_BLOCK);
    }
}

void* pmm_alloc_blocks(const uint32_t count)
{
    void* result = 0;
    CRITICAL_SECTION
    {
        if (pmm_get_free_block_count() < count) { result = 0; break; }

        const int frame = bitmap_first_free_s(count);
        if (frame == -1) { result = 0; break; }

        for (uint32_t i = 0; i < count; i++)
        {
            bitmap_set(frame + i);
        }
        pmm_used_blocks += count;

        const uint32_t addr = (uint32_t)(frame * PMM_BLOCK_SIZE);
        result = PTR_FROM_U32(addr);
    }

    if (result)
    {
        TRACK_ADD(result, count * PMM_BLOCK_SIZE, ALLOC_SRC_PMM_BLOCKS);
    }

    return result;
}

void pmm_free_blocks(void* p, const uint32_t count)
{
    CRITICAL_SECTION
    {
        const uint32_t addr = PTR_TO_U32(p);
        const uint32_t frame_u = addr / PMM_BLOCK_SIZE;
        const int frame = (int)frame_u;
        for (uint32_t i = 0; i < count; i++)
        {
            bitmap_unset(frame + i);
        }
        pmm_used_blocks -= count;
    }
}

void pmm_shutdown(void)
{
    log_info("Shutting down Physical Memory Manager");
    pmm_bitmap = 0;
    pmm_bitmap_size = 0;
    pmm_memory_size = 0;
    pmm_used_blocks = 0;
    pmm_max_blocks = 0;
    char msg[64];
    snprintf(msg, sizeof(msg), "%s: pmm driver shutdown complete\n", __FUNCTION__);
    console_write(msg);
}

uint32_t pmm_get_memory_size(void) { return pmm_memory_size; }
uint32_t pmm_get_block_count(void) { return pmm_max_blocks; }
uint32_t pmm_get_used_block_count(void) { return pmm_used_blocks; }
uint32_t pmm_get_free_block_count(void) { return pmm_max_blocks - pmm_used_blocks; }
```


-------------------------------

Updated on 2026-10-22 at 18:46:15 +0000
