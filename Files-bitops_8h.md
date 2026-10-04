---
title: kernel/include/bitops.h

---

# kernel/include/bitops.h



## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[BIT_MASK](Files-bitops_8h#define-bit-mask)**(val, mask) <br>Macro to make bit mask.  |
|  | **[BIT_FLAG](Files-bitops_8h#define-bit-flag)**(val, bit) <br>Macro to make bit flag.  |
|  | **[BIT](Files-bitops_8h#define-bit)**(bit) <br>Macro for bit.  |
|  | **[TEST_BIT](Files-bitops_8h#define-test-bit)**(val, bit) <br>Macro to test bit.  |
|  | **[BIT_SET](Files-bitops_8h#define-bit-set)**(word, mask) <br>Macro to set bit.  |
|  | **[BIT_CLEAR](Files-bitops_8h#define-bit-clear)**(word, mask) <br>Macro to clear bit.  |
|  | **[BIT_TOGGLE](Files-bitops_8h#define-bit-toggle)**(word, mask) <br>Macro to toggle bit.  |




## Macros Documentation

### define BIT_MASK

```cpp
#define BIT_MASK(
    val,
    mask
)
((uint32_t)((val) & (mask)))
```

Macro to make bit mask. 

**Parameters**: 

  * **val** The value 
  * **mask** The mask 


### define BIT_FLAG

```cpp
#define BIT_FLAG(
    val,
    bit
)
(((val) & (1U << (bit))) != 0)
```

Macro to make bit flag. 

**Parameters**: 

  * **val** The value 
  * **bit** The bit 


### define BIT

```cpp
#define BIT(
    bit
)
(1U << (bit))
```

Macro for bit. 

**Parameters**: 

  * **bit** The bit 


### define TEST_BIT

```cpp
#define TEST_BIT(
    val,
    bit
)
(((val) & BIT(bit)) != 0)
```

Macro to test bit. 

**Parameters**: 

  * **val** The value 
  * **bit** The bit 


### define BIT_SET

```cpp
#define BIT_SET(
    word,
    mask
)
((word) |= (mask))
```

Macro to set bit. 

**Parameters**: 

  * **word** The word 
  * **mask** The mask 


### define BIT_CLEAR

```cpp
#define BIT_CLEAR(
    word,
    mask
)
((word) &= ~(mask))
```

Macro to clear bit. 

**Parameters**: 

  * **word** The word 
  * **mask** The mask 


### define BIT_TOGGLE

```cpp
#define BIT_TOGGLE(
    word,
    mask
)
((word) ^= (mask))
```

Macro to toggle bit. 

**Parameters**: 

  * **word** The word 
  * **mask** The mask 


## Source code

```cpp
#ifndef KERNEL_BITOPS_H
#define KERNEL_BITOPS_H

#include "../../shared/types.h"

#define BIT_MASK(val, mask) ((uint32_t)((val) & (mask)))

#define BIT_FLAG(val, bit) (((val) & (1U << (bit))) != 0)

#define BIT(bit) (1U << (bit))

#define TEST_BIT(val, bit) (((val) & BIT(bit)) != 0)

#define BIT_SET(word, mask) ((word) |= (mask))

#define BIT_CLEAR(word, mask) ((word) &= ~(mask))

#define BIT_TOGGLE(word, mask) ((word) ^= (mask))

#endif // KERNEL_BITOPS_H
```


-------------------------------

Updated on 2026-10-04 at 09:05:04 +0000
