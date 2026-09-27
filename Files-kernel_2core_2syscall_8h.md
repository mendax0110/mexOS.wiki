---
title: kernel/core/syscall.h

---

# kernel/core/syscall.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[syscall_init](Files-kernel_2core_2syscall_8h#function-syscall-init)**(void )<br>Initialize the syscall handler.  |
| int | **[syscall_handler](Files-kernel_2core_2syscall_8h#function-syscall-handler)**(const struct [registers](Classes-structregisters) * regs)<br>Syscall handler function.  |


## Functions Documentation

### function syscall_init

```cpp
void syscall_init(
    void 
)
```

Initialize the syscall handler. 

### function syscall_handler

```cpp
int syscall_handler(
    const struct registers * regs
)
```

Syscall handler function. 

**Parameters**: 

  * **regs** Pointer to the registers structure 


**Return**: The result of the syscall 



## Source code

```cpp
#ifndef KERNEL_SYSCALL_H
#define KERNEL_SYSCALL_H

#include "../../shared/types.h"
#include "arch/i686/idt.h"

void syscall_init(void);

int syscall_handler(const struct registers* regs);

#endif
```


-------------------------------

Updated on 2026-09-27 at 11:56:51 +0000
