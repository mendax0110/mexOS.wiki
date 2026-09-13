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
| [bool](Classes-structport#variable-id) | **[in_use](Classes-structport#variable-in-use)**  |
| [pid_t](Classes-structport#variable-id) | **[owner](Classes-structport#variable-owner)**  |
| uint32_t | **[id](Classes-structport#variable-id)**  |
| [uint32_t](Classes-structport#variable-id) | **[flags](Classes-structport#variable-flags)**  |
| [struct](Classes-structport#variable-id)[message](Classes-structmessage) * | **[queue](Classes-structport#variable-queue)**  |
| [uint32_t](Classes-structport#variable-id) | **[queue_head](Classes-structport#variable-queue-head)**  |
| [uint32_t](Classes-structport#variable-id) | **[queue_tail](Classes-structport#variable-queue-tail)**  |
| [uint32_t](Classes-structport#variable-id) | **[queue_size](Classes-structport#variable-queue-size)**  |
| [tid_t](Classes-structport#variable-id)[IPC_WAIT_QUEUE_SIZE] | **[waiting_senders](Classes-structport#variable-waiting-senders)**  |
| [uint32_t](Classes-structport#variable-id) | **[waiting_sender_count](Classes-structport#variable-waiting-sender-count)**  |
| [tid_t](Classes-structport#variable-id)[IPC_WAIT_QUEUE_SIZE] | **[waiting_receivers](Classes-structport#variable-waiting-receivers)**  |
| [uint32_t](Classes-structport#variable-id) | **[waiting_receiver_count](Classes-structport#variable-waiting-receiver-count)**  |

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
structmessage * queue;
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

Updated on 2026-09-13 at 15:33:07 +0000