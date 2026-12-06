---
title: kernel/include/addr.h

---

# kernel/include/addr.h



## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PTR_FROM_U32](Files/addr_8h#define-ptr-from-u32)**(x) <br>Makes ptr from u32.  |
|  | **[PTR_TO_U32](Files/addr_8h#define-ptr-to-u32)**(ptr) <br>Makes ptr to u32.  |
|  | **[CONST_CHAR_FROM_U32](Files/addr_8h#define-const-char-from-u32)**(x) <br>Gets const char from u32.  |
|  | **[CHAR_FROM_U32](Files/addr_8h#define-char-from-u32)**(x) <br>Gets char from u32.  |
|  | **[PTR_FROM_U32_TYPED](Files/addr_8h#define-ptr-from-u32-typed)**(type, x) <br>Get ptr from typed u32.  |
|  | **[PTR_FROM_U32_TYPED_STRICT](Files/addr_8h#define-ptr-from-u32-typed-strict)**(type, x) <br>Get ptr from typed u32 in strict mode (checks alignment).  |
|  | **[PTR_CAST](Files/addr_8h#define-ptr-cast)**(type, value) <br>Casts a value to a pointer of a given type.  |
|  | **[FUNC_PTR_TO_U32](Files/addr_8h#define-func-ptr-to-u32)**(fptr) <br>Makes funcptr to u32.  |
|  | **[VOID_PTR_FROM_U32](Files/addr_8h#define-void-ptr-from-u32)**(x) <br>Makes void ptr from u32.  |
|  | **[VOID_PTR_TO_U32](Files/addr_8h#define-void-ptr-to-u32)**(ptr) <br>Makes void ptr to u32.  |
|  | **[PTR_ARITH](Files/addr_8h#define-ptr-arith)**(type, ptr, offset) <br>Helper for pointer arithmetic operations.  |
|  | **[CREATE_REFERENCE](Files/addr_8h#define-create-reference)**(type, name, value) <br>Helper to create a reference.  |
|  | **[CREATE_CONST_REFERENCE](Files/addr_8h#define-create-const-reference)**(type, name, value) <br>Helper to create a const reference.  |
|  | **[CREATE_POINTER](Files/addr_8h#define-create-pointer)**(type, name, value) <br>Helper to create a pointer.  |
|  | **[CREATE_CONST_POINTER](Files/addr_8h#define-create-const-pointer)**(type, name, value) <br>Helper to create a const pointer.  |




## Macros Documentation

### define PTR_FROM_U32

```cpp
#define PTR_FROM_U32(
    x
)
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (void*)(uintptr_t)_v;           \
})
```

Makes ptr from u32. 

**Parameters**: 

  * **x** The u32 value 


### define PTR_TO_U32

```cpp
#define PTR_TO_U32(
    ptr
)
({                                                      \
    uintptr_t _v = (uintptr_t)(ptr);                    \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (uint32_t)_v;                                       \
})
```

Makes ptr to u32. 

**Parameters**: 

  * **ptr** The pointer 


### define CONST_CHAR_FROM_U32

```cpp
#define CONST_CHAR_FROM_U32(
    x
)
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (const char*)(uintptr_t)_v;     \
})
```

Gets const char from u32. 

**Parameters**: 

  * **x** The u32 value 


### define CHAR_FROM_U32

```cpp
#define CHAR_FROM_U32(
    x
)
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (char*)(uintptr_t)_v;           \
})
```

Gets char from u32. 

**Parameters**: 

  * **x** The u32 value 


### define PTR_FROM_U32_TYPED

```cpp
#define PTR_FROM_U32_TYPED(
    type,
    x
)
({                                      \
    uint32_t _v = (uint32_t)(x);        \
    (type*)(uintptr_t)_v;               \
})
```

Get ptr from typed u32. 

**Parameters**: 

  * **type** The type of the pointer 
  * **x** The u32 value 


### define PTR_FROM_U32_TYPED_STRICT

```cpp
#define PTR_FROM_U32_TYPED_STRICT(
    type,
    x
)
({                                              \
    uint32_t _v = (uint32_t)(x);                \
    ASSERT(_v % __alignof__(type) == 0);        \
    (type*)(uintptr_t)_v;                       \
})
```

Get ptr from typed u32 in strict mode (checks alignment). 

**Parameters**: 

  * **type** The type of the pointer 
  * **x** The u32 value 


### define PTR_CAST

```cpp
#define PTR_CAST(
    type,
    value
)
({                                                      \
    uintptr_t _v = (uintptr_t)(value);                  \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (type)_v;                                           \
})
```

Casts a value to a pointer of a given type. 

**Parameters**: 

  * **type** The type of the pointer 
  * **value** The value to cast 


### define FUNC_PTR_TO_U32

```cpp
#define FUNC_PTR_TO_U32(
    fptr
)
({                                                      \
    uintptr_t _v = (uintptr_t)(fptr);                   \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (uint32_t)_v;                                       \
})
```

Makes funcptr to u32. 

**Parameters**: 

  * **fptr** the function poitner 


### define VOID_PTR_FROM_U32

```cpp
#define VOID_PTR_FROM_U32(
    x
)
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (void*)(uintptr_t)_v;           \
})
```

Makes void ptr from u32. 

**Parameters**: 

  * **x** The u32 value 


### define VOID_PTR_TO_U32

```cpp
#define VOID_PTR_TO_U32(
    ptr
)
({                                                      \
    uintptr_t _v = (uintptr_t)(ptr);                    \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (uint32_t)_v;                                       \
})
```

Makes void ptr to u32. 

**Parameters**: 

  * **ptr** The u32 value 


### define PTR_ARITH

```cpp
#define PTR_ARITH(
    type,
    ptr,
    offset
)
({                                                          \
    uintptr_t _base = (uintptr_t)(ptr);                     \
    uintptr_t _offset = (uintptr_t)(offset);                \
    ASSERT(_base <= (uintptr_t)UINT32_INVALID_UNSIGNED);    \
    ASSERT(_offset <= (uintptr_t)UINT32_INVALID_UNSIGNED);  \
    (type*)(_base + _offset);                               \
})
```

Helper for pointer arithmetic operations. 

**Parameters**: 

  * **type** The type 
  * **ptr** The pointer 
  * **offset** The offset 


### define CREATE_REFERENCE

```cpp
#define CREATE_REFERENCE(
    type,
    name,
    value
)
    type& name = *(type*)(uintptr_t)(value)
```

Helper to create a reference. 

**Parameters**: 

  * **type** The type 
  * **name** The name 
  * **value** The value of the ref 


### define CREATE_CONST_REFERENCE

```cpp
#define CREATE_CONST_REFERENCE(
    type,
    name,
    value
)
    const type& name = *(const type*)(uintptr_t)(value)
```

Helper to create a const reference. 

**Parameters**: 

  * **type** The type 
  * **name** The name 
  * **value** The value of the const ref 


### define CREATE_POINTER

```cpp
#define CREATE_POINTER(
    type,
    name,
    value
)
    type* name = (type*)(uintptr_t)(value)
```

Helper to create a pointer. 

**Parameters**: 

  * **type** The type 
  * **name** The name 
  * **value** The value of the pointer 


### define CREATE_CONST_POINTER

```cpp
#define CREATE_CONST_POINTER(
    type,
    name,
    value
)
    const type* name = (const type*)(uintptr_t)(value)
```

Helper to create a const pointer. 

**Parameters**: 

  * **type** The type 
  * **name** The name 
  * **value** The value of the const pointer 


## Source code

```cpp
#ifndef KERNEL_ADDR_H
#define KERNEL_ADDR_H

#include "assert.h"
#include "../../shared/types.h"

#if defined(__clang__) || defined(__GNUC__)
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wpointer-to-int-cast"
#pragma GCC diagnostic ignored "-Wint-to-pointer-cast"
#endif

#define PTR_FROM_U32(x)             \
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (void*)(uintptr_t)_v;           \
})

#define PTR_TO_U32(ptr)                                 \
({                                                      \
    uintptr_t _v = (uintptr_t)(ptr);                    \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (uint32_t)_v;                                       \
})

#define CONST_CHAR_FROM_U32(x)      \
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (const char*)(uintptr_t)_v;     \
})

#define CHAR_FROM_U32(x)            \
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (char*)(uintptr_t)_v;           \
})

#define PTR_FROM_U32_TYPED(type, x)     \
({                                      \
    uint32_t _v = (uint32_t)(x);        \
    (type*)(uintptr_t)_v;               \
})

#define PTR_FROM_U32_TYPED_STRICT(type, x)      \
({                                              \
    uint32_t _v = (uint32_t)(x);                \
    ASSERT(_v % __alignof__(type) == 0);        \
    (type*)(uintptr_t)_v;                       \
})

#define PTR_CAST(type, value)                           \
({                                                      \
    uintptr_t _v = (uintptr_t)(value);                  \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (type)_v;                                           \
})

#define FUNC_PTR_TO_U32(fptr)                           \
({                                                      \
    uintptr_t _v = (uintptr_t)(fptr);                   \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (uint32_t)_v;                                       \
})

#define VOID_PTR_FROM_U32(x)        \
({                                  \
    uint32_t _v = (uint32_t)(x);    \
    (void*)(uintptr_t)_v;           \
})

#define VOID_PTR_TO_U32(ptr)                            \
({                                                      \
    uintptr_t _v = (uintptr_t)(ptr);                    \
    ASSERT(_v <= (uintptr_t)UINT32_INVALID_UNSIGNED);   \
    (uint32_t)_v;                                       \
})

#define PTR_ARITH(type, ptr, offset)                        \
({                                                          \
    uintptr_t _base = (uintptr_t)(ptr);                     \
    uintptr_t _offset = (uintptr_t)(offset);                \
    ASSERT(_base <= (uintptr_t)UINT32_INVALID_UNSIGNED);    \
    ASSERT(_offset <= (uintptr_t)UINT32_INVALID_UNSIGNED);  \
    (type*)(_base + _offset);                               \
})

#define CREATE_REFERENCE(type, name, value) \
    type& name = *(type*)(uintptr_t)(value)

#define CREATE_CONST_REFERENCE(type, name, value) \
    const type& name = *(const type*)(uintptr_t)(value)

#define CREATE_POINTER(type, name, value) \
    type* name = (type*)(uintptr_t)(value)

#define CREATE_CONST_POINTER(type, name, value) \
    const type* name = (const type*)(uintptr_t)(value)

#if defined(__clang__) || defined(__GNUC__)
#pragma GCC diagnostic pop
#endif

#endif // KERNEL_ADDR_H
```


-------------------------------

Updated on 2026-12-06 at 13:36:03 +0000
