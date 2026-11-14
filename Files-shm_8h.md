---
title: kernel/core/shm.h

---

# kernel/core/shm.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[shm_init](Files/shm_8h#function-shm-init)**(void )<br>Initializes the shared memory subsystem.  |
| int | **[shm_create](Files/shm_8h#function-shm-create)**(uint32_t size, pid_t owner)<br>Creates a new shared memory segment.  |
| uint32_t | **[shm_map](Files/shm_8h#function-shm-map)**(int id, pid_t pid)<br>Maps a shared memory segment into the address space of a process.  |
| int | **[shm_detach](Files/shm_8h#function-shm-detach)**(int id, pid_t pid)<br>Detaches a shared memory segment from a process.  |
| int | **[shm_destroy](Files/shm_8h#function-shm-destroy)**(int id, pid_t owner)<br>Destroys a shared memory segment.  |
| void | **[shm_process_cleanup](Files/shm_8h#function-shm-process-cleanup)**(pid_t pid)<br>Cleans up all shared memory segments associated with a process.  |
| void | **[shm_process_fork](Files/shm_8h#function-shm-process-fork)**(pid_t parent, pid_t child)<br>Handles shared memory segments when a process forks.  |


## Functions Documentation

### function shm_init

```cpp
void shm_init(
    void 
)
```

Initializes the shared memory subsystem. 

### function shm_create

```cpp
int shm_create(
    uint32_t size,
    pid_t owner
)
```

Creates a new shared memory segment. 

**Parameters**: 

  * **size** The size of the shared memory segment in bytes. 
  * **owner** The PID of the process creating the segment. 


**Return**: The ID of the created shared memory segment, or -1 on failure. 

### function shm_map

```cpp
uint32_t shm_map(
    int id,
    pid_t pid
)
```

Maps a shared memory segment into the address space of a process. 

**Parameters**: 

  * **id** The ID of the shared memory segment to map. 
  * **pid** The PID of the process to map the segment into. 


**Return**: The virtual address of the mapped segment, or 0 on failure. 

### function shm_detach

```cpp
int shm_detach(
    int id,
    pid_t pid
)
```

Detaches a shared memory segment from a process. 

**Parameters**: 

  * **id** The ID of the shared memory segment to detach. 
  * **pid** The PID of the process to detach the segment from. 


**Return**: 0 on success, or -1 on failure. 

### function shm_destroy

```cpp
int shm_destroy(
    int id,
    pid_t owner
)
```

Destroys a shared memory segment. 

**Parameters**: 

  * **id** The ID of the shared memory segment to destroy. 
  * **owner** The PID of the process that owns the segment. 


**Return**: 0 on success, or -1 on failure. 

### function shm_process_cleanup

```cpp
void shm_process_cleanup(
    pid_t pid
)
```

Cleans up all shared memory segments associated with a process. 

**Parameters**: 

  * **pid** The PID of the process to clean up. 


### function shm_process_fork

```cpp
void shm_process_fork(
    pid_t parent,
    pid_t child
)
```

Handles shared memory segments when a process forks. 

**Parameters**: 

  * **parent** The PID of the parent process. 
  * **child** The PID of the child process. 




## Source code

```cpp
#ifndef KERNEL_CORE_SHM_H
#define KERNEL_CORE_SHM_H

#include "../../shared/types.h"

void shm_init(void);

int shm_create(uint32_t size, pid_t owner);

uint32_t shm_map(int id, pid_t pid);

int shm_detach(int id, pid_t pid);

int shm_destroy(int id, pid_t owner);

void shm_process_cleanup(pid_t pid);

void shm_process_fork(pid_t parent, pid_t child);

#endif
```


-------------------------------

Updated on 2026-11-14 at 13:01:25 +0000
