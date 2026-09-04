---
title: kernel/mm/alloc_track.h

---

# kernel/mm/alloc_track.h



## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[alloc_src_t](Files-alloc__track_8h#enum-alloc-src-t)** { ALLOC_SRC_KMALLOC, ALLOC_SRC_PMM_BLOCK, ALLOC_SRC_PMM_BLOCKS, ALLOC_SRC_VMM_PAGE, ALLOC_SRC_THREAD_CONTEXT}<br>Allocation source types.  |
| typedef void(*)(uint32_t index, void *ptr, size_t size, alloc_src_t src, const char *file, int line) | **[alloc_dump_callback_t](Files-alloc__track_8h#typedef-alloc-dump-callback-t)** <br>Callback type for dumping allocation records.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[alloc_track_foreach](Files-alloc__track_8h#function-alloc-track-foreach)**([alloc_dump_callback_t](Files-alloc__track_8h#typedef-alloc-dump-callback-t) callback)<br>Iterate over all tracked allocations and invoke the provided callback.  |
| void | **[alloc_track_add](Files-alloc__track_8h#function-alloc-track-add)**(void * ptr, size_t size, [alloc_src_t](Files-alloc__track_8h#enum-alloc-src-t) src, const char * file, int line)<br>Allocation tracker add.  |
| void | **[alloc_track_remove](Files-alloc__track_8h#function-alloc-track-remove)**(void * ptr, [alloc_src_t](Files-alloc__track_8h#enum-alloc-src-t) src, const char * file, int line)<br>Allocation tracker remove.  |
| void | **[alloc_track_dump](Files-alloc__track_8h#function-alloc-track-dump)**(void )<br>Dump the allocation tracker information.  |
| uint32_t | **[alloc_track_live_count](Files-alloc__track_8h#function-alloc-track-live-count)**(void )<br>Get the count of live allocations.  |
| uint32_t | **[alloc_track_live_bytes](Files-alloc__track_8h#function-alloc-track-live-bytes)**(void )<br>Get the total size of live allocations.  |
| bool | **[alloc_track_is_initialized](Files-alloc__track_8h#function-alloc-track-is-initialized)**(void )<br>Check if the allocation tracker is initialized.  |
| void | **[alloc_track_init](Files-alloc__track_8h#function-alloc-track-init)**(void )<br>Initialize the allocation tracker.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[ALLOC_TRACK_MAX](Files-alloc__track_8h#define-alloc-track-max)**  |
|  | **[TRACK_ADD](Files-alloc__track_8h#define-track-add)**(ptr, size, src) <br>Macro to add an allocation to the tracker.  |
|  | **[TRACK_REMOVE](Files-alloc__track_8h#define-track-remove)**(ptr, src) <br>Macro to remove an allocation from the tracker.  |

## Types Documentation

### enum alloc_src_t

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| ALLOC_SRC_KMALLOC | |   |
| ALLOC_SRC_PMM_BLOCK | |   |
| ALLOC_SRC_PMM_BLOCKS | |   |
| ALLOC_SRC_VMM_PAGE | |   |
| ALLOC_SRC_THREAD_CONTEXT | |   |



Allocation source types. 

### typedef alloc_dump_callback_t

```cpp
typedef void(* alloc_dump_callback_t) (uint32_t index, void *ptr, size_t size, alloc_src_t src, const char *file, int line);
```

Callback type for dumping allocation records. 

**Parameters**: 

  * **index** Index of the allocation record 
  * **ptr** Pointer to the allocated memory 
  * **size** Size of the allocated memory 
  * **src** Source of the allocation 
  * **file** File name where the allocation occurred 
  * **line** Line number where the allocation occurred 



## Functions Documentation

### function alloc_track_foreach

```cpp
void alloc_track_foreach(
    alloc_dump_callback_t callback
)
```

Iterate over all tracked allocations and invoke the provided callback. 

**Parameters**: 

  * **callback** Function to call for each allocation record 


### function alloc_track_add

```cpp
void alloc_track_add(
    void * ptr,
    size_t size,
    alloc_src_t src,
    const char * file,
    int line
)
```

Allocation tracker add. 

**Parameters**: 

  * **ptr** Pointer to the allocated memory 
  * **size** Size of the allocated memory 
  * **src** Source of the allocation 
  * **file** File name where the allocation occurred 
  * **line** Line number where the allocation occurred 


### function alloc_track_remove

```cpp
void alloc_track_remove(
    void * ptr,
    alloc_src_t src,
    const char * file,
    int line
)
```

Allocation tracker remove. 

**Parameters**: 

  * **ptr** Pointer to the allocated memory 
  * **src** Source of the allocation 
  * **file** File name where the allocation occurred 
  * **line** Line number where the allocation occurred 


### function alloc_track_dump

```cpp
void alloc_track_dump(
    void 
)
```

Dump the allocation tracker information. 

### function alloc_track_live_count

```cpp
uint32_t alloc_track_live_count(
    void 
)
```

Get the count of live allocations. 

**Return**: Count of live allocations 

### function alloc_track_live_bytes

```cpp
uint32_t alloc_track_live_bytes(
    void 
)
```

Get the total size of live allocations. 

**Return**: Total size of live allocations in bytes 

### function alloc_track_is_initialized

```cpp
bool alloc_track_is_initialized(
    void 
)
```

Check if the allocation tracker is initialized. 

**Return**: true if initialized, false otherwise 

### function alloc_track_init

```cpp
void alloc_track_init(
    void 
)
```

Initialize the allocation tracker. 



## Macros Documentation

### define ALLOC_TRACK_MAX

```cpp
#define ALLOC_TRACK_MAX 4096
```


### define TRACK_ADD

```cpp
#define TRACK_ADD(
    ptr,
    size,
    src
)
alloc_track_add((ptr), (size), (src), __FILENAME__, __LINE__)
```

Macro to add an allocation to the tracker. 

**Parameters**: 

  * **ptr** Pointer to the allocated memory 
  * **size** Size of the allocated memory 
  * **src** Source of the allocation 


### define TRACK_REMOVE

```cpp
#define TRACK_REMOVE(
    ptr,
    src
)
alloc_track_remove((ptr), (src), __FILENAME__, __LINE__)
```

Macro to remove an allocation from the tracker. 

**Parameters**: 

  * **ptr** Pointer to the allocated memory 
  * **src** Source of the allocation 


## Source code

```cpp
#ifndef KERNEL_ALLOC_TRACK_H
#define KERNEL_ALLOC_TRACK_H

#include "../../shared/types.h"
#include "include/source_location.h"

#define ALLOC_TRACK_MAX 4096

typedef enum
{
    ALLOC_SRC_KMALLOC,
    ALLOC_SRC_PMM_BLOCK,
    ALLOC_SRC_PMM_BLOCKS,
    ALLOC_SRC_VMM_PAGE,
    ALLOC_SRC_THREAD_CONTEXT
} alloc_src_t;

typedef void (*alloc_dump_callback_t)(
    uint32_t index,
    void* ptr,
    size_t size,
    alloc_src_t src,
    const char* file,
    int line
);

void alloc_track_foreach(alloc_dump_callback_t callback);

void alloc_track_add(void* ptr, size_t size, alloc_src_t src, const char* file, int line);

void alloc_track_remove(void* ptr, alloc_src_t src, const char* file, int line);

void alloc_track_dump(void);

uint32_t alloc_track_live_count(void);

uint32_t alloc_track_live_bytes(void);

bool alloc_track_is_initialized(void);

void alloc_track_init(void);

#define TRACK_ADD(ptr, size, src) \
    alloc_track_add((ptr), (size), (src), __FILENAME__, __LINE__)

#define TRACK_REMOVE(ptr, src) \
    alloc_track_remove((ptr), (src), __FILENAME__, __LINE__)

#endif // KERNEL_ALLOC_TRACK_H
```


-------------------------------

Updated on 2026-09-04 at 19:21:46 +0000
