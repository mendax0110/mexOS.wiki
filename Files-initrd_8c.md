---
title: kernel/core/initrd.c

---

# kernel/core/initrd.c



## Functions

|                | Name           |
| -------------- | -------------- |
| size_t | **[initrd_file_count](Files-initrd_8c#function-initrd-file-count)**(void )<br>Get the number of files embedded in the initrd.  |
| int | **[initrd_get_file](Files-initrd_8c#function-initrd-get-file)**(size_t index, struct [initrd_file](Classes-structinitrd__file) * out)<br>Copy an embedded initrd file descriptor into out.  |
| int | **[initrd_install](Files-initrd_8c#function-initrd-install)**(void )<br>Install embedded user programs into the active VFS.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| const char *[] | **[initrd_paths](Files-initrd_8c#variable-initrd-paths)**  |
| const uint8_t *[] | **[initrd_starts](Files-initrd_8c#variable-initrd-starts)**  |
| const uint8_t *[] | **[initrd_ends](Files-initrd_8c#variable-initrd-ends)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[INITRD_PATH_ENTRY](Files-initrd_8c#define-initrd-path-entry)**(name, path)  |
|  | **[INITRD_START_ENTRY](Files-initrd_8c#define-initrd-start-entry)**(name, path)  |
|  | **[INITRD_END_ENTRY](Files-initrd_8c#define-initrd-end-entry)**(name, path)  |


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


## Attributes Documentation

### variable initrd_paths

```cpp
static const char *[] initrd_paths =
    {

    };
```


### variable initrd_starts

```cpp
static const uint8_t *[] initrd_starts =
    {

    };
```


### variable initrd_ends

```cpp
static const uint8_t *[] initrd_ends =
    {

    };
```



## Macros Documentation

### define INITRD_PATH_ENTRY

```cpp
#define INITRD_PATH_ENTRY(
    name,
    path
)
path,
```


### define INITRD_START_ENTRY

```cpp
#define INITRD_START_ENTRY(
    name,
    path
)
INITRD_SYMBOL_START(name),
```


### define INITRD_END_ENTRY

```cpp
#define INITRD_END_ENTRY(
    name,
    path
)
INITRD_SYMBOL_END(name),
```


## Source code

```cpp
#include "initrd.h"
#include "fs/fs.h"
#include "lib/log.h"
#include "lib/string.h"
#include "ui/console.h"

#define INITRD_PATH_ENTRY(name, path) path,
    static const char* initrd_paths[] =
    {
        INITRD_PROGRAMS(INITRD_PATH_ENTRY)
    };
#undef INITRD_PATH_ENTRY

#define INITRD_START_ENTRY(name, path) INITRD_SYMBOL_START(name),
    static const uint8_t* initrd_starts[] =
    {
        INITRD_PROGRAMS(INITRD_START_ENTRY)
    };
#undef INITRD_START_ENTRY

#define INITRD_END_ENTRY(name, path) INITRD_SYMBOL_END(name),
    static const uint8_t* initrd_ends[] =
    {
        INITRD_PROGRAMS(INITRD_END_ENTRY)
    };
#undef INITRD_END_ENTRY

size_t initrd_file_count(void)
{
    return sizeof(initrd_paths) / sizeof(initrd_paths[0]);
}

int initrd_get_file(const size_t index, struct initrd_file* out)
{
    if (!out || index >= initrd_file_count())
    {
        return -1;
    }

    out->path = initrd_paths[index];
    out->data = initrd_starts[index];
    out->size = (size_t)(initrd_ends[index] - initrd_starts[index]);
    return 0;
}

int initrd_install(void)
{
    int installed = 0;
    int failures = 0;

    if (!fs_exists("/bin"))
    {
        const int dir_ret = fs_create_dir("/bin");
        if (dir_ret != FS_ERR_OK && dir_ret != FS_ERR_EXISTS)
        {
            log_warn("initrd_install: failed to create /bin");
            return -1;
        }
    }

    for (size_t i = 0; i < initrd_file_count(); i++)
    {
        struct initrd_file file;
        if (initrd_get_file(i, &file) != 0 || !file.path || !file.data || file.size == 0)
        {
            char num_buf[16];
            console_write("[initrd] invalid embedded file at index ");
            console_write(itoa((int)i, num_buf, 10));
            console_write("\n");
            failures++;
            continue;
        }

        if (!fs_exists(file.path))
        {
            const int create_ret = fs_create_file(file.path);
            if (create_ret != FS_ERR_OK && create_ret != FS_ERR_EXISTS)
            {
                char num_buf[16];
                console_write("[initrd] failed to create ");
                console_write(file.path);
                console_write(" ret ");
                console_write(itoa(create_ret, num_buf, 10));
                console_write("\n");
                log_warn_fmt("initrd_install: failed to create %s", file.path);
                failures++;
                continue;
            }
        }

        const int write_ret = fs_write(file.path, (const char*)file.data, file.size);
        if (write_ret != (int)file.size)
        {
            char num_buf[16];
            console_write("[initrd] failed to install ");
            console_write(file.path);
            console_write(" wrote ");
            console_write(itoa(write_ret, num_buf, 10));
            console_write(" of ");
            console_write(itoa((int)file.size, num_buf, 10));
            console_write(" bytes\n");
            log_warn_fmt("initrd_install: failed to install %s", file.path);
            failures++;
            continue;
        }

        installed++;
    }

    char count_buf[16];
    console_write("[initrd] installed ");
    console_write(itoa(installed, count_buf, 10));
    console_write(" programs");
    if (failures > 0)
    {
        console_write(", failed ");
        console_write(itoa(failures, count_buf, 10));
    }
    console_write("\n");

    if (failures == 0)
    {
        log_info("initrd_install: installed all embedded user programs");
        return 0;
    }

    log_warn_fmt("initrd_install: %d program(s) failed", failures);
    return -1;
}
```


-------------------------------

Updated on 2026-10-19 at 18:09:13 +0000
