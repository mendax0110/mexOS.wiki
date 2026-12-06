---
title: kernel/drivers/thread/thread.h

---

# kernel/drivers/thread/thread.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[thread_context_t](Classes/structthread__context__t)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[thread_state](Files/thread_8h#enum-thread-state)** { THREAD_RUNNING = 0, THREAD_READY = 1, THREAD_BLOCKED = 2, THREAD_ZOMBIE = 3}<br>Enum representing the state of a thread.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| const char * | **[thread_state_to_string](Files/thread_8h#function-thread-state-to-string)**(enum [thread_state](Files/thread_8h#enum-thread-state) state)<br>Describes the state of a thread as a string.  |
| enum [thread_state](Files/thread_8h#enum-thread-state) | **[thread_get_state](Files/thread_8h#function-thread-get-state)**(void * thread)<br>Getter for the actual state of the given thread.  |
| void * | **[thread_create](Files/thread_8h#function-thread-create)**(void(*)(void) entry, bool kernel_mode)<br>Creates a new thread with the given entry point and mode.  |
| bool | **[thread_destroy](Files/thread_8h#function-thread-destroy)**(void * thread)<br>Destroys a given thread.  |
| void | **[thread_init](Files/thread_8h#function-thread-init)**(void )<br>Initializes the thread handler.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| enum [thread_state](Files/thread_8h#enum-thread-state) | **[PACKED](Files/thread_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[THREAD_STACK_SIZE](Files/thread_8h#define-thread-stack-size)**  |
|  | **[THREAD_MAX_COUNT](Files/thread_8h#define-thread-max-count)**  |
|  | **[THREAD_STATES](Files/thread_8h#define-thread-states)** <br>X-Macro to translate thread states to strings.  |

## Types Documentation

### enum thread_state

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| THREAD_RUNNING | 0|   |
| THREAD_READY | 1|   |
| THREAD_BLOCKED | 2|   |
| THREAD_ZOMBIE | 3|   |



Enum representing the state of a thread. 


## Functions Documentation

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

### function thread_init

```cpp
void thread_init(
    void 
)
```

Initializes the thread handler. 


## Attributes Documentation

### variable PACKED

```cpp
enum thread_state PACKED;
```



## Macros Documentation

### define THREAD_STACK_SIZE

```cpp
#define THREAD_STACK_SIZE 4096
```


### define THREAD_MAX_COUNT

```cpp
#define THREAD_MAX_COUNT 1024
```


### define THREAD_STATES

```cpp
#define THREAD_STATES X(THREAD_RUNNING, "RUNNING ")  \
    X(THREAD_READY,   "READY   ")  \
    X(THREAD_BLOCKED, "BLOCKED ")  \
    X(THREAD_ZOMBIE,  "ZOMBIE  ")
```

X-Macro to translate thread states to strings. 

## Source code

```cpp
#ifndef KERNEL_THREAD_H
#define KERNEL_THREAD_H

#include "../../../shared/types.h"
#include "../../../shared/compiler.h"

#define THREAD_STACK_SIZE 4096
#define THREAD_MAX_COUNT 1024

typedef struct thread_context
{
    uint32_t eip;
    uint32_t esp;
    uint32_t ebp;
    uint32_t ebx;
    uint32_t esi;
    uint32_t edi;
    uint32_t eflags;
    void* stack_base;
} PACKED thread_context_t;

enum thread_state
{
    THREAD_RUNNING = 0,
    THREAD_READY = 1,
    THREAD_BLOCKED = 2,
    THREAD_ZOMBIE = 3,
} PACKED;

#define THREAD_STATES              \
    X(THREAD_RUNNING, "RUNNING ")  \
    X(THREAD_READY,   "READY   ")  \
    X(THREAD_BLOCKED, "BLOCKED ")  \
    X(THREAD_ZOMBIE,  "ZOMBIE  ")

const char* thread_state_to_string(enum thread_state state);

enum thread_state thread_get_state(void* thread);

void* thread_create(void (*entry)(void), bool kernel_mode);

bool thread_destroy(void* thread);

void thread_init(void);

#endif // KERNEL_THREAD_H
```


-------------------------------

Updated on 2026-12-06 at 13:38:49 +0000
