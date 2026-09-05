---
title: kernel/sync/spinlock.c

---

# kernel/sync/spinlock.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[spinlock_init](Files-spinlock_8c#function-spinlock-init)**([spinlock_t](Classes-structspinlock__t) * lock)<br>Initialize a spinlock.  |
| bool | **[spinlock_sync_and_set](Files-spinlock_8c#function-spinlock-sync-and-set)**([spinlock_t](Classes-structspinlock__t) * lock, uint32_t flags)<br>Acquire a spinlock and set its locked state, disabling interrupts.  |
| uint32_t | **[spinlock_acquire](Files-spinlock_8c#function-spinlock-acquire)**([spinlock_t](Classes-structspinlock__t) * lock)<br>Acquire a spinlock, disabling interrupts.  |
| void | **[spinlock_release](Files-spinlock_8c#function-spinlock-release)**([spinlock_t](Classes-structspinlock__t) * lock, uint32_t flags)<br>Release a spinlock, restoring interrupts.  |
| bool | **[spinlock_is_locked](Files-spinlock_8c#function-spinlock-is-locked)**(const [spinlock_t](Classes-structspinlock__t) * lock)<br>Check if a spinlock is currently locked.  |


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



## Source code

```cpp
#include "spinlock.h"
#include "../../shared/asm.h"
#include "arch/i686/arch.h"

void spinlock_init(spinlock_t* lock)
{
    if (!lock) { return; }
    lock->locked = 0;
}

bool spinlock_sync_and_set(spinlock_t* lock, const uint32_t flags)
{
    return __sync_lock_test_and_set(&lock->locked, flags) == 0;
}

uint32_t spinlock_acquire(spinlock_t* lock)
{
    const uint32_t flags = irq_save();

    while (!spinlock_sync_and_set(lock, SPINLOCK_LOCKED))
    {
        // Spin, re-enable interrupts shortly so ISR can still fire
        // avoiding deadlocks if the lock holder needs IRQ to procced
        ASM_V("pause");
    }

    return flags;
}

void spinlock_release(spinlock_t* lock, const uint32_t flags)
{
    __sync_lock_release(&lock->locked);
    irq_restore(flags);
}

bool spinlock_is_locked(const spinlock_t* lock)
{
    if (!lock) { return false; }
    return lock->locked != 0;
}
```


-------------------------------

Updated on 2026-09-05 at 11:58:33 +0000
