---
title: kernel/mm/heap.h

---

# kernel/mm/heap.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void * | **[heap_init](Files-heap_8h#function-heap-init)**(uint32_t start, uint32_t size)<br>Initialize the kernel heap.  |
| void * | **[kmalloc](Files-heap_8h#function-kmalloc)**(size_t size)<br>Allocate memory from the kernel heap.  |
| void * | **[kmalloc_aligned](Files-heap_8h#function-kmalloc-aligned)**(size_t size, size_t align)<br>Allocate aligned memory from the kernel heap.  |
| void | **[kfree](Files-heap_8h#function-kfree)**(void * ptr)<br>Free memory allocated from the kernel heap.  |
| void | **[kfree_aligned](Files-heap_8h#function-kfree-aligned)**(void * ptr)<br>Free aligned memory allocated from the kernel heap.  |
| size_t | **[heap_get_used](Files-heap_8h#function-heap-get-used)**(void )<br>Get the total size of the kernel heap.  |
| size_t | **[heap_get_free](Files-heap_8h#function-heap-get-free)**(void )<br>Get the free size of the kernel heap.  |
| void | **[heap_get_fragmentation](Files-heap_8h#function-heap-get-fragmentation)**(uint32_t * free_blocks, uint32_t * largest_free)<br>Get fragmentation info of the kernel heap.  |
| void | **[heap_defragment](Files-heap_8h#function-heap-defragment)**(void )<br>Defragment the kernel heap.  |
| void | **[heap_shutdown](Files-heap_8h#function-heap-shutdown)**(void )<br>Shutdown the kernel heap and free all resources.  |


## Functions Documentation

### function heap_init

```cpp
void * heap_init(
    uint32_t start,
    uint32_t size
)
```

Initialize the kernel heap. 

**Parameters**: 

  * **start** The start address of the heap 
  * **size** The size of the heap in bytes 


**Return**: Pointer to the start of the heap 

### function kmalloc

```cpp
void * kmalloc(
    size_t size
)
```

Allocate memory from the kernel heap. 

**Parameters**: 

  * **size** The size of memory to allocate in bytes 


**Return**: Pointer to the allocated memory, or NULL on failure 

### function kmalloc_aligned

```cpp
void * kmalloc_aligned(
    size_t size,
    size_t align
)
```

Allocate aligned memory from the kernel heap. 

**Parameters**: 

  * **size** The size of memory to allocate in bytes 
  * **align** The alignment in bytes 


**Return**: Pointer to the allocated memory, or NULL on failure 

### function kfree

```cpp
void kfree(
    void * ptr
)
```

Free memory allocated from the kernel heap. 

**Parameters**: 

  * **ptr** Pointer to the memory to free 


### function kfree_aligned

```cpp
void kfree_aligned(
    void * ptr
)
```

Free aligned memory allocated from the kernel heap. 

**Parameters**: 

  * **ptr** Pointer to the memory to free 


### function heap_get_used

```cpp
size_t heap_get_used(
    void 
)
```

Get the total size of the kernel heap. 

**Return**: The total size of the heap in bytes 

### function heap_get_free

```cpp
size_t heap_get_free(
    void 
)
```

Get the free size of the kernel heap. 

**Return**: The free size of the heap in bytes 

### function heap_get_fragmentation

```cpp
void heap_get_fragmentation(
    uint32_t * free_blocks,
    uint32_t * largest_free
)
```

Get fragmentation info of the kernel heap. 

**Parameters**: 

  * **free_blocks** Pointer to store the number of free blocks 
  * **largest_free** Pointer to store the size of the largest free block 


### function heap_defragment

```cpp
void heap_defragment(
    void 
)
```

Defragment the kernel heap. 

### function heap_shutdown

```cpp
void heap_shutdown(
    void 
)
```

Shutdown the kernel heap and free all resources. 



## Source code

```cpp
#ifndef KERNEL_HEAP_H
#define KERNEL_HEAP_H

#include "../../shared/types.h"

void* heap_init(uint32_t start, uint32_t size);

void* kmalloc(size_t size);

void* kmalloc_aligned(size_t size, size_t align);

void kfree(void* ptr);

void kfree_aligned(void* ptr);

size_t heap_get_used(void);

size_t heap_get_free(void);

void heap_get_fragmentation(uint32_t* free_blocks, uint32_t* largest_free);

void heap_defragment(void);

void heap_shutdown(void);

#endif
```


-------------------------------

Updated on 2026-10-19 at 18:09:13 +0000
