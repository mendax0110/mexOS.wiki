---
title: kernel/include/assert.h

---

# kernel/include/assert.h



## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PANIC_FMT](Files-assert_8h#define-panic-fmt)**(fmt, ...) <br>Panic macro helper, which logs the error and prints a custom kernel panic message.  |
|  | **[ASSERT](Files-assert_8h#define-assert)**(cond) <br>Assert macro helper, which prints a kernel panic with the condition.  |
|  | **[ASSERT_FMT](Files-assert_8h#define-assert-fmt)**(cond, fmt, ...) <br>Assert macro helper, which prints the condition and a custom defined message.  |
|  | **[STATIC_ASSERT](Files-assert_8h#define-static-assert)**(cond, msg)  |




## Macros Documentation

### define PANIC_FMT

```cpp
#define PANIC_FMT(
    fmt,
    ...
)
    do                                                                  \
    {                                                                   \
        char _panic_msg[LOG_MAX_MSG_LEN];                               \
        snprintf(_panic_msg, sizeof(_panic_msg), fmt, ##__VA_ARGS__);   \
        log_error(_panic_msg);                                          \
        kernel_panic(_panic_msg);                                       \
    }                                                                   \
    while (0)
```

Panic macro helper, which logs the error and prints a custom kernel panic message. 

**Parameters**: 

  * **fmt** The format string for the panic message 


### define ASSERT

```cpp
#define ASSERT(
    cond
)
    do                                              \
    {                                               \
        if (!(cond))                                \
        {                                           \
            kernel_panic("Assert failed: " #cond);  \
        }                                           \
    }                                               \
    while (0)
```

Assert macro helper, which prints a kernel panic with the condition. 

**Parameters**: 

  * **cond** The condition to check 


### define ASSERT_FMT

```cpp
#define ASSERT_FMT(
    cond,
    fmt,
    ...
)
    do                                                                      \
    {                                                                       \
        if (!(cond))                                                        \
        {                                                                   \
            PANIC_FMT("Assert failed: " #cond " (" fmt ")", ##__VA_ARGS__); \
        }                                                                   \
    }                                                                       \
    while (0)
```

Assert macro helper, which prints the condition and a custom defined message. 

**Parameters**: 

  * **cond** The condidtion to check 
  * **fmt** The custom message to print 


### define STATIC_ASSERT

```cpp
#define STATIC_ASSERT(
    cond,
    msg
)
    _Static_assert(cond, msg)
```


## Source code

```cpp
#ifndef KERNEL_ASSERT_H
#define KERNEL_ASSERT_H

#include "../shared/compiler.h"
#include "../diag/panic.h"
#include "../lib/log.h"

#define PANIC_FMT(fmt, ...)                                             \
    do                                                                  \
    {                                                                   \
        char _panic_msg[LOG_MAX_MSG_LEN];                               \
        snprintf(_panic_msg, sizeof(_panic_msg), fmt, ##__VA_ARGS__);   \
        log_error(_panic_msg);                                          \
        kernel_panic(_panic_msg);                                       \
    }                                                                   \
    while (0)

#define ASSERT(cond)                                \
    do                                              \
    {                                               \
        if (!(cond))                                \
        {                                           \
            kernel_panic("Assert failed: " #cond);  \
        }                                           \
    }                                               \
    while (0)

#define ASSERT_FMT(cond, fmt, ...)                                          \
    do                                                                      \
    {                                                                       \
        if (!(cond))                                                        \
        {                                                                   \
            PANIC_FMT("Assert failed: " #cond " (" fmt ")", ##__VA_ARGS__); \
        }                                                                   \
    }                                                                       \
    while (0)

#define STATIC_ASSERT(cond, msg) \
    _Static_assert(cond, msg)

#endif // KERNEL_ASSERT_H
```


-------------------------------

Updated on 2026-09-27 at 11:56:52 +0000
