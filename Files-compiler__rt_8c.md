---
title: kernel/lib/compiler_rt.c

---

# kernel/lib/compiler_rt.c



## Functions

|                | Name           |
| -------------- | -------------- |
| uint64_t | **[__udivdi3](Files-compiler__rt_8c#function---udivdi3)**(const uint64_t n, const uint64_t d)<br>64-bit unsigned division: return n / d  |
| int64_t | **[__divdi3](Files-compiler__rt_8c#function---divdi3)**(const int64_t n, const int64_t d)<br>64-bit signed division: return n / d  |
| uint64_t | **[__umoddi3](Files-compiler__rt_8c#function---umoddi3)**(const uint64_t n, const uint64_t d)<br>64-bit unsigned modulus: return n % d  |
| uint64_t | **[__umuldi3](Files-compiler__rt_8c#function---umuldi3)**(const uint64_t a, const uint64_t b)<br>64-bit unsigned multiplication: return a * b  |
| int64_t | **[__muldi3](Files-compiler__rt_8c#function---muldi3)**(const int64_t a, const int64_t b)<br>64-bit signed multiplication: return a * b  |


## Functions Documentation

### function __udivdi3

```cpp
uint64_t __udivdi3(
    const uint64_t n,
    const uint64_t d
)
```

64-bit unsigned division: return n / d 

**Parameters**: 

  * **n** The numerator 
  * **d** The denominator 


**Return**: A 64-bit unsigned integer representing the quotient of n divided by d 

### function __divdi3

```cpp
int64_t __divdi3(
    const int64_t n,
    const int64_t d
)
```

64-bit signed division: return n / d 

**Parameters**: 

  * **n** The numerator 
  * **d** The denominator 


**Return**: A 64-bit signed integer representing the quotient of n divided by d 

### function __umoddi3

```cpp
uint64_t __umoddi3(
    const uint64_t n,
    const uint64_t d
)
```

64-bit unsigned modulus: return n % d 

**Parameters**: 

  * **n** The numerator 
  * **d** The denominator 


**Return**: A 64-bit unsigned integer representing the remainder of n divided by d 

### function __umuldi3

```cpp
uint64_t __umuldi3(
    const uint64_t a,
    const uint64_t b
)
```

64-bit unsigned multiplication: return a * b 

**Parameters**: 

  * **a** The first operand 
  * **b** The second operand 


**Return**: A 64-bit unsigned integer representing the product of a and b 

### function __muldi3

```cpp
int64_t __muldi3(
    const int64_t a,
    const int64_t b
)
```

64-bit signed multiplication: return a * b 

**Parameters**: 

  * **a** The first operand 
  * **b** The second operand 


**Return**: A 64-bit signed integer representing the product of a and b 



## Source code

```cpp
#include "assert.h"
#include "string.h"
#include "../../shared/types.h"
#include "../diag/panic.h"

uint64_t __udivdi3(const uint64_t n, const uint64_t d)
{
    ASSERT_FMT(d != 0, "Division by zero: %llu / %llu", n, d);

    uint64_t quotient = 0;
    uint64_t remainder = 0;

    for (int i = 63; i >= 0; --i)
    {
        remainder <<= 1;
        remainder |= (n >> i) & 1;
        if (remainder >= d)
        {
            remainder -= d;
            quotient |= (1ULL << i);
        }
    }
    return quotient;
}

int64_t __divdi3(const int64_t n, const int64_t d)
{
    ASSERT_FMT(d != 0, "Division by zero: %lld / %lld", n, d);

    const uint64_t un = (n < 0) ? (uint64_t)(-n) : (uint64_t)n;
    const uint64_t ud = (d < 0) ? (uint64_t)(-d) : (uint64_t)d;
    const uint64_t quot = __udivdi3(un, ud);

    if ((n < 0) ^ (d < 0))
    {
        return - (int64_t)quot;
    }
    return (int64_t)quot;
}

uint64_t __umoddi3(const uint64_t n, const uint64_t d)
{
    ASSERT_FMT(d != 0, "Modulo by zero: %llu %% %llu", n, d);

    uint64_t remainder = 0;
    for (int i = 63; i >= 0; --i)
    {
        remainder <<= 1;
        remainder |= (n >> i) & 1;
        if (remainder >= d)
        {
            remainder -= d;
        }
    }
    return remainder;
}

uint64_t __umuldi3(const uint64_t a, const uint64_t b)
{
    const uint32_t a_lo = (uint32_t)a;
    const uint32_t a_hi = (uint32_t)(a >> 32);
    const uint32_t b_lo = (uint32_t)b;
    const uint32_t b_hi = (uint32_t)(b >> 32);

    const uint64_t a_lo_b_lo = (uint64_t)a_lo * b_lo;
    const uint64_t a_hi_b_lo = (uint64_t)a_hi * b_lo;
    const uint64_t a_lo_b_hi = (uint64_t)a_lo * b_hi;

    const uint64_t mid = a_hi_b_lo + a_lo_b_hi;
    return a_lo_b_lo + (mid << 32);
}

int64_t __muldi3(const int64_t a, const int64_t b)
{
    const uint64_t ua = (uint64_t)(a < 0 ? -a : a);
    const uint64_t ub = (uint64_t)(b < 0 ? -b : b);
    const uint64_t result = __umuldi3(ua, ub);
    if ((a < 0) ^ (b < 0))
    {
        return -(int64_t)result;
    }
    return (int64_t)result;
}
```


-------------------------------

Updated on 2026-09-25 at 15:14:34 +0000
