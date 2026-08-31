---
title: kernel/sched/sched.h

---

# kernel/sched/sched.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[task_context](Classes/structtask__context)** <br>Task context structure for context switching.  |
| struct | **[iret_frame](Classes/structiret__frame)** <br>Interrupt stack frame pushed by CPU on interrupt/exception.  |
| struct | **[task](Classes/structtask)** <br>Task structure.  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[PACKED](Files/sched_8h#enum-packed)** { TASK_RUNNING = 0, TASK_READY = 1, TASK_BLOCKED = 2, TASK_ZOMBIE = 3, BLOCK_WAITING = 0, BLOCK_SLEEPING = 1, BLOCK_IO = 2} |
| enum| **[PACKED](Files/sched_8h#enum-packed)** { TASK_RUNNING = 0, TASK_READY = 1, TASK_BLOCKED = 2, TASK_ZOMBIE = 3, BLOCK_WAITING = 0, BLOCK_SLEEPING = 1, BLOCK_IO = 2} |
| enum| **[priority](Files/sched_8h#enum-priority)** { TASK_PRIORITY_HIGH = 0, TASK_PRIORITY_NORMAL = 1, TASK_PRIORITY_LOW = 2}<br>Task priority levels.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| const char * | **[task_state_to_string](Files/sched_8h#function-task-state-to-string)**(task_state_t state)<br>Convert task state to string.  |
| const char * | **[task_priority_to_string](Files/sched_8h#function-task-priority-to-string)**(uint8_t priority)<br>Convert task priority to string.  |
| void | **[sched_init](Files/sched_8h#function-sched-init)**(void )<br>Initialize the scheduler.  |
| struct [task](Classes/structtask) * | **[task_create](Files/sched_8h#function-task-create)**(void(*)(void) entry, uint8_t priority, bool kernel_mode)<br>Create a new task.  |
| struct [task](Classes/structtask) * | **[task_create_user](Files/sched_8h#function-task-create-user)**(uint32_t entry_point, uint8_t priority)<br>Create a new user-mode task from an ELF entry point.  |
| void | **[task_destroy](Files/sched_8h#function-task-destroy)**(tid_t id)<br>Destroy a task.  |
| void | **[task_exit](Files/sched_8h#function-task-exit)**(tid_t id, int32_t exit_code)<br>Exit a task and set it to zombie state.  |
| pid_t | **[task_fork](Files/sched_8h#function-task-fork)**(struct [registers](Classes/structregisters) * regs)<br>Fork the current task.  |
| pid_t | **[task_wait](Files/sched_8h#function-task-wait)**(pid_t pid, int32_t * status)<br>Wait for a child task to exit.  |
| pid_t | **[task_wait_ex](Files/sched_8h#function-task-wait-ex)**(pid_t pid, int32_t * status, bool nohang)<br>Wait for a child without necessarily blocking.  |
| int | **[task_kill](Files/sched_8h#function-task-kill)**(pid_t pid, int32_t status)<br>Terminate another task.  |
| struct [task](Classes/structtask) * | **[task_find](Files/sched_8h#function-task-find)**(pid_t pid)<br>Find a task by PID.  |
| void | **[schedule](Files/sched_8h#function-schedule)**(void )<br>Schedule the next task to run.  |
| void | **[sched_yield](Files/sched_8h#function-sched-yield)**(void )<br>Yield the CPU to allow other tasks to run.  |
| void | **[sched_tick](Files/sched_8h#function-sched-tick)**(void )<br>Handle a scheduler tick.  |
| struct [task](Classes/structtask) * | **[sched_get_current](Files/sched_8h#function-sched-get-current)**(void )<br>Get the currently running task.  |
| void | **[sched_block](Files/sched_8h#function-sched-block)**(block_reason_t reason)<br>Block the current task for a specified reason.  |
| void | **[sched_unblock](Files/sched_8h#function-sched-unblock)**(tid_t id)<br>Unblock a task by its ID.  |
| void | **[sched_sleep](Files/sched_8h#function-sched-sleep)**(uint32_t ticks)<br>Put the current task to sleep for a specified number of ticks.  |
| void | **[sched_reap_zombies](Files/sched_8h#function-sched-reap-zombies)**(void )<br>Reap zombie tasks and free their resources.  |
| void | **[switch_context](Files/sched_8h#function-switch-context)**(struct [task_context](Classes/structtask__context) * old, struct [task_context](Classes/structtask__context) * new_ctx)<br>Switch context between two tasks.  |
| void | **[enter_usermode](Files/sched_8h#function-enter-usermode)**(uint32_t entry, uint32_t user_stack, uint32_t cs, uint32_t ds)<br>Enter user mode.  |
| struct [task](Classes/structtask) * | **[sched_get_task_list](Files/sched_8h#function-sched-get-task-list)**(void )<br>Get the list of all tasks.  |
| struct [task](Classes/structtask) * | **[sched_get_idle_task](Files/sched_8h#function-sched-get-idle-task)**(void )<br>Get the idle task.  |
| uint32_t | **[sched_get_total_ticks](Files/sched_8h#function-sched-get-total-ticks)**(void )<br>Get the total number of CPU ticks since boot.  |
| uint32_t | **[sched_get_window_ticks](Files/sched_8h#function-sched-get-window-ticks)**(void )<br>Get the number of ticks elapsed in the current CPU stats.  |
| void | **[sched_set_reaper](Files/sched_8h#function-sched-set-reaper)**(pid_t pid)<br>Select the user-space process that adopts orphaned children.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[TASK_STATES](Files/sched_8h#define-task-states)** <br>Macro to define task states and their string representations.  |
|  | **[TASK_PRIORITIES](Files/sched_8h#define-task-priorities)** <br>Macro to define task priorities and their string representations.  |
|  | **[USER_CS_SEL](Files/sched_8h#define-user-cs-sel)** <br>Segment selectors for user mode.  |
|  | **[USER_DS_SEL](Files/sched_8h#define-user-ds-sel)**  |
|  | **[ZOMBIE_REAP_GRACE_TICKS](Files/sched_8h#define-zombie-reap-grace-ticks)** <br>Time in ticks to keep zombie tasks before reaping.  |
|  | **[CPU_STATS_WINDOW_TICKS](Files/sched_8h#define-cpu-stats-window-ticks)** <br>Number of ticks in a CPU usage sampling window.  |
|  | **[TASK_CWD_MAX](Files/sched_8h#define-task-cwd-max)**  |
|  | **[TASK_PTY_NONE](Files/sched_8h#define-task-pty-none)**  |
|  | **[TASK_NAME_MAX](Files/sched_8h#define-task-name-max)**  |

## Types Documentation

### enum PACKED

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TASK_RUNNING | 0|   |
| TASK_READY | 1|   |
| TASK_BLOCKED | 2|   |
| TASK_ZOMBIE | 3|   |
| BLOCK_WAITING | 0|   |
| BLOCK_SLEEPING | 1|   |
| BLOCK_IO | 2|   |




### enum PACKED

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TASK_RUNNING | 0|   |
| TASK_READY | 1|   |
| TASK_BLOCKED | 2|   |
| TASK_ZOMBIE | 3|   |
| BLOCK_WAITING | 0|   |
| BLOCK_SLEEPING | 1|   |
| BLOCK_IO | 2|   |




### enum priority

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TASK_PRIORITY_HIGH | 0|   |
| TASK_PRIORITY_NORMAL | 1|   |
| TASK_PRIORITY_LOW | 2|   |



Task priority levels. 


## Functions Documentation

### function task_state_to_string

```cpp
const char * task_state_to_string(
    task_state_t state
)
```

Convert task state to string. 

**Parameters**: 

  * **state** The task state 


**Return**: String representation of the task state 

### function task_priority_to_string

```cpp
const char * task_priority_to_string(
    uint8_t priority
)
```

Convert task priority to string. 

**Parameters**: 

  * **priority** The task priority 


**Return**: String representation of the task priority 

### function sched_init

```cpp
void sched_init(
    void 
)
```

Initialize the scheduler. 

### function task_create

```cpp
struct task * task_create(
    void(*)(void) entry,
    uint8_t priority,
    bool kernel_mode
)
```

Create a new task. 

**Parameters**: 

  * **entry** Pointer to the task entry function 
  * **priority** Task priority 
  * **kernel_mode** True if the task runs in kernel mode, false for user mode 


**Return**: Pointer to the created task, or NULL on failure 

### function task_create_user

```cpp
struct task * task_create_user(
    uint32_t entry_point,
    uint8_t priority
)
```

Create a new user-mode task from an ELF entry point. 

**Parameters**: 

  * **entry_point** The user-space entry point address (from ELF) 
  * **priority** Task priority 


**Return**: Pointer to the created task, or NULL on failure 

### function task_destroy

```cpp
void task_destroy(
    tid_t id
)
```

Destroy a task. 

**Parameters**: 

  * **id** The task ID to destroy 


### function task_exit

```cpp
void task_exit(
    tid_t id,
    int32_t exit_code
)
```

Exit a task and set it to zombie state. 

**Parameters**: 

  * **id** The task ID to exit 
  * **exit_code** The exit code 


### function task_fork

```cpp
pid_t task_fork(
    struct registers * regs
)
```

Fork the current task. 

**Return**: Child PID in parent, 0 in child, -1 on error 

### function task_wait

```cpp
pid_t task_wait(
    pid_t pid,
    int32_t * status
)
```

Wait for a child task to exit. 

**Parameters**: 

  * **pid** The child PID to wait for, or -1 for any child 
  * **status** Pointer to store exit status 


**Return**: PID of exited child, or -1 on error 

### function task_wait_ex

```cpp
pid_t task_wait_ex(
    pid_t pid,
    int32_t * status,
    bool nohang
)
```

Wait for a child without necessarily blocking. 

**Parameters**: 

  * **pid** Child PID, or -1 for any child 
  * **status** Exit status destination 
  * **nohang** Return immediately when no child has exited 


### function task_kill

```cpp
int task_kill(
    pid_t pid,
    int32_t status
)
```

Terminate another task. 

### function task_find

```cpp
struct task * task_find(
    pid_t pid
)
```

Find a task by PID. 

**Parameters**: 

  * **pid** The PID to search for 


**Return**: Pointer to the task, or NULL if not found 

### function schedule

```cpp
void schedule(
    void 
)
```

Schedule the next task to run. 

### function sched_yield

```cpp
void sched_yield(
    void 
)
```

Yield the CPU to allow other tasks to run. 

### function sched_tick

```cpp
void sched_tick(
    void 
)
```

Handle a scheduler tick. 

### function sched_get_current

```cpp
struct task * sched_get_current(
    void 
)
```

Get the currently running task. 

**Return**: Pointer to the current task 

### function sched_block

```cpp
void sched_block(
    block_reason_t reason
)
```

Block the current task for a specified reason. 

**Parameters**: 

  * **reason** The reason code for blocking 


### function sched_unblock

```cpp
void sched_unblock(
    tid_t id
)
```

Unblock a task by its ID. 

**Parameters**: 

  * **id** The task ID to unblock 


### function sched_sleep

```cpp
void sched_sleep(
    uint32_t ticks
)
```

Put the current task to sleep for a specified number of ticks. 

**Parameters**: 

  * **ticks** The number of ticks to sleep 


### function sched_reap_zombies

```cpp
void sched_reap_zombies(
    void 
)
```

Reap zombie tasks and free their resources. 

### function switch_context

```cpp
void switch_context(
    struct task_context * old,
    struct task_context * new_ctx
)
```

Switch context between two tasks. 

**Parameters**: 

  * **old** Pointer to the old task context 
  * **new_ctx** Pointer to the new task context 


### function enter_usermode

```cpp
void enter_usermode(
    uint32_t entry,
    uint32_t user_stack,
    uint32_t cs,
    uint32_t ds
)
```

Enter user mode. 

**Parameters**: 

  * **entry** User-space entry point (EIP) 
  * **user_stack** User-space stack pointer (ESP) 
  * **cs** User code segment selector 
  * **ds** User data segment selector 


### function sched_get_task_list

```cpp
struct task * sched_get_task_list(
    void 
)
```

Get the list of all tasks. 

**Return**: Pointer to the head of the task list 

### function sched_get_idle_task

```cpp
struct task * sched_get_idle_task(
    void 
)
```

Get the idle task. 

**Return**: Pointer to the idle task 

### function sched_get_total_ticks

```cpp
uint32_t sched_get_total_ticks(
    void 
)
```

Get the total number of CPU ticks since boot. 

**Return**: Total CPU ticks 

### function sched_get_window_ticks

```cpp
uint32_t sched_get_window_ticks(
    void 
)
```

Get the number of ticks elapsed in the current CPU stats. 

**Return**: Ticks since the window last reset 

### function sched_set_reaper

```cpp
void sched_set_reaper(
    pid_t pid
)
```

Select the user-space process that adopts orphaned children. 

**Parameters**: 

  * **pid** The pid to reap 




## Macros Documentation

### define TASK_STATES

```cpp
#define TASK_STATES X(TASK_RUNNING, "RUNNING ")  \
    X(TASK_READY,   "READY   ")  \
    X(TASK_BLOCKED, "BLOCKED ")  \
    X(TASK_ZOMBIE,  "ZOMBIE  ")
```

Macro to define task states and their string representations. 

### define TASK_PRIORITIES

```cpp
#define TASK_PRIORITIES X(TASK_PRIORITY_HIGH,   "HIGH")    \
    X(TASK_PRIORITY_NORMAL, "NORMAL")  \
    X(TASK_PRIORITY_LOW,    "LOW")
```

Macro to define task priorities and their string representations. 

### define USER_CS_SEL

```cpp
#define USER_CS_SEL 0x1B
```

Segment selectors for user mode. 

### define USER_DS_SEL

```cpp
#define USER_DS_SEL 0x23
```


### define ZOMBIE_REAP_GRACE_TICKS

```cpp
#define ZOMBIE_REAP_GRACE_TICKS 200
```

Time in ticks to keep zombie tasks before reaping. 

### define CPU_STATS_WINDOW_TICKS

```cpp
#define CPU_STATS_WINDOW_TICKS 100
```

Number of ticks in a CPU usage sampling window. 

### define TASK_CWD_MAX

```cpp
#define TASK_CWD_MAX 128
```


### define TASK_PTY_NONE

```cpp
#define TASK_PTY_NONE (-1)
```


### define TASK_NAME_MAX

```cpp
#define TASK_NAME_MAX 16
```


## Source code

```cpp
#ifndef KERNEL_SCHED_H
#define KERNEL_SCHED_H

#include "../../shared/types.h"
#include "include/config.h"
#include "arch/i686/idt.h"

typedef enum
{
    TASK_RUNNING = 0,
    TASK_READY = 1,
    TASK_BLOCKED = 2,
    TASK_ZOMBIE = 3,
} PACKED task_state_t;


#define TASK_STATES              \
    X(TASK_RUNNING, "RUNNING ")  \
    X(TASK_READY,   "READY   ")  \
    X(TASK_BLOCKED, "BLOCKED ")  \
    X(TASK_ZOMBIE,  "ZOMBIE  ")

const char* task_state_to_string(task_state_t state);

typedef enum
{
    BLOCK_WAITING = 0,
    BLOCK_SLEEPING = 1,
    BLOCK_IO = 2,
} PACKED block_reason_t;

enum priority
{
    TASK_PRIORITY_HIGH = 0,
    TASK_PRIORITY_NORMAL = 1,
    TASK_PRIORITY_LOW = 2,
};

#define TASK_PRIORITIES                \
    X(TASK_PRIORITY_HIGH,   "HIGH")    \
    X(TASK_PRIORITY_NORMAL, "NORMAL")  \
    X(TASK_PRIORITY_LOW,    "LOW")

const char* task_priority_to_string(uint8_t priority);

#define USER_CS_SEL    0x1B
#define USER_DS_SEL    0x23

#define ZOMBIE_REAP_GRACE_TICKS 200

#define CPU_STATS_WINDOW_TICKS 100
#define TASK_CWD_MAX 128
#define TASK_PTY_NONE (-1)
#define TASK_NAME_MAX 16

struct task_context
{
    uint32_t edi;
    uint32_t esi;
    uint32_t ebp;
    uint32_t esp;
    uint32_t ebx;
    uint32_t edx;
    uint32_t ecx;
    uint32_t eax;
    uint32_t eip;
    uint32_t eflags;
    uint32_t cr3;
    uint32_t fxsave_area;
};

struct iret_frame
{
    uint32_t eip;
    uint32_t cs;
    uint32_t eflags;
    uint32_t esp;
    uint32_t ss;
};

struct task
{
    tid_t id;
    pid_t pid;
    pid_t parent_pid;
    task_state_t state;
    uint8_t priority;
    uint32_t age;
    uint32_t time_slice;
    bool kernel_mode;
    uint32_t kernel_stack;
    uint32_t kernel_stack_top;
    uint32_t user_stack;
    uint32_t user_stack_top;
    uint32_t user_entry;
    uint32_t cpu_ticks;
    uint32_t heap_next;
    uint32_t window_ticks;
    int32_t exit_code;
    pid_t waiting_for;
    uint32_t wake_at_tick;
    uint32_t exit_tick;
    uint32_t uid;
    uint32_t gid;
    pid_t session_id;
    pid_t process_group;
    char cwd[TASK_CWD_MAX];
    uint32_t cwd_node;
    uint32_t cwd_disk_inode;
    int stdin_pty;
    int stdout_pty;
    char name[TASK_NAME_MAX];
    struct task_context context;
    struct task* next;
};

void sched_init(void);

struct task* task_create(void (*entry)(void), uint8_t priority, bool kernel_mode);

struct task* task_create_user(uint32_t entry_point, uint8_t priority);

void task_destroy(tid_t id);

void task_exit(tid_t id, int32_t exit_code);

pid_t task_fork(struct registers* regs);

pid_t task_wait(pid_t pid, int32_t* status);

pid_t task_wait_ex(pid_t pid, int32_t* status, bool nohang);

int task_kill(pid_t pid, int32_t status);

struct task* task_find(pid_t pid);

void schedule(void);

void sched_yield(void);

void sched_tick(void);

struct task* sched_get_current(void);

void sched_block(block_reason_t reason);

void sched_unblock(tid_t id);

void sched_sleep(uint32_t ticks);

void sched_reap_zombies(void);
extern void switch_context(struct task_context* old, struct task_context* new_ctx);

extern void enter_usermode(uint32_t entry, uint32_t user_stack, uint32_t cs, uint32_t ds);

struct task* sched_get_task_list(void);

struct task* sched_get_idle_task(void);

uint32_t sched_get_total_ticks(void);

uint32_t sched_get_window_ticks(void);

void sched_set_reaper(pid_t pid);


#endif
```


-------------------------------

Updated on 2026-08-31 at 17:33:48 +0000
