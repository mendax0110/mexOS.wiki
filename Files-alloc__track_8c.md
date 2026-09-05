---
title: kernel/mm/alloc_track.c

---

# kernel/mm/alloc_track.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[alloc_record_t](Classes-structalloc__record__t)** <br>Allocation record structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[alloc_track_add](Files-alloc__track_8c#function-alloc-track-add)**(void * ptr, size_t size, [alloc_src_t](Files-alloc__track_8h#enum-alloc-src-t) src, const char * file, int line)<br>Allocation tracker add.  |
| void | **[alloc_track_remove](Files-alloc__track_8c#function-alloc-track-remove)**(void * ptr, [alloc_src_t](Files-alloc__track_8h#enum-alloc-src-t) src, const char * file, int line)<br>Allocation tracker remove.  |
| void | **[alloc_track_dump](Files-alloc__track_8c#function-alloc-track-dump)**(void )<br>Dump the allocation tracker information.  |
| void | **[alloc_track_foreach](Files-alloc__track_8c#function-alloc-track-foreach)**([alloc_dump_callback_t](Files-alloc__track_8h#typedef-alloc-dump-callback-t) callback)<br>Iterate over all tracked allocations and invoke the provided callback.  |
| uint32_t | **[alloc_track_live_count](Files-alloc__track_8c#function-alloc-track-live-count)**(void )<br>Get the count of live allocations.  |
| uint32_t | **[alloc_track_live_bytes](Files-alloc__track_8c#function-alloc-track-live-bytes)**(void )<br>Get the total size of live allocations.  |
| void | **[alloc_track_init](Files-alloc__track_8c#function-alloc-track-init)**(void )<br>Initialize the allocation tracker.  |
| bool | **[alloc_track_is_initialized](Files-alloc__track_8c#function-alloc-track-is-initialized)**(void )<br>Check if the allocation tracker is initialized.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [alloc_record_t](Classes-structalloc__record__t)[ALLOC_TRACK_MAX] | **[records](Files-alloc__track_8c#variable-records)**  |
| uint32_t | **[record_count](Files-alloc__track_8c#variable-record-count)**  |
| [spinlock_t](Classes-structspinlock__t) | **[alloc_lock](Files-alloc__track_8c#variable-alloc-lock)**  |
| bool | **[alloc_track_initialized](Files-alloc__track_8c#variable-alloc-track-initialized)**  |


## Functions Documentation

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

### function alloc_track_foreach

```cpp
void alloc_track_foreach(
    alloc_dump_callback_t callback
)
```

Iterate over all tracked allocations and invoke the provided callback. 

**Parameters**: 

  * **callback** Function to call for each allocation record 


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

### function alloc_track_init

```cpp
void alloc_track_init(
    void 
)
```

Initialize the allocation tracker. 

### function alloc_track_is_initialized

```cpp
bool alloc_track_is_initialized(
    void 
)
```

Check if the allocation tracker is initialized. 

**Return**: true if initialized, false otherwise 


## Attributes Documentation

### variable records

```cpp
static alloc_record_t[ALLOC_TRACK_MAX] records;
```


### variable record_count

```cpp
static uint32_t record_count = 0;
```


### variable alloc_lock

```cpp
static spinlock_t alloc_lock = SPINLOCK_INIT;
```


### variable alloc_track_initialized

```cpp
static bool alloc_track_initialized = false;
```



## Source code

```cpp
#include "alloc_track.h"
#include "include/assert.h"
#include "core/rollback.h"
#include "lib/log.h"
#include "ui/console.h"
#include "sync/spinlock.h"
#include "lib/string.h"

typedef struct
{
    void* ptr;
    size_t size;
    alloc_src_t src;
    const char* file;
    int line;
    bool in_use;
} alloc_record_t;

static alloc_record_t records[ALLOC_TRACK_MAX];
static uint32_t record_count = 0;
static spinlock_t alloc_lock = SPINLOCK_INIT;
static bool alloc_track_initialized = false;

void alloc_track_add(void* ptr, const size_t size, const alloc_src_t src, const char* file, const int line)
{
    ASSERT(ptr != NULL);
    if (!alloc_track_is_initialized()) { return; }

    const uint32_t flags = spinlock_acquire(&alloc_lock);

    TRY_CTX(__FUNCTION__, LAMBDA(void, (void), {
            spinlock_release(&alloc_lock, flags);
    }))
    {
        for (uint32_t i = 0; i < ALLOC_TRACK_MAX; i++)
        {
            if (!records[i].in_use)
            {
                records[i] = (alloc_record_t)
                {
                    .ptr = ptr,
                    .size = size,
                    .src = src,
                    .file = file,
                    .line = line,
                    .in_use = true
                };
                if (i >= record_count)
                {
                    record_count = i + 1;
                }
                spinlock_release(&alloc_lock, flags);
                return;
            }
        }

        spinlock_release(&alloc_lock, flags);
        log_error_fmt("Allocation tracker is full, cannot track allocation at %s:%d", file, line);
    }
}

void alloc_track_remove(void* ptr, const alloc_src_t src, const char* file, const int line)
{
    ASSERT(ptr != NULL);
    if (!alloc_track_is_initialized()) { return; }

    const uint32_t flags = spinlock_acquire(&alloc_lock);

    TRY_CTX(__FUNCTION__, LAMBDA(void, (void), {
            spinlock_release(&alloc_lock, flags);
    }))
    {
        for (uint32_t i = 0; i < record_count; i++)
        {
            if (records[i].in_use && records[i].ptr == ptr && records[i].src == src)
            {
                records[i].in_use = false;
                spinlock_release(&alloc_lock, flags);
                return;
            }
        }

        spinlock_release(&alloc_lock, flags);
        log_error_fmt("Allocation at %p not found in tracker for removal (src: %d, location: %s:%d)", ptr, src, file, line);
    }
}

void alloc_track_dump(void)
{
    const uint32_t flags = spinlock_acquire(&alloc_lock);

    TRY_CTX(__FUNCTION__, LAMBDA(void, (void), {
            spinlock_release(&alloc_lock, flags);
    }))
    {
        log_info("Allocation Tracker Dump:");
        console_write("Allocation Tracker Dump:\n");

        for (uint32_t i = 0; i < record_count; i++)
        {
            if (records[i].in_use)
            {
                log_info_fmt("  [%d] ptr: %p, size: %zu, src: %d, location: %s:%d",
                    i, records[i].ptr, records[i].size, records[i].src, records[i].file, records[i].line);
                console_write("  [");
                console_write_dec(i);
                console_write("] ptr: ");
                console_write_hex((uint32_t)records[i].ptr);
                console_write(", size: ");
                console_write_dec(records[i].size);
                console_write(", src: ");
                console_write_dec(records[i].src);
                console_write(", location: ");
                console_write(records[i].file);
                console_write(":");
                console_write_dec(records[i].line);
                console_write("\n");
            }
        }
        spinlock_release(&alloc_lock, flags);
    }
}

void alloc_track_foreach(const alloc_dump_callback_t callback)
{
    if (!callback) return;

    for (uint32_t i = 0; i < record_count; i++)
    {
        if (records[i].in_use)
        {
            callback(
                i,
                records[i].ptr,
                records[i].size,
                records[i].src,
                records[i].file,
                records[i].line
            );
        }
    }
}

uint32_t alloc_track_live_count(void)
{
    uint32_t count = 0;
    const uint32_t flags = spinlock_acquire(&alloc_lock);

    TRY_CTX(__FUNCTION__, LAMBDA(void, (void), {
            spinlock_release(&alloc_lock, flags);
    }))
    {
        for (uint32_t i = 0; i < record_count; i++)
        {
            if (records[i].in_use)
            {
                count++;
            }
        }
        spinlock_release(&alloc_lock, flags);
    }

    return count;
}

uint32_t alloc_track_live_bytes(void)
{
    uint32_t total_size = 0;
    const uint32_t flags = spinlock_acquire(&alloc_lock);

    TRY_CTX(__FUNCTION__, LAMBDA(void, (void), {
            spinlock_release(&alloc_lock, flags);
    }))
    {
        for (uint32_t i = 0; i < record_count; i++)
        {
            if (records[i].in_use)
            {
                total_size += records[i].size;
            }
        }
        spinlock_release(&alloc_lock, flags);
    }

    return total_size;
}

void alloc_track_init(void)
{
    const uint32_t flags = spinlock_acquire(&alloc_lock);
    memset(records, 0, sizeof(records));
    record_count = 0;
    alloc_track_initialized = true;
    spinlock_release(&alloc_lock, flags);
}

bool alloc_track_is_initialized(void)
{
    const uint32_t flags = spinlock_acquire(&alloc_lock);
    const bool initialized = alloc_track_initialized;
    spinlock_release(&alloc_lock, flags);
    return initialized;
}
```


-------------------------------

Updated on 2026-09-05 at 08:44:47 +0000
