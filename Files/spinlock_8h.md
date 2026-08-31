---
title: kernel/sync/spinlock.h

---

# kernel/sync/spinlock.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[spinlock_t](Classes/structspinlock__t)** <br>Spinlock structure for mutual exclusion.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[spinlock_init](Files/spinlock_8h#function-spinlock-init)**([spinlock_t](Classes/structspinlock__t) * lock)<br>Initialize a spinlock.  |
| uint32_t | **[spinlock_acquire](Files/spinlock_8h#function-spinlock-acquire)**([spinlock_t](Classes/structspinlock__t) * lock)<br>Acquire a spinlock, disabling interrupts.  |
| void | **[spinlock_release](Files/spinlock_8h#function-spinlock-release)**([spinlock_t](Classes/structspinlock__t) * lock, uint32_t flags)<br>Release a spinlock, restoring interrupts.  |
| bool | **[spinlock_sync_and_set](Files/spinlock_8h#function-spinlock-sync-and-set)**([spinlock_t](Classes/structspinlock__t) * lock, uint32_t flags)<br>Acquire a spinlock and set its locked state, disabling interrupts.  |
| bool | **[spinlock_is_locked](Files/spinlock_8h#function-spinlock-is-locked)**(const [spinlock_t](Classes/structspinlock__t) * lock)<br>Check if a spinlock is currently locked.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[SPINLOCK_INIT](Files/spinlock_8h#define-spinlock-init)** <br>Initialize a spinlock.  |
|  | **[SPINLOCK_LOCKED](Files/spinlock_8h#define-spinlock-locked)**  |
|  | **[SPINLOCK_UNLOCKED](Files/spinlock_8h#define-spinlock-unlocked)**  |


## Functions Documentation

### function spinlock_init

```cpp
void spinlock_init(
    spinlock_t * lock
)
```

Initialize a spinlock. 

**Parameters**: 

  * **lock** Pointer to the spinlock to initialize 


### function spinlock_acquire

```cpp
uint32_t spinlock_acquire(
    spinlock_t * lock
)
```

Acquire a spinlock, disabling interrupts. 

**Parameters**: 

  * **lock** Pointer to the spinlock to acquire 


**Return**: saved interrupt flags (pass to spinlock_release) 

### function spinlock_release

```cpp
void spinlock_release(
    spinlock_t * lock,
    uint32_t flags
)
```

Release a spinlock, restoring interrupts. 

**Parameters**: 

  * **lock** Pointer to the spinlock to release 
  * **flags** The saved interrupt flags from spinlock_acquire 


### function spinlock_sync_and_set

```cpp
bool spinlock_sync_and_set(
    spinlock_t * lock,
    uint32_t flags
)
```

Acquire a spinlock and set its locked state, disabling interrupts. 

**Parameters**: 

  * **lock** Pointer to the spinlock to acquire and set 
  * **flags** The flags to set (usually 1 for locked) 


### function spinlock_is_locked

```cpp
bool spinlock_is_locked(
    const spinlock_t * lock
)
```

Check if a spinlock is currently locked. 

**Parameters**: 

  * **lock** Pointer to the spinlock to check 


**Return**: true if the lock is held, false otherwise 



## Macros Documentation

### define SPINLOCK_INIT

```cpp
#define SPINLOCK_INIT { 0 }
```

Initialize a spinlock. 

### define SPINLOCK_LOCKED

```cpp
#define SPINLOCK_LOCKED 1
```


### define SPINLOCK_UNLOCKED

```cpp
#define SPINLOCK_UNLOCKED 0
```


## Source code

```cpp
#ifndef KERNEL_SPINLOCK_H
#define KERNEL_SPINLOCK_H

#include "../../shared/types.h"

typedef struct
{
    volatile uint32_t locked;
} spinlock_t;

#define SPINLOCK_INIT { 0 }

#define SPINLOCK_LOCKED 1
#define SPINLOCK_UNLOCKED 0

void spinlock_init(spinlock_t* lock);

uint32_t spinlock_acquire(spinlock_t* lock);

void spinlock_release(spinlock_t* lock, uint32_t flags);


bool spinlock_sync_and_set(spinlock_t* lock, uint32_t flags);

bool spinlock_is_locked(const spinlock_t* lock);

#endif //KERNEL_SPINLOCK_H
```


-------------------------------

Updated on 2026-08-31 at 17:33:48 +0000
