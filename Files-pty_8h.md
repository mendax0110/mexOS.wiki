---
title: kernel/core/pty.h

---

# kernel/core/pty.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[pty_init](Files/pty_8h#function-pty-init)**(void )<br>Initializes the pseudo-terminal subsystem.  |
| int | **[pty_create](Files/pty_8h#function-pty-create)**(pid_t owner)<br>Creates a new pseudo-terminal.  |
| int | **[pty_destroy](Files/pty_8h#function-pty-destroy)**(int id, pid_t caller)<br>Destroys a pseudo-terminal.  |
| int | **[pty_attach_slave](Files/pty_8h#function-pty-attach-slave)**(int id)<br>Attaches a slave pseudo-terminal to a master.  |
| int | **[pty_master_read](Files/pty_8h#function-pty-master-read)**(int id, char * buffer, uint32_t size, pid_t caller)<br>Detaches a slave pseudo-terminal from a master.  |
| int | **[pty_master_write](Files/pty_8h#function-pty-master-write)**(int id, const char * buffer, uint32_t size, pid_t caller)<br>Writes data to the master pseudo-terminal.  |
| int | **[pty_slave_read](Files/pty_8h#function-pty-slave-read)**(int id, char * buffer, uint32_t size)<br>Reads data from the slave pseudo-terminal.  |
| int | **[pty_slave_write](Files/pty_8h#function-pty-slave-write)**(int id, const char * buffer, uint32_t size)<br>Writes data to the slave pseudo-terminal.  |
| void | **[pty_process_cleanup](Files/pty_8h#function-pty-process-cleanup)**(pid_t pid)<br>Cleans up all pseudo-terminals associated with a process.  |


## Functions Documentation

### function pty_init

```cpp
void pty_init(
    void 
)
```

Initializes the pseudo-terminal subsystem. 

### function pty_create

```cpp
int pty_create(
    pid_t owner
)
```

Creates a new pseudo-terminal. 

**Parameters**: 

  * **owner** The PID of the process creating the pseudo-terminal. 


**Return**: The ID of the created pseudo-terminal, or -1 on failure. 

### function pty_destroy

```cpp
int pty_destroy(
    int id,
    pid_t caller
)
```

Destroys a pseudo-terminal. 

**Parameters**: 

  * **id** The ID of the pseudo-terminal to destroy. 
  * **caller** The PID of the process requesting the destruction. 


**Return**: 0 on success, or -1 on failure. 

### function pty_attach_slave

```cpp
int pty_attach_slave(
    int id
)
```

Attaches a slave pseudo-terminal to a master. 

**Parameters**: 

  * **id** The ID of the master pseudo-terminal. 


**Return**: 0 on success, or -1 on failure. 

### function pty_master_read

```cpp
int pty_master_read(
    int id,
    char * buffer,
    uint32_t size,
    pid_t caller
)
```

Detaches a slave pseudo-terminal from a master. 

**Parameters**: 

  * **id** The ID of the master pseudo-terminal. 
  * **buffer** The data to read. 
  * **size** The size of the data to read. 
  * **caller** The PID of the process reading from the master. 


**Return**: 0 on success, or -1 on failure. 

### function pty_master_write

```cpp
int pty_master_write(
    int id,
    const char * buffer,
    uint32_t size,
    pid_t caller
)
```

Writes data to the master pseudo-terminal. 

**Parameters**: 

  * **id** The ID of the master pseudo-terminal. 
  * **buffer** The data to write. 
  * **size** The size of the data to write. 
  * **caller** The PID of the process writing to the master. 


**Return**: The number of bytes written, or -1 on failure. 

### function pty_slave_read

```cpp
int pty_slave_read(
    int id,
    char * buffer,
    uint32_t size
)
```

Reads data from the slave pseudo-terminal. 

**Parameters**: 

  * **id** The ID of the slave pseudo-terminal. 
  * **buffer** The buffer to read data into. 
  * **size** The size of the buffer. 


**Return**: The number of bytes read, or -1 on failure. 

### function pty_slave_write

```cpp
int pty_slave_write(
    int id,
    const char * buffer,
    uint32_t size
)
```

Writes data to the slave pseudo-terminal. 

**Parameters**: 

  * **id** The ID of the slave pseudo-terminal. 
  * **buffer** The data to write. 
  * **size** The size of the data to write. 


**Return**: The number of bytes written, or -1 on failure. 

### function pty_process_cleanup

```cpp
void pty_process_cleanup(
    pid_t pid
)
```

Cleans up all pseudo-terminals associated with a process. 

**Parameters**: 

  * **pid** The PID of the process to clean up. 




## Source code

```cpp
#ifndef KERNEL_CORE_PTY_H
#define KERNEL_CORE_PTY_H

#include "../../shared/types.h"

void pty_init(void);

int pty_create(pid_t owner);

int pty_destroy(int id, pid_t caller);

int pty_attach_slave(int id);

int pty_master_read(int id, char* buffer, uint32_t size, pid_t caller);

int pty_master_write(int id, const char* buffer, uint32_t size, pid_t caller);

int pty_slave_read(int id, char* buffer, uint32_t size);

int pty_slave_write(int id, const char* buffer, uint32_t size);

void pty_process_cleanup(pid_t pid);

#endif
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000
