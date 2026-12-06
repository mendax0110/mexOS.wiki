---
title: kernel/diag/ptr_track.c

---

# kernel/diag/ptr_track.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[ptr_track_register](Files/ptr__track_8c#function-ptr-track-register)**(void * ptr, const char * name, const char * file, int line, bool in_use)<br>Method to register a pointer for tracking.  |
| bool | **[ptr_track_unregister](Files/ptr__track_8c#function-ptr-track-unregister)**(void * ptr)<br>Method to unregister a tracked ptr.  |
| const [tracked_ptr_entry_t](Classes/structtracked__ptr__entry__t) * | **[ptr_track_lookup](Files/ptr__track_8c#function-ptr-track-lookup)**(void * ptr)<br>Lookup method for tracked pointers.  |
| void | **[ptr_track_dump](Files/ptr__track_8c#function-ptr-track-dump)**(void )<br>Method to dump tracked data.  |
| const char * | **[ptr_track_location](Files/ptr__track_8c#function-ptr-track-location)**(void * ptr)<br>Method to track the location of a pointer.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [tracked_ptr_entry_t](Classes/structtracked__ptr__entry__t)[MAX_TRACKED_PTRS] | **[g_tracked_ptrs](Files/ptr__track_8c#variable-g-tracked-ptrs)**  |
| char[128] | **[ptr_location_buf](Files/ptr__track_8c#variable-ptr-location-buf)**  |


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


## Attributes Documentation

### variable g_tracked_ptrs

```cpp
static tracked_ptr_entry_t[MAX_TRACKED_PTRS] g_tracked_ptrs;
```


### variable ptr_location_buf

```cpp
static char[128] ptr_location_buf;
```



## Source code

```cpp
#include "diag/ptr_track.h"
#include "include/assert.h"
#include "lib/log.h"
#include "lib/string.h"

static tracked_ptr_entry_t g_tracked_ptrs[MAX_TRACKED_PTRS];
static char ptr_location_buf[128];

void ptr_track_register(void* ptr, const char* name, const char* file, const int line, const bool in_use)
{
    for (int i = 0; i < MAX_TRACKED_PTRS; i++)
    {
        if (!g_tracked_ptrs[i].in_use)
        {
            g_tracked_ptrs[i] = (tracked_ptr_entry_t)
            {
                .ptr = ptr,
                .name = name,
                .file = file,
                .line = line,
                .in_use = in_use,
            };
            return;
        }
    }
    PANIC_FMT("tracked_ptr table full! Cannot register pointer %p (%s) at %s:%d", ptr, name, file, line);
}

bool ptr_track_unregister(void* ptr)
{
    if (!ptr)
    {
        return false;
    }

    for (int i = 0; i < MAX_TRACKED_PTRS; i++)
    {
        if (g_tracked_ptrs[i].in_use && g_tracked_ptrs[i].ptr == ptr)
        {
            g_tracked_ptrs[i].in_use = false;
            return true;
        }
    }

    return false;
}

const tracked_ptr_entry_t* ptr_track_lookup(void* ptr)
{
    if (!ptr)
    {
        return NULL;
    }

    for (int i = 0; i < MAX_TRACKED_PTRS; i++)
    {
        if (g_tracked_ptrs[i].in_use && g_tracked_ptrs[i].ptr == ptr)
        {
            return &g_tracked_ptrs[i];
        }
    }

    return NULL;
}

void ptr_track_dump(void)
{
    for (int i = 0; i < MAX_TRACKED_PTRS; i++)
    {
        if (g_tracked_ptrs[i].in_use)
        {
            log_info_fmt("Tracked pointer: %p, name: %s, file: %s, line: %d",
                g_tracked_ptrs[i].ptr, g_tracked_ptrs[i].name, g_tracked_ptrs[i].file, g_tracked_ptrs[i].line);
        }
    }
}

const char* ptr_track_location(void* ptr)
{
    const tracked_ptr_entry_t* tracked = ptr_track_lookup(ptr);
    if (tracked)
    {
        snprintf(ptr_location_buf, sizeof(ptr_location_buf), "%s:%d in %s",
                 tracked->file, tracked->line, tracked->name);
    }
    else
    {
        snprintf(ptr_location_buf, sizeof(ptr_location_buf), "unknown location");
    }

    return ptr_location_buf;
}
```


-------------------------------

Updated on 2026-12-06 at 13:28:10 +0000
