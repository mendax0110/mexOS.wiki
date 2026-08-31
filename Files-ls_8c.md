---
title: user/bin/ls.c

---

# user/bin/ls.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[print_entry](Files-ls_8c#function-print-entry)**(const struct fs_dirent * entry) |
| int | **[list_path](Files-ls_8c#function-list-path)**(const char * path) |
| int | **[main](Files-ls_8c#function-main)**(int argc, char ** argv)<br>Main entry point for the init process.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[LS_MAX_ENTRIES](Files-ls_8c#define-ls-max-entries)**  |


## Functions Documentation

### function print_entry

```cpp
static void print_entry(
    const struct fs_dirent * entry
)
```


### function list_path

```cpp
static int list_path(
    const char * path
)
```


### function main

```cpp
int main(
    int argc,
    char ** argv
)
```

Main entry point for the init process. 

**Parameters**: 

  * **argc** The number of command-line arguments 
  * **argv** The array of command-line arguments 


**Return**: Exit code 



## Macros Documentation

### define LS_MAX_ENTRIES

```cpp
#define LS_MAX_ENTRIES 64
```


## Source code

```cpp
#include "runtime.h"

#define LS_MAX_ENTRIES 64

static void print_entry(const struct fs_dirent* entry)
{
    if (entry->type == FS_ABI_TYPE_DIR)
    {
        user_putc('[');
        user_print(entry->name);
        user_putc(']');
    }
    else
    {
        user_print(entry->name);
    }
    user_putc('\n');
}

static int list_path(const char* path)
{
    struct fs_dirent entries[LS_MAX_ENTRIES];
    const int count = readdir(path, entries, LS_MAX_ENTRIES);
    if (count >= 0)
    {
        if (count == 0)
        {
            user_println("(empty)");
            return 0;
        }

        for (int i = 0; i < count; i++)
        {
            print_entry(&entries[i]);
        }
        return 0;
    }

    struct fs_stat info;
    if (stat(path, &info) == 0 && info.type == FS_ABI_TYPE_FILE)
    {
        user_println(path);
        return 0;
    }

    user_print("ls: cannot access ");
    user_println(path);
    return 1;
}

int main(const int argc, char** argv)
{
    if (argc < 2)
    {
        return list_path(".");
    }

    int rc = 0;
    for (int i = 1; i < argc; i++)
    {
        if (argc > 2)
        {
            if (i > 1)
            {
                user_putc('\n');
            }

            user_print(argv[i]);
            user_println(":");
        }

        if (list_path(argv[i]) != 0)
        {
            rc = 1;
        }
    }

    return rc;
}
```


-------------------------------

Updated on 2026-08-31 at 17:57:29 +0000
