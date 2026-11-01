---
title: kernel/core/rollback.c

---

# kernel/core/rollback.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[fault_push](Files/rollback_8c#function-fault-push)**([fault_ctx_t](Classes/structfault__ctx__t) * ctx)<br>Push a fault.  |
| void | **[fault_pop](Files/rollback_8c#function-fault-pop)**(void )<br>Pop a fault.  |
| void | **[rollback_current](Files/rollback_8c#function-rollback-current)**(void )<br>Rollback current state.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [fault_ctx_t](Classes/structfault__ctx__t) * | **[g_fault_ctx](Files/rollback_8c#variable-g-fault-ctx)** <br>Global var for fault context.  |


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
fault_ctx_t * g_fault_ctx = NULL;
```

Global var for fault context. 


## Source code

```cpp
#include "core/rollback.h"

fault_ctx_t* g_fault_ctx = NULL;

void fault_push(fault_ctx_t* ctx)
{
    ctx->prev = g_fault_ctx;
    g_fault_ctx = ctx;
}

void fault_pop(void)
{
    if (g_fault_ctx)
    {
        g_fault_ctx = g_fault_ctx->prev;
    }
}

void rollback_current(void)
{
    if (g_fault_ctx && g_fault_ctx->rollback && !g_fault_ctx->rolled_back)
    {
        g_fault_ctx->rolled_back = true;
        g_fault_ctx->rollback();
    }
}
```


-------------------------------

Updated on 2026-11-01 at 19:06:38 +0000
