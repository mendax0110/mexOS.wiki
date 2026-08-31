---
title: kernel/lib/debug_utils.h

---

# kernel/lib/debug_utils.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[trace_entry_t](Classes-structtrace__entry__t)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[debug_utils_init](Files-debug__utils_8h#function-debug-utils-init)**(void )<br>Initialize debug utilities.  |
| void | **[debug_dump_registers](Files-debug__utils_8h#function-debug-dump-registers)**(uint32_t eax, uint32_t ebx, uint32_t ecx, uint32_t edx, uint32_t esi, uint32_t edi, uint32_t ebp, uint32_t esp, uint32_t eip)<br>Dump CPU registers to console.  |
| void | **[debug_dump_memory](Files-debug__utils_8h#function-debug-dump-memory)**(uint32_t * addr, uint32_t count)<br>Dump memory region to console.  |
| void | **[debug_trace](Files-debug__utils_8h#function-debug-trace)**(const char * func_name, const char * message)<br>Add function trace entry.  |
| void | **[debug_print_trace](Files-debug__utils_8h#function-debug-print-trace)**(void )<br>Print function trace buffer.  |
| void | **[debug_clear_trace](Files-debug__utils_8h#function-debug-clear-trace)**(void )<br>Clear trace buffer.  |
| void | **[debug_dump_stack](Files-debug__utils_8h#function-debug-dump-stack)**(uint32_t * stack_ptr, uint32_t count)<br>Dump stack contents.  |
| const char * | **[debug_get_symbol](Files-debug__utils_8h#function-debug-get-symbol)**(uint32_t addr)<br>Getter fot debug symbols.  |
| void | **[__cyg_profile_func_enter](Files-debug__utils_8h#function---cyg-profile-func-enter)**(void * this_fn, void * call_site)<br>Function entry instrumentation for profiling.  |
| void | **[__cyg_profile_func_exit](Files-debug__utils_8h#function---cyg-profile-func-exit)**(void * this_fn, void * call_site)<br>Function exit instrumentation for profiling.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[DEBUG_TRACE_SIZE](Files-debug__utils_8h#define-debug-trace-size)**  |
|  | **[DEBUG_TRACE_MSG_LEN](Files-debug__utils_8h#define-debug-trace-msg-len)**  |
|  | **[DEBUG_BUSY_WAIT_LOG](Files-debug__utils_8h#define-debug-busy-wait-log)**(time) <br>Debug Macro helper to wait for a given time and log it.  |


## Functions Documentation

### function debug_utils_init

```cpp
void debug_utils_init(
    void 
)
```

Initialize debug utilities. 

### function debug_dump_registers

```cpp
void debug_dump_registers(
    uint32_t eax,
    uint32_t ebx,
    uint32_t ecx,
    uint32_t edx,
    uint32_t esi,
    uint32_t edi,
    uint32_t ebp,
    uint32_t esp,
    uint32_t eip
)
```

Dump CPU registers to console. 

**Parameters**: 

  * **eax** EAX register value 
  * **ebx** EBX register value 
  * **ecx** ECX register value 
  * **edx** EDX register value 
  * **esi** ESI register value 
  * **edi** EDI register value 
  * **ebp** EBP register value 
  * **esp** ESP register value 
  * **eip** EIP register value 


### function debug_dump_memory

```cpp
void debug_dump_memory(
    uint32_t * addr,
    uint32_t count
)
```

Dump memory region to console. 

**Parameters**: 

  * **addr** Starting address 
  * **count** Number of uint32_t values to dump 


### function debug_trace

```cpp
void debug_trace(
    const char * func_name,
    const char * message
)
```

Add function trace entry. 

**Parameters**: 

  * **func_name** Function name 
  * **message** Trace message 


### function debug_print_trace

```cpp
void debug_print_trace(
    void 
)
```

Print function trace buffer. 

### function debug_clear_trace

```cpp
void debug_clear_trace(
    void 
)
```

Clear trace buffer. 

### function debug_dump_stack

```cpp
void debug_dump_stack(
    uint32_t * stack_ptr,
    uint32_t count
)
```

Dump stack contents. 

**Parameters**: 

  * **stack_ptr** Stack pointer 
  * **count** Number of stack entries to dump 


### function debug_get_symbol

```cpp
const char * debug_get_symbol(
    uint32_t addr
)
```

Getter fot debug symbols. 

**Parameters**: 

  * **addr** The address 


**Return**: The debug symbols 

### function __cyg_profile_func_enter

```cpp
void __cyg_profile_func_enter(
    void * this_fn,
    void * call_site
)
```

Function entry instrumentation for profiling. 

**Parameters**: 

  * **this_fn** Pointer to the function being entered 
  * **call_site** Pointer to the call site 


### function __cyg_profile_func_exit

```cpp
void __cyg_profile_func_exit(
    void * this_fn,
    void * call_site
)
```

Function exit instrumentation for profiling. 

**Parameters**: 

  * **this_fn** Pointer to the function being exited 
  * **call_site** Pointer to the call site 




## Macros Documentation

### define DEBUG_TRACE_SIZE

```cpp
#define DEBUG_TRACE_SIZE 64
```


### define DEBUG_TRACE_MSG_LEN

```cpp
#define DEBUG_TRACE_MSG_LEN 80
```


### define DEBUG_BUSY_WAIT_LOG

```cpp
#define DEBUG_BUSY_WAIT_LOG(
    time
)
    for (volatile int k = 0; k < time; k++)                                 \
    {                                                                       \
        if (k % 100000 == 0)                                                \
        {                                                                   \
            log_info_fmt("Waiting for %d ticks, current: %d", time, k);     \
        }                                                                   \
    }
```

Debug Macro helper to wait for a given time and log it. 

**Parameters**: 

  * **time** The time to wait for. 


## Source code

```cpp
#ifndef KERNEL_DEBUG_UTILS_H
#define KERNEL_DEBUG_UTILS_H

#include "../../shared/types.h"
#include "../lib/log.h"

#define DEBUG_TRACE_SIZE 64
#define DEBUG_TRACE_MSG_LEN 80

#define DEBUG_BUSY_WAIT_LOG(time)                                           \
    for (volatile int k = 0; k < time; k++)                                 \
    {                                                                       \
        if (k % 100000 == 0)                                                \
        {                                                                   \
            log_info_fmt("Waiting for %d ticks, current: %d", time, k);     \
        }                                                                   \
    }

typedef struct trace_entry
{
    char function_name[32];
    char message[DEBUG_TRACE_MSG_LEN];
    uint32_t timestamp;
} trace_entry_t;

void debug_utils_init(void);

void debug_dump_registers(uint32_t eax, uint32_t ebx, uint32_t ecx,
                          uint32_t edx, uint32_t esi, uint32_t edi,
                          uint32_t ebp, uint32_t esp, uint32_t eip);

void debug_dump_memory(uint32_t* addr, uint32_t count);

void debug_trace(const char* func_name, const char* message);

void debug_print_trace(void);

void debug_clear_trace(void);

void debug_dump_stack(uint32_t* stack_ptr, uint32_t count);

const char* debug_get_symbol(uint32_t addr);

void __cyg_profile_func_enter(void* this_fn, void* call_site) NO_INSTR_FUNC;

void __cyg_profile_func_exit(void* this_fn, void* call_site) NO_INSTR_FUNC;

#endif
```


-------------------------------

Updated on 2026-08-31 at 17:57:29 +0000
