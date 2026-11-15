---
title: kernel/core/userland.h

---

# kernel/core/userland.h



## Functions

|                | Name           |
| -------------- | -------------- |
| struct [task](Classes/structtask) * | **[userland_spawn](Files/userland_8h#function-userland-spawn)**(const char * path, int argc, const char *const argv[], uint8_t terminal_id)<br>Spawns a new userland task.  |
| struct [task](Classes/structtask) * | **[userland_spawn_init](Files/userland_8h#function-userland-spawn-init)**(uint8_t terminal_id, bool desktop_mode)<br>Spawns the init process from the initrd.  |


## Functions Documentation

### function userland_spawn

```cpp
struct task * userland_spawn(
    const char * path,
    int argc,
    const char *const argv[],
    uint8_t terminal_id
)
```

Spawns a new userland task. 

**Parameters**: 

  * **path** The path to the executable. 
  * **argc** The number of arguments. 
  * **argv** The arguments array. 
  * **terminal_id** The terminal ID to associate with the task. 


**Return**: A pointer to the created task, or NULL on failure. 

### function userland_spawn_init

```cpp
struct task * userland_spawn_init(
    uint8_t terminal_id,
    bool desktop_mode
)
```

Spawns the init process from the initrd. 

**Parameters**: 

  * **terminal_id** The terminal ID to associate with the init process. 
  * **desktop_mode** Start the desktop when true, otherwise start the shell. 


**Return**: A pointer to the created init task, or NULL on failure. 



## Source code

```cpp
#ifndef KERNEL_CORE_USERLAND_H
#define KERNEL_CORE_USERLAND_H

#include "../../shared/types.h"

struct task;

struct task* userland_spawn(const char* path, int argc, const char* const argv[], uint8_t terminal_id);

struct task* userland_spawn_init(uint8_t terminal_id, bool desktop_mode);

#endif
```


-------------------------------

Updated on 2026-11-15 at 14:09:38 +0000
