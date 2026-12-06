---
title: kernel/apps/shell.h

---

# kernel/apps/shell.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[cmd_entry_t](Classes/structcmd__entry__t)** <br>Structure representing a shell command entry.  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[cmd_flags_t](Files/shell_8h#enum-cmd-flags-t)** { CMD_FLAG_NONE = 0, CMD_FLAG_ADMIN = 1 << 0, CMD_FLAG_OVERRIDABLE = 1 << 1}<br>Flags for shell commands.  |
| typedef void(*)(int argc, char **argv) | **[cmd_handler_fn](Files/shell_8h#typedef-cmd-handler-fn)** <br>Function pointer type for command handlers.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[shell_init](Files/shell_8h#function-shell-init)**(void )<br>Initialize the shell subsystem.  |
| NORETURN void | **[shell_run](Files/shell_8h#function-shell-run)**(void )<br>Run the shell main loop.  |
| void | **[execute_command](Files/shell_8h#function-execute-command)**(char * cmd)<br>Execute a shell command.  |
| struct [task](Classes/structtask) * | **[shell_spawn_init_process](Files/shell_8h#function-shell-spawn-init-process)**(uint8_t terminal_id)<br>Spawn the embedded initrd userland process.  |

## Types Documentation

### enum cmd_flags_t

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| CMD_FLAG_NONE | 0|   |
| CMD_FLAG_ADMIN | 1 << 0|   |
| CMD_FLAG_OVERRIDABLE | 1 << 1|   |



Flags for shell commands. 

### typedef cmd_handler_fn

```cpp
typedef void(* cmd_handler_fn) (int argc, char **argv);
```

Function pointer type for command handlers. 

**Parameters**: 

  * **argc** Argument count 
  * **argv** Argument vector (array of strings) 



## Functions Documentation

### function shell_init

```cpp
void shell_init(
    void 
)
```

Initialize the shell subsystem. 

This function sets up necessary data structures and prepares the shell for operation. 


### function shell_run

```cpp
NORETURN void shell_run(
    void 
)
```

Run the shell main loop. 

This function starts the shell, displaying the prompt and handling user input until the shell is exited. 


### function execute_command

```cpp
void execute_command(
    char * cmd
)
```

Execute a shell command. 

**Parameters**: 

  * **cmd** The command string to execute. 


This function takes a command string, parses it, and executes the corresponding shell command.


### function shell_spawn_init_process

```cpp
struct task * shell_spawn_init_process(
    uint8_t terminal_id
)
```

Spawn the embedded initrd userland process. 

**Parameters**: 

  * **terminal_id** Terminal to route the process output to. 


**Return**: The created task, or NULL on failure. 



## Source code

```cpp
#ifndef KERNEL_SHELL_H
#define KERNEL_SHELL_H

#include "../../shared/types.h"

struct task;

typedef void (*cmd_handler_fn)(int argc, char** argv);

typedef enum
{
    CMD_FLAG_NONE = 0,
    CMD_FLAG_ADMIN = 1 << 0,
    CMD_FLAG_OVERRIDABLE = 1 << 1,
} cmd_flags_t;

typedef struct
{
    const char* name;
    cmd_handler_fn handler;
    cmd_flags_t flags;
} cmd_entry_t;

void shell_init(void);

NORETURN void shell_run(void);

void execute_command(char* cmd);

struct task* shell_spawn_init_process(uint8_t terminal_id);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:28:10 +0000
