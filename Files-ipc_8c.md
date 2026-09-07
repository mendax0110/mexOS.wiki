---
title: kernel/ipc/ipc.c

---

# kernel/ipc/ipc.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[ipc_init](Files-ipc_8c#function-ipc-init)**(void )<br>Initialize the IPC subsystem.  |
| int | **[port_create](Files-ipc_8c#function-port-create)**(pid_t owner)<br>Create a new IPC port.  |
| int | **[port_destroy](Files-ipc_8c#function-port-destroy)**(int port_id)<br>Destroy an IPC port.  |
| int | **[msg_send](Files-ipc_8c#function-msg-send)**(int port_id, struct [message](Classes-structmessage) * msg, uint32_t flags)<br>Send a message to an IPC port.  |
| int | **[msg_receive](Files-ipc_8c#function-msg-receive)**(int port_id, struct [message](Classes-structmessage) * msg, uint32_t flags)<br>Receive a message from an IPC port.  |
| int | **[msg_reply](Files-ipc_8c#function-msg-reply)**(pid_t dest, struct [message](Classes-structmessage) * msg)<br>Reply to a received message.  |
| bool | **[port_owned_by](Files-ipc_8c#function-port-owned-by)**(int port_id, pid_t pid)<br>Helper to check if a given port is owned by a specific process.  |
| void | **[ipc_process_cleanup](Files-ipc_8c#function-ipc-process-cleanup)**(pid_t pid)<br>Performs process cleanup of a given process.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [port](Classes-structport)[MAX_PORTS] | **[ports](Files-ipc_8c#variable-ports)**  |
| uint32_t | **[port_count](Files-ipc_8c#variable-port-count)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[MSG_QUEUE_SIZE](Files-ipc_8c#define-msg-queue-size)**  |


## Functions Documentation

### function ipc_init

```cpp
void ipc_init(
    void 
)
```

Initialize the IPC subsystem. 

### function port_create

```cpp
int port_create(
    pid_t owner
)
```

Create a new IPC port. 

**Parameters**: 

  * **owner** The PID of the port owner 


**Return**: The port ID on success, -1 on failure 

### function port_destroy

```cpp
int port_destroy(
    int port_id
)
```

Destroy an IPC port. 

**Parameters**: 

  * **port_id** The ID of the port to destroy 


**Return**: 0 on success, -1 on failure 

### function msg_send

```cpp
int msg_send(
    int port_id,
    struct message * msg,
    uint32_t flags
)
```

Send a message to an IPC port. 

**Parameters**: 

  * **port_id** The ID of the destination port 
  * **msg** Pointer to the message to send 
  * **flags** Message sending flags 


**Return**: 0 on success, -1 on failure 

### function msg_receive

```cpp
int msg_receive(
    int port_id,
    struct message * msg,
    uint32_t flags
)
```

Receive a message from an IPC port. 

**Parameters**: 

  * **port_id** The ID of the port to receive from 
  * **msg** Pointer to the message structure to fill 
  * **flags** Message receiving flags 


**Return**: 0 on success, -1 on failure 

### function msg_reply

```cpp
int msg_reply(
    pid_t dest,
    struct message * msg
)
```

Reply to a received message. 

**Parameters**: 

  * **dest** The PID of the message sender 
  * **msg** Pointer to the reply message 


**Return**: 0 on success, -1 on failure 

### function port_owned_by

```cpp
bool port_owned_by(
    int port_id,
    pid_t pid
)
```

Helper to check if a given port is owned by a specific process. 

**Parameters**: 

  * **port_id** The port to check 
  * **pid** The process ID to check against 


**Return**: true if the port is owned by the process, false otherwise 

### function ipc_process_cleanup

```cpp
void ipc_process_cleanup(
    pid_t pid
)
```

Performs process cleanup of a given process. 

**Parameters**: 

  * **pid** The process to clean up 



## Attributes Documentation

### variable ports

```cpp
static struct port[MAX_PORTS] ports;
```


### variable port_count

```cpp
static uint32_t port_count = 0;
```



## Macros Documentation

### define MSG_QUEUE_SIZE

```cpp
#define MSG_QUEUE_SIZE 16
```


## Source code

```cpp
#include "ipc.h"
#include "mm/heap.h"
#include "lib/string.h"
#include "sched/sched.h"

#define MSG_QUEUE_SIZE 16

static struct port ports[MAX_PORTS];
static uint32_t port_count = 0;

void ipc_init(void)
{
    memset(ports, 0, sizeof(ports));
    port_count = 0;
}

int port_create(const pid_t owner)
{
    if (port_count >= MAX_PORTS) return -1;

    for (uint32_t i = 0; i < MAX_PORTS; i++)
    {
        if (!ports[i].in_use)
        {
            ports[i].in_use  = true;
            ports[i].owner   = owner;
            ports[i].id      = i;
            ports[i].flags   = 0;
            ports[i].queue   = (struct message*)kmalloc(sizeof(struct message) * MSG_QUEUE_SIZE);
            if (!ports[i].queue) return -1;
            memset(ports[i].queue, 0, sizeof(struct message) * MSG_QUEUE_SIZE);
            ports[i].queue_head = 0;
            ports[i].queue_tail = 0;
            ports[i].queue_size = MSG_QUEUE_SIZE;
            memset(ports[i].waiting_senders,   0, sizeof(ports[i].waiting_senders));
            memset(ports[i].waiting_receivers, 0, sizeof(ports[i].waiting_receivers));
            ports[i].waiting_sender_count   = 0;
            ports[i].waiting_receiver_count = 0;
            port_count++;
            return (int)i;
        }
    }
    return -1;
}

int port_destroy(const int port_id)
{
    if (port_id < 0 || (uint32_t)port_id >= MAX_PORTS) return -1;
    if (!ports[port_id].in_use) return -1;

    for (uint32_t i = 0; i < ports[port_id].waiting_sender_count; i++)
    {
        sched_unblock(ports[port_id].waiting_senders[i]);
    }
    for (uint32_t i = 0; i < ports[port_id].waiting_receiver_count; i++)
    {
        sched_unblock(ports[port_id].waiting_receivers[i]);
    }

    if (ports[port_id].queue)
    {
        kfree(ports[port_id].queue);
    }
    memset(&ports[port_id], 0, sizeof(struct port));
    port_count--;
    return 0;
}

int msg_send(const int port_id, struct message* msg, const uint32_t flags)
{
    if (port_id < 0 || (uint32_t)port_id >= MAX_PORTS) return -1;
    if (!ports[port_id].in_use) return -1;
    if (!msg) return -1;

    struct port* p = &ports[port_id];

    while (1)
    {
        if (!p->in_use) return -1;

        const uint32_t next_tail = (p->queue_tail + 1) % p->queue_size;

        if (next_tail == p->queue_head)
        {
            if (flags & IPC_NONBLOCK) return -1;

            struct task* current = sched_get_current();
            if (!current) return -1;
            if (p->waiting_sender_count < IPC_WAIT_QUEUE_SIZE)
            {
                p->waiting_senders[p->waiting_sender_count++] = current->id;
            }
            sched_block(BLOCK_WAITING);
            continue;
        }

        memcpy(&p->queue[p->queue_tail], msg, sizeof(struct message));
        p->queue_tail = next_tail;

        if (p->waiting_receiver_count > 0)
        {
            sched_unblock(p->waiting_receivers[0]);
            p->waiting_receiver_count--;
            for (uint32_t i = 0; i < p->waiting_receiver_count; i++)
            {
                p->waiting_receivers[i] = p->waiting_receivers[i + 1];
            }
        }

        return 0;
    }
}

int msg_receive(const int port_id, struct message* msg, const uint32_t flags)
{
    if (port_id < 0 || (uint32_t)port_id >= MAX_PORTS) return -1;
    if (!ports[port_id].in_use) return -1;
    if (!msg) return -1;

    struct port* p = &ports[port_id];

    while (1)
    {
        if (!p->in_use) return -1;

        if (p->queue_head == p->queue_tail)
        {
            if (flags & IPC_NONBLOCK) return -1;

            struct task* current = sched_get_current();
            if (!current) return -1;
            if (p->waiting_receiver_count < IPC_WAIT_QUEUE_SIZE)
            {
                p->waiting_receivers[p->waiting_receiver_count++] = current->id;
            }
            sched_block(BLOCK_WAITING);
            continue;
        }

        memcpy(msg, &p->queue[p->queue_head], sizeof(struct message));
        p->queue_head = (p->queue_head + 1) % p->queue_size;

        if (p->waiting_sender_count > 0)
        {
            sched_unblock(p->waiting_senders[0]);
            p->waiting_sender_count--;
            for (uint32_t i = 0; i < p->waiting_sender_count; i++)
            {
                p->waiting_senders[i] = p->waiting_senders[i + 1];
            }
        }

        return 0;
    }
}

int msg_reply(const pid_t dest, struct message* msg)
{
    for (uint32_t i = 0; i < MAX_PORTS; i++)
    {
        if (ports[i].in_use && ports[i].owner == dest)
        {
            return msg_send((int)i, msg, IPC_NONBLOCK);
        }
    }
    return -1;
}

bool port_owned_by(const int port_id, const pid_t pid)
{
    return port_id >= 0 && (uint32_t)port_id < MAX_PORTS &&
           ports[port_id].in_use && ports[port_id].owner == pid;
}

void ipc_process_cleanup(const pid_t pid)
{
    for (uint32_t i = 0; i < MAX_PORTS; i++)
    {
        if (ports[i].in_use && ports[i].owner == pid)
        {
            port_destroy((int)i);
        }
    }
}
```


-------------------------------

Updated on 2026-09-07 at 20:27:31 +0000
