---
title: kernel/diag/panic.h

---

# kernel/diag/panic.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[eflag_print_map](Classes/structeflag__print__map)** <br>A structure to map EFLAGS bits to their string representations.  |
| struct | **[cr0_print_map](Classes/structcr0__print__map)** <br>A structure to map CR0 bits to their string representations.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| NORETURN void | **[kernel_panic](Files/panic_8h#function-kernel-panic)**(const char * msg)<br>Handle a kernel panic by displaying the message and halting the system.  |


## Functions Documentation

### function kernel_panic

```cpp
NORETURN void kernel_panic(
    const char * msg
)
```

Handle a kernel panic by displaying the message and halting the system. 

**Parameters**: 

  * **msg** The panic message to display 




## Source code

```cpp
#ifndef KERNEL_PANIC_H
#define KERNEL_PANIC_H

#include "../arch/i686/arch.h"
#include "../ui/console.h"
#include "../mm/pmm.h"

struct eflag_print_map
{
    uint32_t bit;
    const char* name;
};

struct cr0_print_map
{
    uint8_t bit;
    const char* name;
};

NORETURN void kernel_panic(const char* msg);


#endif //KERNEL_PANIC_H
```


-------------------------------

Updated on 2026-11-01 at 09:59:13 +0000
