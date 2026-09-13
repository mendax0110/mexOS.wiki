---
title: kernel/core/ref.c

---

# kernel/core/ref.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[ref_init](Files-ref_8c#function-ref-init)**([Ref](Classes-structRef) * ref, [ref_destroy_fn](Files-ref_8h#typedef-ref-destroy-fn) destroy)<br>Initialize a reference.  |
| void * | **[ref_retain](Files-ref_8c#function-ref-retain)**(void * obj)<br>Retains a reference.  |
| void | **[ref_release](Files-ref_8c#function-ref-release)**(void * obj)<br>Releases a reference.  |


## Functions Documentation

### function ref_init

```cpp
void ref_init(
    Ref * ref,
    ref_destroy_fn destroy
)
```

Initialize a reference. 

**Parameters**: 

  * **ref** The reference to initialize 
  * **destroy** The destroy function to call when the reference count reaches zero 


### function ref_retain

```cpp
void * ref_retain(
    void * obj
)
```

Retains a reference. 

**Parameters**: 

  * **obj** The reference to retain 


**Return**: The retained reference 

### function ref_release

```cpp
void ref_release(
    void * obj
)
```

Releases a reference. 

**Parameters**: 

  * **obj** The reference to release 




## Source code

```cpp
#include "core/ref.h"
#include "include/assert.h"

void ref_init(Ref* ref, const ref_destroy_fn destroy)
{
    atomic_init(&ref->refs, 1);
    ref->destroy = destroy;
}

void* ref_retain(void* obj)
{
    if (!obj)
    {
        return NULL;
    }

    Ref* ref = obj;

    const uint16_t old = atomic_fetch_add_explicit(
            &ref->refs,
            1,
            memory_order_relaxed
    );

    ASSERT_FMT(old != UINT16_MAX, "ref_retain: reference count overflow (old=%u)", old);

    return obj;
}

void ref_release(void* obj)
{
    if (!obj)
    {
        return;
    }

    Ref* ref = obj;

    const uint16_t old = atomic_fetch_sub_explicit(
            &ref->refs,
            1,
            memory_order_acq_rel
    );

    ASSERT_FMT(old > 0, "ref_release: reference count underflow (old=%u)", old);

    if (old == 1 && ref->destroy)
    {
        ref->destroy(obj);
    }
}
```


-------------------------------

Updated on 2026-09-13 at 15:33:07 +0000
