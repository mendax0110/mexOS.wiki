---
title: basic_state_t

---

# basic_state_t






`#include <basic.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int32_t[BASIC_MAX_VARS] | **[variables](Classes-structbasic__state__t#variable-variables)**  |
| char[BASIC_MAX_PROGRAM_LINES][BASIC_MAX_LINE_LEN] | **[program](Classes-structbasic__state__t#variable-program)**  |
| uint32_t[BASIC_MAX_PROGRAM_LINES] | **[line_numbers](Classes-structbasic__state__t#variable-line-numbers)**  |
| uint32_t | **[line_count](Classes-structbasic__state__t#variable-line-count)**  |
| uint32_t | **[pc](Classes-structbasic__state__t#variable-pc)**  |
| int32_t[BASIC_STACK_SIZE] | **[stack](Classes-structbasic__state__t#variable-stack)**  |
| uint32_t | **[stack_ptr](Classes-structbasic__state__t#variable-stack-ptr)**  |
| [basic_for_loop_t](Classes-structbasic__for__loop__t)[BASIC_STACK_SIZE] | **[for_stack](Classes-structbasic__state__t#variable-for-stack)**  |
| uint32_t | **[for_stack_ptr](Classes-structbasic__state__t#variable-for-stack-ptr)**  |
| uint8_t | **[running](Classes-structbasic__state__t#variable-running)**  |
| uint8_t | **[jump_pending](Classes-structbasic__state__t#variable-jump-pending)**  |
| uint8_t | **[jump_target](Classes-structbasic__state__t#variable-jump-target)**  |
| char[BASIC_MAX_ERROR_LEN] | **[error_msg](Classes-structbasic__state__t#variable-error-msg)**  |

## Public Attributes Documentation

### variable variables

```cpp
int32_t[BASIC_MAX_VARS] variables;
```


### variable program

```cpp
char[BASIC_MAX_PROGRAM_LINES][BASIC_MAX_LINE_LEN] program;
```


### variable line_numbers

```cpp
uint32_t[BASIC_MAX_PROGRAM_LINES] line_numbers;
```


### variable line_count

```cpp
uint32_t line_count;
```


### variable pc

```cpp
uint32_t pc;
```


### variable stack

```cpp
int32_t[BASIC_STACK_SIZE] stack;
```


### variable stack_ptr

```cpp
uint32_t stack_ptr;
```


### variable for_stack

```cpp
basic_for_loop_t[BASIC_STACK_SIZE] for_stack;
```


### variable for_stack_ptr

```cpp
uint32_t for_stack_ptr;
```


### variable running

```cpp
uint8_t running;
```


### variable jump_pending

```cpp
uint8_t jump_pending;
```


### variable jump_target

```cpp
uint8_t jump_target;
```


### variable error_msg

```cpp
char[BASIC_MAX_ERROR_LEN] error_msg;
```


-------------------------------

Updated on 2026-09-25 at 15:14:33 +0000