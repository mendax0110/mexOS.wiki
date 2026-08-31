---
title: user/bin/cat.c

---

# user/bin/cat.c



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[cat_file](Files-cat_8c#function-cat-file)**(const char * path) |
| int | **[main](Files-cat_8c#function-main)**(int argc, char ** argv)<br>Main entry point for the init process.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CAT_BUFFER_SIZE](Files-cat_8c#define-cat-buffer-size)**  |


## Functions Documentation

### function cat_file

```cpp
static int cat_file(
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

### define CAT_BUFFER_SIZE

```cpp
#define CAT_BUFFER_SIZE 256
```


## Source code

```cpp
#include "runtime.h"

#define CAT_BUFFER_SIZE 256

static int cat_file(const char* path)
{
    const int fd = open(path, O_RDONLY);
    if (fd < 0)
    {
        user_print("cat: cannot open ");
        user_println(path);
        return 1;
    }

    char buffer[CAT_BUFFER_SIZE];
    while (1)
    {
        const int bytes_read = read(fd, buffer, CAT_BUFFER_SIZE);
        if (bytes_read < 0)
        {
            user_print("cat: read failed for ");
            user_println(path);
            close(fd);
            return 1;
        }

        if (bytes_read == 0)
        {
            break;
        }

        write(STDOUT_FILENO, buffer, bytes_read);
    }

    close(fd);
    return 0;
}

int main(const int argc, char** argv)
{
    if (argc < 2)
    {
        user_println("cat: missing file operand");
        return 1;
    }

    int rc = 0;
    for (int i = 1; i < argc; i++)
    {
        if (cat_file(argv[i]) != 0)
        {
            rc = 1;
        }
    }

    return rc;
}
```


-------------------------------

Updated on 2026-08-31 at 17:54:09 +0000
