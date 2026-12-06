---
title: kernel/diag/ptr_track.h

---

# kernel/diag/ptr_track.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[tracked_ptr_entry_t](Classes/structtracked__ptr__entry__t)** <br>Struct to represent a tracked ptr entry.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[ptr_track_register](Files/ptr__track_8h#function-ptr-track-register)**(void * ptr, const char * name, const char * file, int line, bool in_use)<br>Method to register a pointer for tracking.  |
| bool | **[ptr_track_unregister](Files/ptr__track_8h#function-ptr-track-unregister)**(void * ptr)<br>Method to unregister a tracked ptr.  |
| const [tracked_ptr_entry_t](Classes/structtracked__ptr__entry__t) * | **[ptr_track_lookup](Files/ptr__track_8h#function-ptr-track-lookup)**(void * ptr)<br>Lookup method for tracked pointers.  |
| void | **[ptr_track_dump](Files/ptr__track_8h#function-ptr-track-dump)**(void )<br>Method to dump tracked data.  |
| const char * | **[ptr_track_location](Files/ptr__track_8h#function-ptr-track-location)**(void * ptr)<br>Method to track the location of a pointer.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[MAX_TRACKED_PTRS](Files/ptr__track_8h#define-max-tracked-ptrs)**  |
|  | **[TRACK_PTR](Files/ptr__track_8h#define-track-ptr)**(p) <br>Helper macro to track pointer.  |
|  | **[UNTRACK_PTR](Files/ptr__track_8h#define-untrack-ptr)**(p) <br>Helper macro to untrack a pointer.  |
|  | **[POINTER_LOCATION_FROM](Files/ptr__track_8h#define-pointer-location-from)**(p) <br>Helper macro to get the location of a pointer.  |


## Functions Documentation

### function ptr_track_register

```cpp
void ptr_track_register(
    void * ptr,
    const char * name,
    const char * file,
    int line,
    bool in_use
)
```

Method to register a pointer for tracking. 

**Parameters**: 

  * **ptr** The pointer to track 
  * **name** The name 
  * **file** The file 
  * **line** The line number 
  * **in_use** Check if in use or not 


### function ptr_track_unregister

```cpp
bool ptr_track_unregister(
    void * ptr
)
```

Method to unregister a tracked ptr. 

**Parameters**: 

  * **ptr** The pointer to unregister 


**Return**: True if worked, false otherwise 

### function ptr_track_lookup

```cpp
const tracked_ptr_entry_t * ptr_track_lookup(
    void * ptr
)
```

Lookup method for tracked pointers. 

**Parameters**: 

  * **ptr** The pointer to lookup 


**Return**: A pointer to the tracked ptr entry, or NULL if not found 

### function ptr_track_dump

```cpp
void ptr_track_dump(
    void 
)
```

Method to dump tracked data. 

### function ptr_track_location

```cpp
const char * ptr_track_location(
    void * ptr
)
```

Method to track the location of a pointer. 

**Parameters**: 

  * **ptr** The pointer to check 


**Return**: The location 



## Macros Documentation

### define MAX_TRACKED_PTRS

```cpp
#define MAX_TRACKED_PTRS 256
```


### define TRACK_PTR

```cpp
#define TRACK_PTR(
    p
)
ptr_track_register((void*)(p), __func__, __FILENAME__, __LINE__, true)
```

Helper macro to track pointer. 

**Parameters**: 

  * **p** The pointer to track 


### define UNTRACK_PTR

```cpp
#define UNTRACK_PTR(
    p
)
ptr_track_unregister((void*)(p))
```

Helper macro to untrack a pointer. 

**Parameters**: 

  * **p** The pointer to untrack 


### define POINTER_LOCATION_FROM

```cpp
#define POINTER_LOCATION_FROM(
    p
)
ptr_track_location((void*)(p))
```

Helper macro to get the location of a pointer. 

**Parameters**: 

  * **p** The pointer to check 


## Source code

```cpp
#ifndef KERNEL_PTR_TRACK_H
#define KERNEL_PTR_TRACK_H

#include "include/source_location.h"
#include "../../shared/types.h"

#define MAX_TRACKED_PTRS 256

typedef struct
{
    void* ptr;
    const char* name;
    const char* file;
    int line;
    bool in_use;
} tracked_ptr_entry_t;

void ptr_track_register(void* ptr, const char* name, const char* file, int line, bool in_use);

bool ptr_track_unregister(void* ptr);

const tracked_ptr_entry_t* ptr_track_lookup(void* ptr);

void ptr_track_dump(void);

const char* ptr_track_location(void* ptr);

#define TRACK_PTR(p) \
    ptr_track_register((void*)(p), __func__, __FILENAME__, __LINE__, true)

#define UNTRACK_PTR(p) \
    ptr_track_unregister((void*)(p))

#define POINTER_LOCATION_FROM(p) \
    ptr_track_location((void*)(p))

#endif // KERNEL_PTR_TRACK_H
```


-------------------------------

Updated on 2026-12-06 at 13:03:54 +0000
