---
title: kernel/core/pty.c

---

# kernel/core/pty.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[byte_ring](Classes/structbyte__ring)** <br>Ring buffer structure for pseudo-terminal input/output.  |
| struct | **[pty](Classes/structpty)** <br>Pseudo-terminal structure representing a master-slave pair.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[ring_write](Files/pty_8c#function-ring-write)**(struct [byte_ring](Classes/structbyte__ring) * ring, const char * data, const uint32_t size) |
| int | **[ring_read](Files/pty_8c#function-ring-read)**(struct [byte_ring](Classes/structbyte__ring) * ring, char * data, const uint32_t size) |
| void | **[pty_init](Files/pty_8c#function-pty-init)**(void )<br>Initializes the pseudo-terminal subsystem.  |
| int | **[pty_create](Files/pty_8c#function-pty-create)**(pid_t owner)<br>Creates a new pseudo-terminal.  |
| int | **[pty_destroy](Files/pty_8c#function-pty-destroy)**(int id, pid_t caller)<br>Destroys a pseudo-terminal.  |
| int | **[pty_attach_slave](Files/pty_8c#function-pty-attach-slave)**(int id)<br>Attaches a slave pseudo-terminal to a master.  |
| int | **[pty_master_read](Files/pty_8c#function-pty-master-read)**(int id, char * buffer, uint32_t size, pid_t caller)<br>Detaches a slave pseudo-terminal from a master.  |
| int | **[pty_master_write](Files/pty_8c#function-pty-master-write)**(int id, const char * buffer, uint32_t size, pid_t caller)<br>Writes data to the master pseudo-terminal.  |
| int | **[pty_slave_read](Files/pty_8c#function-pty-slave-read)**(int id, char * buffer, uint32_t size)<br>Reads data from the slave pseudo-terminal.  |
| int | **[pty_slave_write](Files/pty_8c#function-pty-slave-write)**(int id, const char * buffer, uint32_t size)<br>Writes data to the slave pseudo-terminal.  |
| void | **[pty_process_cleanup](Files/pty_8c#function-pty-process-cleanup)**(pid_t pid)<br>Cleans up all pseudo-terminals associated with a process.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [pty](Classes/structpty)[PTY_MAX] | **[ptys](Files/pty_8c#variable-ptys)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PTY_MAX](Files/pty_8c#define-pty-max)**  |
|  | **[PTY_BUFFER_SIZE](Files/pty_8c#define-pty-buffer-size)**  |


## Functions Documentation

### function ring_write

```cpp
static int ring_write(
    struct byte_ring * ring,
    const char * data,
    const uint32_t size
)
```


### function ring_read

```cpp
static int ring_read(
    struct byte_ring * ring,
    char * data,
    const uint32_t size
)
```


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



## Attributes Documentation

### variable ptys

```cpp
static struct pty[PTY_MAX] ptys;
```



## Macros Documentation

### define PTY_MAX

```cpp
#define PTY_MAX 8
```


### define PTY_BUFFER_SIZE

```cpp
#define PTY_BUFFER_SIZE 2048
```


## Source code

```cpp
#include "pty.h"
#include "sched/sched.h"
#include "lib/string.h"

#define PTY_MAX 8
#define PTY_BUFFER_SIZE 2048

struct byte_ring
{
    char data[PTY_BUFFER_SIZE];
    uint32_t head;
    uint32_t tail;
};

struct pty
{
    bool used;
    pid_t owner;
    struct byte_ring input;
    struct byte_ring output;
};

static struct pty ptys[PTY_MAX];

static int ring_write(struct byte_ring* ring, const char* data, const uint32_t size)
{
    uint32_t written = 0;
    while (written < size)
    {
        const uint32_t next = (ring->tail + 1U) % PTY_BUFFER_SIZE;
        if (next == ring->head)
        {
            break;
        }
        ring->data[ring->tail] = data[written++];
        ring->tail = next;
    }
    return (int)written;
}

static int ring_read(struct byte_ring* ring, char* data, const uint32_t size)
{
    uint32_t read_count = 0;
    while (read_count < size && ring->head != ring->tail)
    {
        data[read_count++] = ring->data[ring->head];
        ring->head = (ring->head + 1U) % PTY_BUFFER_SIZE;
    }
    return (int)read_count;
}

void pty_init(void)
{
    memset(ptys, 0, sizeof(ptys));
}

int pty_create(const pid_t owner)
{
    for (int i = 0; i < PTY_MAX; i++)
    {
        if (!ptys[i].used)
        {
            memset(&ptys[i], 0, sizeof(ptys[i]));
            ptys[i].used = true;
            ptys[i].owner = owner;
            return i;
        }
    }
    return -1;
}

int pty_destroy(const int id, const pid_t caller)
{
    if (id < 0 || id >= PTY_MAX || !ptys[id].used || ptys[id].owner != caller)
    {
        return -1;
    }
    memset(&ptys[id], 0, sizeof(ptys[id]));
    return 0;
}

int pty_attach_slave(const int id)
{
    struct task* task = sched_get_current();
    if (!task || id < 0 || id >= PTY_MAX || !ptys[id].used)
    {
        return -1;
    }
    task->stdin_pty = id;
    task->stdout_pty = id;
    task->session_id = ptys[id].owner;
    task->process_group = task->pid;
    return 0;
}

int pty_master_read(const int id, char* buffer, const uint32_t size, const pid_t caller)
{
    if (id < 0 || id >= PTY_MAX || !ptys[id].used || ptys[id].owner != caller || !buffer)
    {
        return -1;
    }
    return ring_read(&ptys[id].output, buffer, size);
}

int pty_master_write(const int id, const char* buffer, const uint32_t size, const pid_t caller)
{
    if (id < 0 || id >= PTY_MAX || !ptys[id].used || ptys[id].owner != caller || !buffer)
    {
        return -1;
    }
    return ring_write(&ptys[id].input, buffer, size);
}

int pty_slave_read(const int id, char* buffer, const uint32_t size)
{
    if (id < 0 || id >= PTY_MAX || !ptys[id].used || !buffer || size == 0)
    {
        return -1;
    }
    int result = 0;
    while (result == 0)
    {
        result = ring_read(&ptys[id].input, buffer, size);
        if (result == 0)
        {
            sched_yield();
        }
    }
    return result;
}

int pty_slave_write(const int id, const char* buffer, const uint32_t size)
{
    if (id < 0 || id >= PTY_MAX || !ptys[id].used || !buffer)
    {
        return -1;
    }
    uint32_t total = 0;
    while (total < size)
    {
        const int written = ring_write(&ptys[id].output, buffer + total, size - total);
        if (written <= 0)
        {
            sched_yield();
            continue;
        }
        total += (uint32_t)written;
    }
    return (int)total;
}

void pty_process_cleanup(const pid_t pid)
{
    for (int i = 0; i < PTY_MAX; i++)
    {
        if (ptys[i].used && ptys[i].owner == pid)
        {
            memset(&ptys[i], 0, sizeof(ptys[i]));
        }
    }
}
```


-------------------------------

Updated on 2026-11-01 at 19:06:38 +0000
