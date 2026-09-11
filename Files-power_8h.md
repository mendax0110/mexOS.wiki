---
title: kernel/core/power.h

---

# kernel/core/power.h



## Functions

|                | Name           |
| -------------- | -------------- |
| NORETURN void | **[kernel_power_shutdown](Files-power_8h#function-kernel-power-shutdown)**(void )<br>Shutdown the system.  |
| NORETURN void | **[kernel_power_reboot](Files-power_8h#function-kernel-power-reboot)**(void )<br>Reboot the system.  |


## Functions Documentation

### function kernel_power_shutdown

```cpp
NORETURN void kernel_power_shutdown(
    void 
)
```

Shutdown the system. 

### function kernel_power_reboot

```cpp
NORETURN void kernel_power_reboot(
    void 
)
```

Reboot the system. 



## Source code

```cpp
#ifndef KERNEL_CORE_POWER_H
#define KERNEL_CORE_POWER_H

#include "../../shared/types.h"

NORETURN void kernel_power_shutdown(void);

NORETURN void kernel_power_reboot(void);

#endif
```


-------------------------------

Updated on 2026-09-11 at 11:05:21 +0000
