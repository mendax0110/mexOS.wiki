---
title: kernel/ui/basic.h

---

# kernel/ui/basic.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[basic_for_loop_t](Classes-structbasic__for__loop__t)** <br>struct for BASIC interpreter for loop  |
| struct | **[basic_state_t](Classes-structbasic__state__t)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[basic_init](Files-basic_8h#function-basic-init)**(void )<br>Initialize BASIC interpreter.  |
| int32_t | **[basic_execute_line](Files-basic_8h#function-basic-execute-line)**(const char * line)<br>Execute a single BASIC line.  |
| void | **[basic_run_program](Files-basic_8h#function-basic-run-program)**(void )<br>Run stored BASIC program.  |
| void | **[basic_list_program](Files-basic_8h#function-basic-list-program)**(void )<br>List stored program.  |
| void | **[basic_clear_program](Files-basic_8h#function-basic-clear-program)**(void )<br>Clear program memory.  |
| int32_t | **[basic_add_line](Files-basic_8h#function-basic-add-line)**(uint32_t line_num, const char * line)<br>Add line to program.  |
| void | **[basic_interactive_mode](Files-basic_8h#function-basic-interactive-mode)**(void )<br>Enter interactive BASIC mode.  |
| const char * | **[basic_get_error](Files-basic_8h#function-basic-get-error)**(void )<br>Get a human-readable description for the last error.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[BASIC_MAX_VARS](Files-basic_8h#define-basic-max-vars)**  |
|  | **[BASIC_MAX_LINE_LEN](Files-basic_8h#define-basic-max-line-len)**  |
|  | **[BASIC_MAX_PROGRAM_LINES](Files-basic_8h#define-basic-max-program-lines)**  |
|  | **[BASIC_STACK_SIZE](Files-basic_8h#define-basic-stack-size)**  |
|  | **[BASIC_MAX_ERROR_LEN](Files-basic_8h#define-basic-max-error-len)**  |


## Functions Documentation

### function basic_init

```cpp
void basic_init(
    void 
)
```

Initialize BASIC interpreter. 

### function basic_execute_line

```cpp
int32_t basic_execute_line(
    const char * line
)
```

Execute a single BASIC line. 

**Parameters**: 

  * **line** Line to execute 


**Return**: 0 on success, negative on error 

### function basic_run_program

```cpp
void basic_run_program(
    void 
)
```

Run stored BASIC program. 

### function basic_list_program

```cpp
void basic_list_program(
    void 
)
```

List stored program. 

### function basic_clear_program

```cpp
void basic_clear_program(
    void 
)
```

Clear program memory. 

### function basic_add_line

```cpp
int32_t basic_add_line(
    uint32_t line_num,
    const char * line
)
```

Add line to program. 

**Parameters**: 

  * **line_num** Line number 
  * **line** Line content 


**Return**: 0 on success, negative on error 

### function basic_interactive_mode

```cpp
void basic_interactive_mode(
    void 
)
```

Enter interactive BASIC mode. 

### function basic_get_error

```cpp
const char * basic_get_error(
    void 
)
```

Get a human-readable description for the last error. 

**Return**: Pointer to a NUL-terminated error string 



## Macros Documentation

### define BASIC_MAX_VARS

```cpp
#define BASIC_MAX_VARS 26
```


### define BASIC_MAX_LINE_LEN

```cpp
#define BASIC_MAX_LINE_LEN 128
```


### define BASIC_MAX_PROGRAM_LINES

```cpp
#define BASIC_MAX_PROGRAM_LINES 100
```


### define BASIC_STACK_SIZE

```cpp
#define BASIC_STACK_SIZE 32
```


### define BASIC_MAX_ERROR_LEN

```cpp
#define BASIC_MAX_ERROR_LEN 64
```


## Source code

```cpp
#ifndef KERNEL_BASIC_H
#define KERNEL_BASIC_H

#include "../../shared/types.h"

#define BASIC_MAX_VARS 26
#define BASIC_MAX_LINE_LEN 128
#define BASIC_MAX_PROGRAM_LINES 100
#define BASIC_STACK_SIZE 32
#define BASIC_MAX_ERROR_LEN 64

typedef struct basic_for_loop
{
    char var;
    int32_t limit;
    int32_t step;
    uint32_t line_index;
} basic_for_loop_t;

typedef struct basic_state
{
    int32_t variables[BASIC_MAX_VARS];
    char program[BASIC_MAX_PROGRAM_LINES][BASIC_MAX_LINE_LEN];
    uint32_t line_numbers[BASIC_MAX_PROGRAM_LINES];
    uint32_t line_count;
    uint32_t pc;
    int32_t stack[BASIC_STACK_SIZE];
    uint32_t stack_ptr;
    basic_for_loop_t for_stack[BASIC_STACK_SIZE];
    uint32_t for_stack_ptr;
    uint8_t running;
    uint8_t jump_pending;
    uint8_t jump_target;
    char error_msg[BASIC_MAX_ERROR_LEN];
} basic_state_t;

void basic_init(void);

int32_t basic_execute_line(const char* line);

void basic_run_program(void);

void basic_list_program(void);

void basic_clear_program(void);

int32_t basic_add_line(uint32_t line_num, const char* line);

void basic_interactive_mode(void);

const char* basic_get_error(void);

#endif
```


-------------------------------

Updated on 2026-10-19 at 18:12:17 +0000
