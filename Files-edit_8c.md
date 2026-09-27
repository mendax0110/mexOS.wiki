---
title: user/bin/edit.c

---

# user/bin/edit.c



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[edit_load](Files-edit_8c#function-edit-load)**(const char * path)<br>Load the contents of a file into the editor buffer.  |
| int | **[edit_save](Files-edit_8c#function-edit-save)**(void )<br>Save the contents of the editor buffer to a file.  |
| int | **[edit_readline](Files-edit_8c#function-edit-readline)**(char * out, const int max)<br>Read a line of input from the user.  |
| void | **[edit_add_line](Files-edit_8c#function-edit-add-line)**(const char * line)<br>Add a line to the editor buffer.  |
| void | **[edit_print_buffer](Files-edit_8c#function-edit-print-buffer)**(void )<br>Print the contents of the editor buffer.  |
| int | **[main](Files-edit_8c#function-main)**(const int argc, char ** argv)<br>The main entry point of the editor application.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| char[EDIT_MAX_FILE_SIZE] | **[g_buffer](Files-edit_8c#variable-g-buffer)**  |
| uint32_t | **[g_buffer_size](Files-edit_8c#variable-g-buffer-size)**  |
| char[EDIT_FILE_LINE_SIZE] | **[g_filename](Files-edit_8c#variable-g-filename)**  |
| int | **[g_modified](Files-edit_8c#variable-g-modified)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[EDIT_MAX_FILE_SIZE](Files-edit_8c#define-edit-max-file-size)**  |
|  | **[EDIT_LINE_SIZE](Files-edit_8c#define-edit-line-size)**  |
|  | **[EDIT_FILE_LINE_SIZE](Files-edit_8c#define-edit-file-line-size)**  |


## Functions Documentation

### function edit_load

```cpp
static int edit_load(
    const char * path
)
```

Load the contents of a file into the editor buffer. 

**Parameters**: 

  * **path** The path to the file to load. 


**Return**: 0 on success, -1 on failure. 

### function edit_save

```cpp
static int edit_save(
    void 
)
```

Save the contents of the editor buffer to a file. 

**Return**: 0 on success, -1 on failure. 

### function edit_readline

```cpp
static int edit_readline(
    char * out,
    const int max
)
```

Read a line of input from the user. 

**Parameters**: 

  * **out** The buffer to store the input line. 
  * **max** The maximum length of the input line. 


**Return**: The length of the input line, or -1 on failure. 

### function edit_add_line

```cpp
static void edit_add_line(
    const char * line
)
```

Add a line to the editor buffer. 

**Parameters**: 

  * **line** The line to add. 


### function edit_print_buffer

```cpp
static void edit_print_buffer(
    void 
)
```

Print the contents of the editor buffer. 

### function main

```cpp
int main(
    const int argc,
    char ** argv
)
```

The main entry point of the editor application. 

**Parameters**: 

  * **argc** The argument count. 
  * **argv** The argument vector. 


**Return**: Exit status code. 


## Attributes Documentation

### variable g_buffer

```cpp
static char[EDIT_MAX_FILE_SIZE] g_buffer;
```


### variable g_buffer_size

```cpp
static uint32_t g_buffer_size = 0;
```


### variable g_filename

```cpp
static char[EDIT_FILE_LINE_SIZE] g_filename;
```


### variable g_modified

```cpp
static int g_modified = 0;
```



## Macros Documentation

### define EDIT_MAX_FILE_SIZE

```cpp
#define EDIT_MAX_FILE_SIZE 4096
```


### define EDIT_LINE_SIZE

```cpp
#define EDIT_LINE_SIZE 256
```


### define EDIT_FILE_LINE_SIZE

```cpp
#define EDIT_FILE_LINE_SIZE 128
```


## Source code

```cpp
#include "runtime.h"

#define EDIT_MAX_FILE_SIZE 4096
#define EDIT_LINE_SIZE 256
#define EDIT_FILE_LINE_SIZE 128

static char g_buffer[EDIT_MAX_FILE_SIZE];
static uint32_t g_buffer_size = 0;
static char g_filename[EDIT_FILE_LINE_SIZE];
static int g_modified = 0;

static int edit_load(const char* path)
{
    struct fs_stat st;
    const int existed = stat(path, &st) == 0;

    if (!existed)
    {
        if (fs_mutate(FS_OP_TOUCH, path) < 0)
        {
            user_println("edit: cannot create file");
            return -1;
        }
    }

    const int fd = open(path, O_RDONLY);
    if (fd < 0)
    {
        user_println("edit: cannot open file");
        return -1;
    }

    g_buffer_size = 0;
    while (g_buffer_size < EDIT_MAX_FILE_SIZE - 1)
    {
        const int n = read(fd, g_buffer + g_buffer_size, EDIT_MAX_FILE_SIZE - 1 - g_buffer_size);
        if (n <= 0)
        {
            break;
        }
        g_buffer_size += (uint32_t)n;
    }

    g_buffer[g_buffer_size] = '\0';
    close(fd);
    return 0;
}

static int edit_save(void)
{
    fs_mutate(FS_OP_REMOVE, g_filename);
    if (fs_mutate(FS_OP_TOUCH, g_filename) < 0)
    {
        user_println("edit: cannot create file");
        return -1;
    }

    const int fd = open(g_filename, O_WRONLY);
    if (fd < 0)
    {
        user_println("edit: cannot open file for writing");
        return -1;
    }

    const int n = write(fd, g_buffer, (int)g_buffer_size);
    close(fd);
    if (n < 0)
    {
        user_println("edit: write failed");
        return -1;
    }

    g_modified = 0;
    return 0;
}

static int edit_readline(char* out, const int max)
{
    int pos = 0;
    while (true)
    {
        char c;
        const int n = read(STDIN_FILENO, &c, 1);
        if (n <= 0) continue;

        if (c == '\n' || c == '\r')
        {
            write(STDOUT_FILENO, "\n", 1);
            out[pos] = '\0';
            return pos;
        }

        if (c == '\b' || c == 0x7F)
        {
            if (pos > 0)
            {
                pos--;
                write(STDOUT_FILENO, "\b \b", 3);
            }
            continue;
        }

        if (c >= 0x20 && c < 0x7F && pos < max - 1)
        {
            out[pos++] = c;
            write(STDOUT_FILENO, &c, 1);
        }
    }
}

static void edit_add_line(const char* line)
{
    const uint32_t buf_len = g_buffer_size;
    const uint32_t line_len = user_strlen(line);

    if (buf_len + line_len + 2 >= EDIT_MAX_FILE_SIZE)
    {
        user_println("edit: buffer full, cannot add line");
        return;
    }

    user_memcpy(g_buffer + buf_len, line, line_len);
    g_buffer[buf_len + line_len] = '\n';
    g_buffer_size = buf_len + line_len + 1;
    g_buffer[g_buffer_size] = '\0';
    g_modified = 1;
}

static void edit_print_buffer(void)
{
    user_println("---");
    if (g_buffer_size > 0)
    {
        write(STDOUT_FILENO, g_buffer, (int)g_buffer_size);
        if (g_buffer[g_buffer_size - 1] != '\n')
        {
            user_putc('\n');
        }
    }
    user_println("---");
}

int main(const int argc, char** argv)
{
    if (argc < 2)
    {
        user_println("Usage: edit <filename>");
        return 1;
    }

    user_memcpy(g_filename, argv[1], user_strlen(argv[1]) + 1);

    if (edit_load(g_filename) < 0)
    {
        return 1;
    }

    user_print("=== edit: ");
    user_print(g_filename);
    user_println(" === (:w save, :q quit, :wq both, :p print, :h help)");

    char line[EDIT_LINE_SIZE];
    while (true)
    {
        user_print("> ");
        edit_readline(line, EDIT_LINE_SIZE);

        if (user_streq(line, ":q"))
        {
            if (g_modified)
            {
                user_println("Warning: unsaved changes (use :q! to force quit)");
                continue;
            }

            break;
        }

        if (user_streq(line, ":q!")) break;
        if (user_streq(line, ":w"))
        {
            if (edit_save() < 0)
            {
                user_println("edit: save failed");
            }
            else
            {
                user_println("File saved");
            }

            continue;
        }

        if (user_streq(line, ":wq"))
        {
            if (edit_save() < 0)
            {
                user_println("edit: save failed");
                continue;
            }

            break;
        }

        if (user_streq(line, ":p"))
        {
            edit_print_buffer();
            continue;
        }

        if (user_streq(line, ":h"))
        {
            user_println(":q quit | :q! force quit | :w save | :wq save and quit | :p print buffer | :h help");
            continue;
        }

        edit_add_line(line);
    }

    return 0;
}
```


-------------------------------

Updated on 2026-09-27 at 11:56:51 +0000
