---
title: kernel/drivers/thread/thread.c

---

# kernel/drivers/thread/thread.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[thread_init](Files/thread_8c#function-thread-init)**(void )<br>Initializes the thread handler.  |
| const char * | **[thread_state_to_string](Files/thread_8c#function-thread-state-to-string)**(enum [thread_state](Files/thread_8h#enum-thread-state) state)<br>Describes the state of a thread as a string.  |
| enum [thread_state](Files/thread_8h#enum-thread-state) | **[thread_get_state](Files/thread_8c#function-thread-get-state)**(void * thread)<br>Getter for the actual state of the given thread.  |
| void * | **[thread_create](Files/thread_8c#function-thread-create)**(void(*)(void) entry, bool kernel_mode)<br>Creates a new thread with the given entry point and mode.  |
| bool | **[thread_destroy](Files/thread_8c#function-thread-destroy)**(void * thread)<br>Destroys a given thread.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) | **[thread_count](Files/thread_8c#variable-thread-count)**  |
| const uint32_t | **[max_thread_count](Files/thread_8c#variable-max-thread-count)**  |
| [thread_context_t](Classes/structthread__context__t) *[THREAD_MAX_COUNT] | **[threads](Files/thread_8c#variable-threads)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[X](Files/thread_8c#define-x)**(state_enum, state_str)  |


## Functions Documentation

### function thread_init

```cpp
void thread_init(
    void 
)
```

Initializes the thread handler. 

### function thread_state_to_string

```cpp
const char * thread_state_to_string(
    enum thread_state state
)
```

Describes the state of a thread as a string. 

**Parameters**: 

  * **state** The state enum to describe 


**Return**: A string describing the thread state 

### function thread_get_state

```cpp
enum thread_state thread_get_state(
    void * thread
)
```

Getter for the actual state of the given thread. 

**Parameters**: 

  * **thread** The thread to check 


**Return**: The enum representing the state of the thread 

### function thread_create

```cpp
void * thread_create(
    void(*)(void) entry,
    bool kernel_mode
)
```

Creates a new thread with the given entry point and mode. 

**Parameters**: 

  * **entry** The entry point for the created thread 
  * **kernel_mode** The mode of the thread 


**Return**: A void ptr 

### function thread_destroy

```cpp
bool thread_destroy(
    void * thread
)
```

Destroys a given thread. 

**Parameters**: 

  * **thread** The thread to destroy 


**Return**: True if destroyed successfully, false otherwise 


## Attributes Documentation

### variable thread_count

```cpp
static atomic_uint16_t thread_count = 0;
```


### variable max_thread_count

```cpp
static const uint32_t max_thread_count = THREAD_MAX_COUNT;
```


### variable threads

```cpp
static thread_context_t *[THREAD_MAX_COUNT] threads = {0};
```



## Macros Documentation

### define X

```cpp
#define X(
    state_enum,
    state_str
)
case state_enum: return state_str;
```


## Source code

```cpp
#include "thread.h"
#include "atomic.h"
#include "lib/string.h"
#include "mm/heap.h"
#include "mm/alloc_track.h"
#include "include/addr.h"
#include "core/rollback.h"

static atomic_uint16_t thread_count = 0;
static const uint32_t  max_thread_count = THREAD_MAX_COUNT;
static thread_context_t* threads[THREAD_MAX_COUNT] = {0};

void thread_init(void)
{
    TRY_CTX(__FUNCTION__, NULL)
    {
        atomic_init(&thread_count, 0);
        memset(threads, 0, sizeof(threads));
    }
}

const char* thread_state_to_string(const enum thread_state state)
{
    switch (state)
    {
#define X(state_enum, state_str) case state_enum: return state_str;
        THREAD_STATES
#undef X
        default: return "UNKNOWN";
    }
}

enum thread_state thread_get_state(void* thread)
{
    if (!thread)
    {
        return THREAD_ZOMBIE;
    }

    const thread_context_t* ctx = (thread_context_t*)thread;

    if (ctx->eip == 0 && ctx->esp == 0)
    {
        return THREAD_ZOMBIE;
    }

    return THREAD_READY;
}

void* thread_create(void (*entry)(void), const bool kernel_mode)
{
    UNUSED(kernel_mode, "implement support for user mode");

    if (thread_count >= max_thread_count)
    {
        return NULL;
    }

    if (atomic_load_explicit(&thread_count, memory_order_acquire) >= max_thread_count)
    {
        return NULL;
    }

    thread_context_t* ctx = kmalloc(sizeof(thread_context_t));
    if (!ctx)
    {
        return NULL;
    }

    memset(ctx, 0, sizeof(thread_context_t));

    void* stack = kmalloc(THREAD_STACK_SIZE);
    if (!stack)
    {
        kfree(ctx);
        return NULL;
    }

    ctx->stack_base = stack;
    ctx->eip = FUNC_PTR_TO_U32(entry);
    ctx->esp = PTR_TO_U32(PTR_ARITH(uint8_t, stack, THREAD_STACK_SIZE - 4));
    ctx->ebp = ctx->esp;

    const uint16_t idx = atomic_fetch_add_explicit(&thread_count, 1, memory_order_acq_rel);
    threads[idx] = ctx;

    TRACK_ADD(ctx, sizeof(thread_context_t), ALLOC_SRC_THREAD_CONTEXT);

    return ctx;
}

bool thread_destroy(void* thread)
{
    if (!thread)
    {
        return false;
    }

    thread_context_t* ctx = thread;

    const uint16_t count = atomic_load_explicit(&thread_count, memory_order_acquire);

    for (uint32_t i = 0; i < count; i++)
    {
        if (threads[i] == ctx)
        {
            kfree(ctx->stack_base);
            kfree(ctx);

            threads[i] = threads[thread_count - 1];
            threads[thread_count - 1] = NULL;
            atomic_fetch_sub_explicit(&thread_count, 1, memory_order_acq_rel);

            TRACK_REMOVE(ctx, ALLOC_SRC_THREAD_CONTEXT);

            return true;
        }
    }

    return false;
}
```


-------------------------------

Updated on 2026-12-06 at 13:03:54 +0000
