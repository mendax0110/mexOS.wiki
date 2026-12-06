---
title: kernel/ipc/ipc.h

---

# kernel/ipc/ipc.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[message](Classes/structmessage)** <br>IPC message structure.  |
| struct | **[port](Classes/structport)** <br>IPC port structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[ipc_init](Files/ipc_8h#function-ipc-init)**(void )<br>Initialize the IPC subsystem.  |
| int | **[port_create](Files/ipc_8h#function-port-create)**(pid_t owner)<br>Create a new IPC port.  |
| int | **[port_destroy](Files/ipc_8h#function-port-destroy)**(int port_id)<br>Destroy an IPC port.  |
| int | **[msg_send](Files/ipc_8h#function-msg-send)**(int port_id, struct [message](Classes/structmessage) * msg, uint32_t flags)<br>Send a message to an IPC port.  |
| int | **[msg_receive](Files/ipc_8h#function-msg-receive)**(int port_id, struct [message](Classes/structmessage) * msg, uint32_t flags)<br>Receive a message from an IPC port.  |
| int | **[msg_reply](Files/ipc_8h#function-msg-reply)**(pid_t dest, struct [message](Classes/structmessage) * msg)<br>Reply to a received message.  |
| bool | **[port_owned_by](Files/ipc_8h#function-port-owned-by)**(int port_id, pid_t pid)<br>Helper to check if a given port is owned by a specific process.  |
| void | **[ipc_process_cleanup](Files/ipc_8h#function-ipc-process-cleanup)**(pid_t pid)<br>Performs process cleanup of a given process.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[MSG_SEND](Files/ipc_8h#define-msg-send)** <br>IPC message types.  |
|  | **[MSG_RECEIVE](Files/ipc_8h#define-msg-receive)**  |
|  | **[MSG_REPLY](Files/ipc_8h#define-msg-reply)**  |
|  | **[MSG_NOTIFY](Files/ipc_8h#define-msg-notify)**  |
|  | **[IPC_BLOCK](Files/ipc_8h#define-ipc-block)**  |
|  | **[IPC_NONBLOCK](Files/ipc_8h#define-ipc-nonblock)**  |
|  | **[IPC_WAIT_QUEUE_SIZE](Files/ipc_8h#define-ipc-wait-queue-size)**  |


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




## Macros Documentation

### define MSG_SEND

```cpp
#define MSG_SEND 0
```

IPC message types. 

### define MSG_RECEIVE

```cpp
#define MSG_RECEIVE 1
```


### define MSG_REPLY

```cpp
#define MSG_REPLY 2
```


### define MSG_NOTIFY

```cpp
#define MSG_NOTIFY 3
```


### define IPC_BLOCK

```cpp
#define IPC_BLOCK 0x01
```


### define IPC_NONBLOCK

```cpp
#define IPC_NONBLOCK 0x02
```


### define IPC_WAIT_QUEUE_SIZE

```cpp
#define IPC_WAIT_QUEUE_SIZE 8
```


## Source code

```cpp
#ifndef KERNEL_IPC_H
#define KERNEL_IPC_H

#include "../../shared/types.h"
#include "include/config.h"

#define MSG_SEND     0
#define MSG_RECEIVE  1
#define MSG_REPLY    2
#define MSG_NOTIFY   3

#define IPC_BLOCK    0x01
#define IPC_NONBLOCK 0x02

struct message
{
    pid_t   sender;
    pid_t   receiver;
    uint32_t type;
    uint32_t len;
    uint8_t  data[MAX_MSG_SIZE];
};

#define IPC_WAIT_QUEUE_SIZE 8

struct port
{
    bool     in_use;
    pid_t    owner;
    uint32_t id;
    uint32_t flags;
    struct message* queue;
    uint32_t queue_head;
    uint32_t queue_tail;
    uint32_t queue_size;
    tid_t waiting_senders[IPC_WAIT_QUEUE_SIZE];
    uint32_t waiting_sender_count;
    tid_t waiting_receivers[IPC_WAIT_QUEUE_SIZE];
    uint32_t waiting_receiver_count;
};

void ipc_init(void);

int port_create(pid_t owner);

int port_destroy(int port_id);

int msg_send(int port_id, struct message* msg, uint32_t flags);

int msg_receive(int port_id, struct message* msg, uint32_t flags);

int msg_reply(pid_t dest, struct message* msg);

bool port_owned_by(int port_id, pid_t pid);

void ipc_process_cleanup(pid_t pid);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:40:46 +0000
