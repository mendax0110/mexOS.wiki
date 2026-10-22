---
title: kernel/kernel.h

---

# kernel/kernel.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[kernel_main](Files/kernel_8h#function-kernel-main)**(uint32_t mboot_magic, uint32_t mboot_info)<br>Entry point for the kernel.  |


## Functions Documentation

### function kernel_main

```cpp
void kernel_main(
    uint32_t mboot_magic,
    uint32_t mboot_info
)
```

Entry point for the kernel. 

**Parameters**: 

  * **mboot_magic** Multiboot magic number 
  * **mboot_info** Pointer to multiboot information structure 




## Source code

```cpp
#ifndef KERNEL_H
#define KERNEL_H

#include "../shared/types.h"

void kernel_main(uint32_t mboot_magic, uint32_t mboot_info);

#endif
```


-------------------------------

Updated on 2026-10-22 at 18:46:15 +0000
