---
title: message
summary: IPC message structure. 

---

# message



IPC message structure.  [More...](#detailed-description)


`#include <ipc.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| pid_t | **[sender](Classes/structmessage#variable-sender)**  |
| pid_t | **[receiver](Classes/structmessage#variable-receiver)**  |
| uint32_t | **[type](Classes/structmessage#variable-type)**  |
| uint32_t | **[len](Classes/structmessage#variable-len)**  |
| uint8_t[MAX_MSG_SIZE] | **[data](Classes/structmessage#variable-data)**  |

## Detailed Description

```cpp
struct message;
```

IPC message structure. 

IPC message structure for user-space. 

## Public Attributes Documentation

### variable sender

```cpp
pid_t sender;
```


### variable receiver

```cpp
pid_t receiver;
```


### variable type

```cpp
uint32_t type;
```


### variable len

```cpp
uint32_t len;
```


### variable data

```cpp
uint8_t[MAX_MSG_SIZE] data;
```


-------------------------------

Updated on 2026-10-22 at 18:46:14 +0000