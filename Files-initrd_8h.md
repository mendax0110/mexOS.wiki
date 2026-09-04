---
title: kernel/core/initrd.h

---

# kernel/core/initrd.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[initrd_file](Classes-structinitrd__file)** <br>Struct to represent the initrd file.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| size_t | **[initrd_file_count](Files-initrd_8h#function-initrd-file-count)**(void )<br>Get the number of files embedded in the initrd.  |
| int | **[initrd_get_file](Files-initrd_8h#function-initrd-get-file)**(size_t index, struct [initrd_file](Classes-structinitrd__file) * out)<br>Copy an embedded initrd file descriptor into out.  |
| int | **[initrd_install](Files-initrd_8h#function-initrd-install)**(void )<br>Install embedded user programs into the active VFS.  |
| const void * | **[initrd_get_init](Files-initrd_8h#function-initrd-get-init)**(void )<br>Get pointer to the embedded init binary.  |
| size_t | **[initrd_get_init_size](Files-initrd_8h#function-initrd-get-init-size)**(void )<br>Get size of the embedded init binary.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[INITRD_PROGRAMS](Files-initrd_8h#define-initrd-programs)**(X) <br>X-Macro Helper.  |
|  | **[INITRD_SYMBOL_START](Files-initrd_8h#define-initrd-symbol-start)**(name) <br>Helper Macro to create the symbol start.  |
|  | **[INITRD_SYMBOL_END](Files-initrd_8h#define-initrd-symbol-end)**(name) <br>Helper Macro to create the symbol end.  |
|  | **[INITRD_DECLARE_SYMBOLS](Files-initrd_8h#define-initrd-declare-symbols)**(name, path) <br>Helper Macro to declare the symbols for each initrd file.  |
|  | **[INITRD_INIT_PATH](Files-initrd_8h#define-initrd-init-path)** <br>Helper Macro to create the variables.  |


## Functions Documentation

### function initrd_file_count

```cpp
size_t initrd_file_count(
    void 
)
```

Get the number of files embedded in the initrd. 

**Return**: Return the number of files embedded in the initrd. 

### function initrd_get_file

```cpp
int initrd_get_file(
    size_t index,
    struct initrd_file * out
)
```

Copy an embedded initrd file descriptor into out. 

**Parameters**: 

  * **index** The index of the file to copy 
  * **out** The structure to copy the file descriptor into 


**Return**: Return 0 on success, -1 on failure 

### function initrd_install

```cpp
int initrd_install(
    void 
)
```

Install embedded user programs into the active VFS. 

**Return**: Return 0 on success, -1 on failure 

### function initrd_get_init

```cpp
static inline const void * initrd_get_init(
    void 
)
```

Get pointer to the embedded init binary. 

**Return**: Pointer to the start of the init.elf data 

### function initrd_get_init_size

```cpp
static inline size_t initrd_get_init_size(
    void 
)
```

Get size of the embedded init binary. 

**Return**: Size in bytes 



## Macros Documentation

### define INITRD_PROGRAMS

```cpp
#define INITRD_PROGRAMS(
    X
)
X(init, "/bin/init") \
    X(echo, "/bin/echo") \
    X(cat, "/bin/cat") \
    X(ls, "/bin/ls") \
    X(sh, "/bin/sh") \
    X(displayd, "/bin/displayd") \
    X(desktop, "/bin/desktop") \
    X(terminal, "/bin/terminal") \
    X(edit, "/bin/edit") \
    X(clear, "/bin/clear") \
    X(ps, "/bin/ps") \
    X(calc, "/bin/calc") \
    X(kill, "/bin/kill") \
    X(mem, "/bin/mem") \
    X(uptime, "/bin/uptime") \
    X(version, "/bin/version") \
    X(pwd, "/bin/pwd") \
    X(mkdir, "/bin/mkdir") \
    X(rm, "/bin/rm") \
    X(rmdir, "/bin/rmdir") \
    X(touch, "/bin/touch") \
    X(shutdown, "/bin/shutdown") \
    X(reboot, "/bin/reboot") \
    X(sync, "/bin/sync") \
    X(date, "/bin/date") \
    X(whoami, "/bin/whoami") \
    X(tree, "/bin/tree") \
    X(filemgr, "/bin/filemgr") \
    X(taskman, "/bin/taskman") \
    X(settings, "/bin/settings")
```

X-Macro Helper. 

**Parameters**: 

  * **X** The param 


### define INITRD_SYMBOL_START

```cpp
#define INITRD_SYMBOL_START(
    name
)
_binary_##name##_elf_start
```

Helper Macro to create the symbol start. 

**Parameters**: 

  * **name** The name of the symbol start 


### define INITRD_SYMBOL_END

```cpp
#define INITRD_SYMBOL_END(
    name
)
_binary_##name##_elf_end
```

Helper Macro to create the symbol end. 

**Parameters**: 

  * **name** The name of the symbol end 


### define INITRD_DECLARE_SYMBOLS

```cpp
#define INITRD_DECLARE_SYMBOLS(
    name,
    path
)
    extern const uint8_t INITRD_SYMBOL_START(name)[];   \
    extern const uint8_t INITRD_SYMBOL_END(name)[];
```

Helper Macro to declare the symbols for each initrd file. 

**Parameters**: 

  * **name** The name of the file 
  * **path** The path of the file 


### define INITRD_INIT_PATH

```cpp
#define INITRD_INIT_PATH "/bin/init"
```

Helper Macro to create the variables. 

Path to the init binary 


## Source code

```cpp
#ifndef INITRD_H
#define INITRD_H

#include "../../shared/types.h"

#define INITRD_PROGRAMS(X) \
    X(init, "/bin/init") \
    X(echo, "/bin/echo") \
    X(cat, "/bin/cat") \
    X(ls, "/bin/ls") \
    X(sh, "/bin/sh") \
    X(displayd, "/bin/displayd") \
    X(desktop, "/bin/desktop") \
    X(terminal, "/bin/terminal") \
    X(edit, "/bin/edit") \
    X(clear, "/bin/clear") \
    X(ps, "/bin/ps") \
    X(calc, "/bin/calc") \
    X(kill, "/bin/kill") \
    X(mem, "/bin/mem") \
    X(uptime, "/bin/uptime") \
    X(version, "/bin/version") \
    X(pwd, "/bin/pwd") \
    X(mkdir, "/bin/mkdir") \
    X(rm, "/bin/rm") \
    X(rmdir, "/bin/rmdir") \
    X(touch, "/bin/touch") \
    X(shutdown, "/bin/shutdown") \
    X(reboot, "/bin/reboot") \
    X(sync, "/bin/sync") \
    X(date, "/bin/date") \
    X(whoami, "/bin/whoami") \
    X(tree, "/bin/tree") \
    X(filemgr, "/bin/filemgr") \
    X(taskman, "/bin/taskman") \
    X(settings, "/bin/settings")

#define INITRD_SYMBOL_START(name) _binary_##name##_elf_start

#define INITRD_SYMBOL_END(name) _binary_##name##_elf_end

#define INITRD_DECLARE_SYMBOLS(name, path)              \
    extern const uint8_t INITRD_SYMBOL_START(name)[];   \
    extern const uint8_t INITRD_SYMBOL_END(name)[];

INITRD_PROGRAMS(INITRD_DECLARE_SYMBOLS)

#undef INITRD_DECLARE_SYMBOLS

#define INITRD_INIT_PATH "/bin/init"

struct initrd_file
{
    const char* path;
    const uint8_t* data;
    size_t size;
};

size_t initrd_file_count(void);

int initrd_get_file(size_t index, struct initrd_file* out);

int initrd_install(void);

static inline const void* initrd_get_init(void)
{
    return _binary_init_elf_start;
}

static inline size_t initrd_get_init_size(void)
{
    return (size_t)(_binary_init_elf_end - _binary_init_elf_start);
}

#endif
```


-------------------------------

Updated on 2026-09-04 at 19:21:46 +0000
