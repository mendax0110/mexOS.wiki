---
title: kernel/core/rollback.h

---

# kernel/core/rollback.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[fault_ctx_t](Classes-structfault__ctx__t)** <br>Struct to represent fault context.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[fault_push](Files-rollback_8h#function-fault-push)**([fault_ctx_t](Classes-structfault__ctx__t) * ctx)<br>Push a fault.  |
| void | **[fault_pop](Files-rollback_8h#function-fault-pop)**(void )<br>Pop a fault.  |
| void | **[rollback_current](Files-rollback_8h#function-rollback-current)**(void )<br>Rollback current state.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [fault_ctx_t](Classes-structfault__ctx__t) * | **[g_fault_ctx](Files-rollback_8h#variable-g-fault-ctx)** <br>Global var for fault context.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[TRY_CTX](Files-rollback_8h#define-try-ctx)**(name_, rollback_) <br>Helper macro to try context.  |
|  | **[ROLLBACK](Files-rollback_8h#define-rollback)**() <br>Helper macro to rollback current context.  |
|  | **[THROW](Files-rollback_8h#define-throw)**() <br>Helper macro to throw a fault.  |


## Functions Documentation

### function fault_push

```cpp
void fault_push(
    fault_ctx_t * ctx
)
```

Push a fault. 

**Parameters**: 

  * **ctx** The context 


### function fault_pop

```cpp
void fault_pop(
    void 
)
```

Pop a fault. 

### function rollback_current

```cpp
void rollback_current(
    void 
)
```

Rollback current state. 


## Attributes Documentation

### variable g_fault_ctx

```cpp
fault_ctx_t * g_fault_ctx;
```

Global var for fault context. 


## Macros Documentation

### define TRY_CTX

```cpp
#define TRY_CTX(
    name_,
    rollback_
)
    for (fault_ctx_t _ctx = {                                           \
            (name_),                                                    \
            ROLLBACK_WRAP(rollback_),                                   \
            __FILENAME__,                                               \
            __LINE__,                                                   \
            false,                                                      \
            NULL                                                        \
        },                                                              \
        *_once = (fault_push(&_ctx), (fault_ctx_t*)1);                  \
        _once;                                                          \
        fault_pop(), _once = NULL)
```

Helper macro to try context. 

**Parameters**: 

  * **name_** The name of the context 
  * **rollback_** The rollback function 


### define ROLLBACK

```cpp
#define ROLLBACK(
    
)
rollback_current()
```

Helper macro to rollback current context. 

### define THROW

```cpp
#define THROW(
    
)
    do                                                                  \
    {                                                                   \
        ROLLBACK();                                                     \
        if (g_fault_ctx)                                                \
        {                                                               \
            PANIC_FMT("fault thrown in %s (%s:%d)",                     \
                g_fault_ctx->name,                                      \
                g_fault_ctx->file,                                      \
                g_fault_ctx->line);                                     \
        }                                                               \
        else                                                            \
        {                                                               \
            PANIC_FMT("fault thrown outside of any context");           \
        }                                                               \
    }                                                                   \
    while (0)
```

Helper macro to throw a fault. 

## Source code

```cpp
#ifndef KERNEL_ROLLBACK_H
#define KERNEL_ROLLBACK_H

#include "include/assert.h"
#include "include/source_location.h"
#include "../../shared/types.h"
#include "lib/log.h"

#if defined(__clang__)
    #define LAMBDA(ret, args, body) (^ret args body)
    typedef void (^rollback_fn_t)(void);
    #define ROLLBACK_WRAP(fn) ((rollback_fn_t)(fn))
#elif defined(__GNUC__)
    #define LAMBDA(ret, args, body)         \
            __extension__                   \
            ({                              \
                auto ret _fn_ args body     \
                _fn_;                       \
            })

    typedef void (*rollback_fn_t)(void);

    #define ROLLBACK_WRAP(fn) ((rollback_fn_t)(fn))
#endif

typedef struct fault_ctx
{
    const char* name;
    rollback_fn_t rollback;
    const char* file;
    int line;
    bool rolled_back;
    struct fault_ctx* prev;
} fault_ctx_t;

extern fault_ctx_t* g_fault_ctx;

void fault_push(fault_ctx_t* ctx);

void fault_pop(void);

void rollback_current(void);

#define TRY_CTX(name_, rollback_)                                       \
    for (fault_ctx_t _ctx = {                                           \
            (name_),                                                    \
            ROLLBACK_WRAP(rollback_),                                   \
            __FILENAME__,                                               \
            __LINE__,                                                   \
            false,                                                      \
            NULL                                                        \
        },                                                              \
        *_once = (fault_push(&_ctx), (fault_ctx_t*)1);                  \
        _once;                                                          \
        fault_pop(), _once = NULL)

#define ROLLBACK() rollback_current()

#define THROW()                                                         \
    do                                                                  \
    {                                                                   \
        ROLLBACK();                                                     \
        if (g_fault_ctx)                                                \
        {                                                               \
            PANIC_FMT("fault thrown in %s (%s:%d)",                     \
                g_fault_ctx->name,                                      \
                g_fault_ctx->file,                                      \
                g_fault_ctx->line);                                     \
        }                                                               \
        else                                                            \
        {                                                               \
            PANIC_FMT("fault thrown outside of any context");           \
        }                                                               \
    }                                                                   \
    while (0)

#endif // KERNEL_ROLLBACK_H
```


-------------------------------

Updated on 2026-08-31 at 17:57:29 +0000
