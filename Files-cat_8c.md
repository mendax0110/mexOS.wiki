---
title: user/bin/cat.c

---

# user/bin/cat.c



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[cat_file](Files/cat_8c#function-cat-file)**(const char * path)<br>Read the contents of a file and print it to standard output.  |
| int | **[main](Files/cat_8c#function-main)**(const int argc, char ** argv)<br>The main entry point of the cat application.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CAT_BUFFER_SIZE](Files/cat_8c#define-cat-buffer-size)**  |


## Functions Documentation

### function cat_file

```cpp
static int cat_file(
    const char * path
)
```

Read the contents of a file and print it to standard output. 

**Parameters**: 

  * **path** The path to the file to read. 


**Return**: 0 on success, 1 on failure. 

### function main

```cpp
int main(
    const int argc,
    char ** argv
)
```

The main entry point of the cat application. 

**Parameters**: 

  * **argc** The argument count. 
  * **argv** The argument vector. 


**Return**: Exit status code. 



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

Updated on 2026-10-29 at 06:11:06 +0000
