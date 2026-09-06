---
title: cmd_entry_t
summary: Structure representing a shell command entry. 

---

# cmd_entry_t



Structure representing a shell command entry. 


`#include <shell.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const char * | **[name](Classes-structcmd__entry__t#variable-name)**  |
| [cmd_handler_fn](Files-shell_8h#typedef-cmd-handler-fn) | **[handler](Classes-structcmd__entry__t#variable-handler)**  |
| [cmd_flags_t](Files-shell_8h#enum-cmd-flags-t) | **[flags](Classes-structcmd__entry__t#variable-flags)**  |

## Public Attributes Documentation

### variable name

```cpp
const char * name;
```


### variable handler

```cpp
cmd_handler_fn handler;
```


### variable flags

```cpp
cmd_flags_t flags;
```


-------------------------------

Updated on 2026-09-06 at 11:14:28 +0000