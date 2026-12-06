---
title: port
summary: IPC port structure. 

---

# port



IPC port structure. 


`#include <ipc.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[in_use](Classes/structport#variable-in-use)**  |
| pid_t | **[owner](Classes/structport#variable-owner)**  |
| uint32_t | **[id](Classes/structport#variable-id)**  |
| uint32_t | **[flags](Classes/structport#variable-flags)**  |
| struct [message](Classes/structmessage) * | **[queue](Classes/structport#variable-queue)**  |
| uint32_t | **[queue_head](Classes/structport#variable-queue-head)**  |
| uint32_t | **[queue_tail](Classes/structport#variable-queue-tail)**  |
| uint32_t | **[queue_size](Classes/structport#variable-queue-size)**  |
| tid_t[IPC_WAIT_QUEUE_SIZE] | **[waiting_senders](Classes/structport#variable-waiting-senders)**  |
| uint32_t | **[waiting_sender_count](Classes/structport#variable-waiting-sender-count)**  |
| tid_t[IPC_WAIT_QUEUE_SIZE] | **[waiting_receivers](Classes/structport#variable-waiting-receivers)**  |
| uint32_t | **[waiting_receiver_count](Classes/structport#variable-waiting-receiver-count)**  |

## Public Attributes Documentation

### variable in_use

```cpp
bool in_use;
```


### variable owner

```cpp
pid_t owner;
```


### variable id

```cpp
uint32_t id;
```


### variable flags

```cpp
uint32_t flags;
```


### variable queue

```cpp
struct message * queue;
```


### variable queue_head

```cpp
uint32_t queue_head;
```


### variable queue_tail

```cpp
uint32_t queue_tail;
```


### variable queue_size

```cpp
uint32_t queue_size;
```


### variable waiting_senders

```cpp
tid_t[IPC_WAIT_QUEUE_SIZE] waiting_senders;
```


### variable waiting_sender_count

```cpp
uint32_t waiting_sender_count;
```


### variable waiting_receivers

```cpp
tid_t[IPC_WAIT_QUEUE_SIZE] waiting_receivers;
```


### variable waiting_receiver_count

```cpp
uint32_t waiting_receiver_count;
```


-------------------------------

Updated on 2026-12-06 at 12:55:28 +0000