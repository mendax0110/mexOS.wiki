---
title: fault_ctx_t
summary: Struct to represent fault context. 

---

# fault_ctx_t



Struct to represent fault context. 


`#include <rollback.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const char * | **[name](Classes-structfault__ctx__t#variable-name)**  |
| rollback_fn_t | **[rollback](Classes-structfault__ctx__t#variable-rollback)**  |
| const char * | **[file](Classes-structfault__ctx__t#variable-file)**  |
| int | **[line](Classes-structfault__ctx__t#variable-line)**  |
| bool | **[rolled_back](Classes-structfault__ctx__t#variable-rolled-back)**  |
| struct fault_ctx * | **[prev](Classes-structfault__ctx__t#variable-prev)**  |

## Public Attributes Documentation

### variable name

```cpp
const char * name;
```


### variable rollback

```cpp
rollback_fn_t rollback;
```


### variable file

```cpp
const char * file;
```


### variable line

```cpp
int line;
```


### variable rolled_back

```cpp
bool rolled_back;
```


### variable prev

```cpp
struct fault_ctx * prev;
```


-------------------------------

Updated on 2026-09-06 at 11:14:28 +0000