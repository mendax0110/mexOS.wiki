---
title: user/bin/ls.c

---

# user/bin/ls.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[print_entry](Files/ls_8c#function-print-entry)**(const struct fs_dirent * entry)<br>Print a directory entry to the user output.  |
| int | **[list_path](Files/ls_8c#function-list-path)**(const char * path)<br>List the contents of a directory.  |
| int | **[main](Files/ls_8c#function-main)**(const int argc, char ** argv)<br>The main entry point of the ls application.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[LS_MAX_ENTRIES](Files/ls_8c#define-ls-max-entries)**  |


## Functions Documentation

### function print_entry

```cpp
static void print_entry(
    const struct fs_dirent * entry
)
```

Print a directory entry to the user output. 

**Parameters**: 

  * **entry** The directory entry to print 


### function list_path

```cpp
static int list_path(
    const char * path
)
```

List the contents of a directory. 

**Parameters**: 

  * **path** The path to the directory to list. 


**Return**: 0 on success, 1 on failure. 

### function main

```cpp
int main(
    const int argc,
    char ** argv
)
```

The main entry point of the ls application. 

**Parameters**: 

  * **argc** The argument count. 
  * **argv** The argument vector. 


**Return**: Exit status code. 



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

Updated on 2026-12-06 at 12:47:00 +0000
