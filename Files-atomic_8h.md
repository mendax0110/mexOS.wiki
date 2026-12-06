---
title: kernel/include/atomic.h

---

# kernel/include/atomic.h



## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[memory_order_t](Files/atomic_8h#enum-memory-order-t)** { memory_order_relaxed = __ATOMIC_RELAXED, memory_order_acquire = __ATOMIC_ACQUIRE, memory_order_release = __ATOMIC_RELEASE, memory_order_acq_rel = __ATOMIC_ACQ_REL, memory_order_seq_cst = __ATOMIC_SEQ_CST}<br>Memory order enumeration for atomic operations.  |
| typedef uint16_t | **[atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[atomic_load_explicit](Files/atomic_8h#function-atomic-load-explicit)**(const [atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) * obj, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) order)<br>Atomic load with explicit memory order.  |
| void | **[atomic_store_explicit](Files/atomic_8h#function-atomic-store-explicit)**([atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) * obj, const uint16_t value, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) order)<br>Atomic store with explicit memory order.  |
| void | **[atomic_init](Files/atomic_8h#function-atomic-init)**([atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) * obj, const uint16_t value)<br>Init atomic, store.  |
| uint16_t | **[atomic_fetch_add_explicit](Files/atomic_8h#function-atomic-fetch-add-explicit)**([atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) * obj, const uint16_t value, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) memory_order)<br>Fetch and add explicit.  |
| uint16_t | **[atomic_fetch_sub_explicit](Files/atomic_8h#function-atomic-fetch-sub-explicit)**([atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) * obj, const uint16_t value, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) memory_order)<br>Fetch and sub explicit.  |
| bool | **[atomic_compare_exchange_strong_explicit](Files/atomic_8h#function-atomic-compare-exchange-strong-explicit)**([atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) * obj, uint16_t * expected, const uint16_t desired, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) success, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) failure)<br>Compare and exchange strong explicit.  |
| bool | **[atomic_compare_exchange_weak_explicit](Files/atomic_8h#function-atomic-compare-exchange-weak-explicit)**([atomic_uint16_t](Files/atomic_8h#typedef-atomic-uint16-t) * obj, uint16_t * expected, const uint16_t desired, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) success, const [memory_order_t](Files/atomic_8h#enum-memory-order-t) failure)<br>Compare and exchange weak explicit.  |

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

### function atomic_load_explicit

```cpp
static inline uint16_t atomic_load_explicit(
    const atomic_uint16_t * obj,
    const memory_order_t order
)
```

Atomic load with explicit memory order. 

**Parameters**: 

  * **obj** The pointer to the atomic variable 
  * **order** The memory order for the load operation 


**Return**: The loaded value from the atomic variable 

### function atomic_store_explicit

```cpp
static inline void atomic_store_explicit(
    atomic_uint16_t * obj,
    const uint16_t value,
    const memory_order_t order
)
```

Atomic store with explicit memory order. 

**Parameters**: 

  * **obj** The pointer to the atomic variable 
  * **value** The value to store 
  * **order** The memory order for the store operation 


### function atomic_init

```cpp
static inline void atomic_init(
    atomic_uint16_t * obj,
    const uint16_t value
)
```

Init atomic, store. 

**Parameters**: 

  * **obj** The ptr 
  * **value** The value to store 


### function atomic_fetch_add_explicit

```cpp
static inline uint16_t atomic_fetch_add_explicit(
    atomic_uint16_t * obj,
    const uint16_t value,
    const memory_order_t memory_order
)
```

Fetch and add explicit. 

**Parameters**: 

  * **obj** The ptr 
  * **value** The value to add 
  * **memory_order** The memory order 


**Return**: The value before the addition 

### function atomic_fetch_sub_explicit

```cpp
static inline uint16_t atomic_fetch_sub_explicit(
    atomic_uint16_t * obj,
    const uint16_t value,
    const memory_order_t memory_order
)
```

Fetch and sub explicit. 

**Parameters**: 

  * **obj** The ptr 
  * **value** The value to subtract 
  * **memory_order** The memory order 


**Return**: The value before the subtraction 

### function atomic_compare_exchange_strong_explicit

```cpp
static inline bool atomic_compare_exchange_strong_explicit(
    atomic_uint16_t * obj,
    uint16_t * expected,
    const uint16_t desired,
    const memory_order_t success,
    const memory_order_t failure
)
```

Compare and exchange strong explicit. 

**Parameters**: 

  * **obj** The ptr 
  * **expected** The expected value 
  * **desired** The desired value 
  * **success** The memory order for success 
  * **failure** The memory order for failure 


**Return**: true if the exchange was successful, false otherwise 

### function atomic_compare_exchange_weak_explicit

```cpp
static inline bool atomic_compare_exchange_weak_explicit(
    atomic_uint16_t * obj,
    uint16_t * expected,
    const uint16_t desired,
    const memory_order_t success,
    const memory_order_t failure
)
```

Compare and exchange weak explicit. 

**Parameters**: 

  * **obj** The ptr 
  * **expected** The expected value 
  * **desired** The desired value 
  * **success** The memory order for success 
  * **failure** The memory order for failure 


**Return**: true if the exchange was successful, false otherwise 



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

static inline uint16_t atomic_load_explicit(const atomic_uint16_t* obj, const memory_order_t order)
{
    return __atomic_load_n(obj, order);
}

static inline void atomic_store_explicit(atomic_uint16_t* obj, const uint16_t value, const memory_order_t order)
{
    __atomic_store_n(obj, value, order);
}

static inline void atomic_init(atomic_uint16_t* obj, const uint16_t value)
{
    atomic_store_explicit(obj, value, memory_order_seq_cst);
}

static inline uint16_t atomic_fetch_add_explicit(atomic_uint16_t* obj, const uint16_t value, const memory_order_t memory_order)
{
    return __atomic_fetch_add(obj, value, memory_order);
}

static inline uint16_t atomic_fetch_sub_explicit(atomic_uint16_t* obj, const uint16_t value, const memory_order_t memory_order)
{
    return __atomic_fetch_sub(obj, value, memory_order);
}

static inline bool atomic_compare_exchange_strong_explicit(atomic_uint16_t* obj, uint16_t* expected,
                                                            const uint16_t desired, const memory_order_t success,
                                                            const memory_order_t failure)
{
    return __atomic_compare_exchange_n(obj, expected, desired, false, success, failure);
}

static inline bool atomic_compare_exchange_weak_explicit(atomic_uint16_t* obj, uint16_t* expected,
                                                          const uint16_t desired, const memory_order_t success,
                                                          const memory_order_t failure)
{
    return __atomic_compare_exchange_n(obj, expected, desired, true, success, failure);
}

#endif // KERNEL_ATOMIC_H
```


-------------------------------

Updated on 2026-12-06 at 12:47:01 +0000
