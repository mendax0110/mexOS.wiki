---
title: kernel/diag/panic.h

---

# kernel/diag/panic.h



## Functions

|                | Name           |
| -------------- | -------------- |
| NORETURN void | **[kernel_panic](Files-panic_8h#function-kernel-panic)**(const char * msg)<br>Handle a kernel panic by displaying the message and halting the system.  |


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

NORETURN void kernel_panic(const char* msg);


#endif //KERNEL_PANIC_H
```


-------------------------------

Updated on 2026-08-31 at 17:57:29 +0000
