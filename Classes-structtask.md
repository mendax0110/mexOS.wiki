---
title: task
summary: Task structure. 

---

# task



Task structure. 


`#include <sched.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| tid_t | **[id](Classes-structtask#variable-id)**  |
| [pid_t](Classes-structtask#variable-id) | **[pid](Classes-structtask#variable-pid)**  |
| [pid_t](Classes-structtask#variable-id) | **[parent_pid](Classes-structtask#variable-parent-pid)**  |
| [task_state_t](Classes-structtask#variable-id) | **[state](Classes-structtask#variable-state)**  |
| [uint8_t](Classes-structtask#variable-id) | **[priority](Classes-structtask#variable-priority)**  |
| [uint32_t](Classes-structtask#variable-id) | **[age](Classes-structtask#variable-age)**  |
| [uint32_t](Classes-structtask#variable-id) | **[time_slice](Classes-structtask#variable-time-slice)**  |
| [bool](Classes-structtask#variable-id) | **[kernel_mode](Classes-structtask#variable-kernel-mode)**  |
| [uint32_t](Classes-structtask#variable-id) | **[kernel_stack](Classes-structtask#variable-kernel-stack)**  |
| [uint32_t](Classes-structtask#variable-id) | **[kernel_stack_top](Classes-structtask#variable-kernel-stack-top)**  |
| [uint32_t](Classes-structtask#variable-id) | **[user_stack](Classes-structtask#variable-user-stack)**  |
| [uint32_t](Classes-structtask#variable-id) | **[user_stack_top](Classes-structtask#variable-user-stack-top)**  |
| [uint32_t](Classes-structtask#variable-id) | **[user_entry](Classes-structtask#variable-user-entry)**  |
| [uint32_t](Classes-structtask#variable-id) | **[cpu_ticks](Classes-structtask#variable-cpu-ticks)**  |
| [uint32_t](Classes-structtask#variable-id) | **[heap_next](Classes-structtask#variable-heap-next)**  |
| [uint32_t](Classes-structtask#variable-id) | **[window_ticks](Classes-structtask#variable-window-ticks)**  |
| [int32_t](Classes-structtask#variable-id) | **[exit_code](Classes-structtask#variable-exit-code)**  |
| [pid_t](Classes-structtask#variable-id) | **[waiting_for](Classes-structtask#variable-waiting-for)**  |
| [uint32_t](Classes-structtask#variable-id) | **[wake_at_tick](Classes-structtask#variable-wake-at-tick)**  |
| [uint32_t](Classes-structtask#variable-id) | **[exit_tick](Classes-structtask#variable-exit-tick)**  |
| [uint32_t](Classes-structtask#variable-id) | **[uid](Classes-structtask#variable-uid)**  |
| [uint32_t](Classes-structtask#variable-id) | **[gid](Classes-structtask#variable-gid)**  |
| [pid_t](Classes-structtask#variable-id) | **[session_id](Classes-structtask#variable-session-id)**  |
| [pid_t](Classes-structtask#variable-id) | **[process_group](Classes-structtask#variable-process-group)**  |
| [char](Classes-structtask#variable-id)[TASK_CWD_MAX] | **[cwd](Classes-structtask#variable-cwd)**  |
| [uint32_t](Classes-structtask#variable-id) | **[cwd_node](Classes-structtask#variable-cwd-node)**  |
| [uint32_t](Classes-structtask#variable-id) | **[cwd_disk_inode](Classes-structtask#variable-cwd-disk-inode)**  |
| [int](Classes-structtask#variable-id) | **[stdin_pty](Classes-structtask#variable-stdin-pty)**  |
| [int](Classes-structtask#variable-id) | **[stdout_pty](Classes-structtask#variable-stdout-pty)**  |
| [char](Classes-structtask#variable-id)[TASK_NAME_MAX] | **[name](Classes-structtask#variable-name)**  |
| [struct](Classes-structtask#variable-id)[task_context](Classes-structtask__context) | **[context](Classes-structtask#variable-context)**  |
| [struct](Classes-structtask#variable-id)[task](Classes-structtask) * | **[next](Classes-structtask#variable-next)**  |

## Public Attributes Documentation

### variable id

```cpp
tid_t id;
```


### variable pid

```cpp
pid_t pid;
```


### variable parent_pid

```cpp
pid_t parent_pid;
```


### variable state

```cpp
task_state_t state;
```


### variable priority

```cpp
uint8_t priority;
```


### variable age

```cpp
uint32_t age;
```


### variable time_slice

```cpp
uint32_t time_slice;
```


### variable kernel_mode

```cpp
bool kernel_mode;
```


### variable kernel_stack

```cpp
uint32_t kernel_stack;
```


### variable kernel_stack_top

```cpp
uint32_t kernel_stack_top;
```


### variable user_stack

```cpp
uint32_t user_stack;
```


### variable user_stack_top

```cpp
uint32_t user_stack_top;
```


### variable user_entry

```cpp
uint32_t user_entry;
```


### variable cpu_ticks

```cpp
uint32_t cpu_ticks;
```


### variable heap_next

```cpp
uint32_t heap_next;
```


### variable window_ticks

```cpp
uint32_t window_ticks;
```


### variable exit_code

```cpp
int32_t exit_code;
```


### variable waiting_for

```cpp
pid_t waiting_for;
```


### variable wake_at_tick

```cpp
uint32_t wake_at_tick;
```


### variable exit_tick

```cpp
uint32_t exit_tick;
```


### variable uid

```cpp
uint32_t uid;
```


### variable gid

```cpp
uint32_t gid;
```


### variable session_id

```cpp
pid_t session_id;
```


### variable process_group

```cpp
pid_t process_group;
```


### variable cwd

```cpp
char[TASK_CWD_MAX] cwd;
```


### variable cwd_node

```cpp
uint32_t cwd_node;
```


### variable cwd_disk_inode

```cpp
uint32_t cwd_disk_inode;
```


### variable stdin_pty

```cpp
int stdin_pty;
```


### variable stdout_pty

```cpp
int stdout_pty;
```


### variable name

```cpp
char[TASK_NAME_MAX] name;
```


### variable context

```cpp
structtask_context context;
```


### variable next

```cpp
structtask * next;
```


-------------------------------

Updated on 2026-09-19 at 13:49:23 +0000