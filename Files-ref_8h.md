---
title: kernel/core/ref.h

---

# kernel/core/ref.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Ref](Classes/structRef)** <br>Struct representing a reference.  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef void(*)(void *) | **[ref_destroy_fn](Files/ref_8h#typedef-ref-destroy-fn)** <br>Function pointer type for destroy function.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[ref_init](Files/ref_8h#function-ref-init)**([Ref](Classes/structRef) * ref, [ref_destroy_fn](Files/ref_8h#typedef-ref-destroy-fn) destroy)<br>Initialize a reference.  |
| void * | **[ref_retain](Files/ref_8h#function-ref-retain)**(void * obj)<br>Retains a reference.  |
| void | **[ref_release](Files/ref_8h#function-ref-release)**(void * obj)<br>Releases a reference.  |
| void | **[ref_cleanup](Files/ref_8h#function-ref-cleanup)**(void * ptr)<br>Helper to clean up a reference when going out of scope.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[AUTO_REF](Files/ref_8h#define-auto-ref)**  |
|  | **[RETAIN](Files/ref_8h#define-retain)**(p) <br>Macro to retain a given reference.  |

## Types Documentation

### typedef ref_destroy_fn

```cpp
typedef void(* ref_destroy_fn) (void *);
```

Function pointer type for destroy function. 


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


### function ref_cleanup

```cpp
static inline void ref_cleanup(
    void * ptr
)
```

Helper to clean up a reference when going out of scope. 

**Parameters**: 

  * **ptr** The pointer to clean up 




## Macros Documentation

### define AUTO_REF

```cpp
#define AUTO_REF 
```


### define RETAIN

```cpp
#define RETAIN(
    p
)
    (__typeof__(p))ref_retain(p)
```

Macro to retain a given reference. 

**Parameters**: 

  * **p** The reference to retain 


## Source code

```cpp
#ifndef KERNEL_REFERENCE_H
#define KERNEL_REFERENCE_H

#include "include/atomic.h"

typedef struct Ref Ref;

typedef void (*ref_destroy_fn)(void*);

struct Ref
{
    atomic_uint16_t refs;
    ref_destroy_fn destroy;
};

void ref_init(Ref* ref, ref_destroy_fn destroy);

void* ref_retain(void* obj);

void ref_release(void* obj);

static inline void ref_cleanup(void* ptr)
{
    void** obj = ptr;

    if (*obj)
    {
        ref_release(*obj);
    }
}

#if defined(__GNUC__) || defined(__clang__)
    #define AUTO_REF \
        __attribute__((cleanup(ref_cleanup)))
#else
    #define AUTO_REF
#endif

#define RETAIN(p) \
    (__typeof__(p))ref_retain(p)

#endif // KERNEL_REFERENCE_H
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000
