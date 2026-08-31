---
title: kernel/include/atomic.h

---

# kernel/include/atomic.h



## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[memory_order_t](Files-atomic_8h#enum-memory-order-t)** { memory_order_relaxed = __ATOMIC_RELAXED, memory_order_acquire = __ATOMIC_ACQUIRE, memory_order_release = __ATOMIC_RELEASE, memory_order_acq_rel = __ATOMIC_ACQ_REL, memory_order_seq_cst = __ATOMIC_SEQ_CST}<br>Memory order enumeration for atomic operations.  |
| typedef uint16_t | **[atomic_uint16_t](Files-atomic_8h#typedef-atomic-uint16-t)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[atomic_init](Files-atomic_8h#function-atomic-init)**([atomic_uint16_t](Files-atomic_8h#typedef-atomic-uint16-t) * obj, const uint32_t value)<br>Init atomic, store.  |
| void | **[atomic_fetch_add_explicit](Files-atomic_8h#function-atomic-fetch-add-explicit)**([atomic_uint16_t](Files-atomic_8h#typedef-atomic-uint16-t) * obj, const uint32_t value, const [memory_order_t](Files-atomic_8h#enum-memory-order-t) memory_order)<br>Fetch and add explicit.  |
| uint32_t | **[atomic_fetch_sub_explicit](Files-atomic_8h#function-atomic-fetch-sub-explicit)**([atomic_uint16_t](Files-atomic_8h#typedef-atomic-uint16-t) * obj, const uint32_t value, const [memory_order_t](Files-atomic_8h#enum-memory-order-t) memory_order)<br>Fetch and sub explicit.  |

## Types Documentation

### enum memory_order_t

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| memory_order_relaxed | __ATOMIC_RELAXED|   |
| memory_order_acquire | __ATOMIC_ACQUIRE|   |
| memory_order_release | __ATOMIC_RELEASE|   |
| memory_order_acq_rel | __ATOMIC_ACQ_REL|   |
| memory_order_seq_cst | __ATOMIC_SEQ_CST|   |



Memory order enumeration for atomic operations. 

### typedef atomic_uint16_t

```cpp
typedef uint16_t atomic_uint16_t;
```



## Functions Documentation

### function atomic_init

```cpp
static inline void atomic_init(
    atomic_uint16_t * obj,
    const uint32_t value
)
```

Init atomic, store. 

**Parameters**: 

  * **obj** The ptr 
  * **value** The value to store 


### function atomic_fetch_add_explicit

```cpp
static inline void atomic_fetch_add_explicit(
    atomic_uint16_t * obj,
    const uint32_t value,
    const memory_order_t memory_order
)
```

Fetch and add explicit. 

**Parameters**: 

  * **obj** The ptr 
  * **value** The value to add 
  * **memory_order** The memory order 


### function atomic_fetch_sub_explicit

```cpp
static inline uint32_t atomic_fetch_sub_explicit(
    atomic_uint16_t * obj,
    const uint32_t value,
    const memory_order_t memory_order
)
```

Fetch and sub explicit. 

**Parameters**: 

  * **obj** The ptr 
  * **value** The value to subtract 
  * **memory_order** The memory order 


**Return**: The value before the subtraction 



## Source code

```cpp
#ifndef KERNEL_ATOMIC_H
#define KERNEL_ATOMIC_H

#include "../../shared/types.h"

typedef uint16_t atomic_uint16_t;

typedef enum
{
    memory_order_relaxed = __ATOMIC_RELAXED,
    memory_order_acquire = __ATOMIC_ACQUIRE,
    memory_order_release = __ATOMIC_RELEASE,
    memory_order_acq_rel = __ATOMIC_ACQ_REL,
    memory_order_seq_cst = __ATOMIC_SEQ_CST
} memory_order_t;

static inline void atomic_init(atomic_uint16_t* obj, const uint32_t value)
{
    __atomic_store_n(obj, value, __ATOMIC_SEQ_CST);
}

static inline void atomic_fetch_add_explicit(atomic_uint16_t* obj, const uint32_t value, const memory_order_t memory_order)
{
    __atomic_fetch_add(obj, value, memory_order);
}

static inline uint32_t atomic_fetch_sub_explicit(atomic_uint16_t* obj, const uint32_t value, const memory_order_t memory_order)
{
    return __atomic_fetch_sub(obj, value, memory_order);
}

#endif // KERNEL_ATOMIC_H
```


-------------------------------

Updated on 2026-08-31 at 17:54:09 +0000
