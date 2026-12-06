---
title: user/bin/tree.c

---

# user/bin/tree.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[tree_frame](Classes/structtree__frame)** <br>Represents a frame in the directory traversal stack.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[valid_entry_name](Files/tree_8c#function-valid-entry-name)**(const char * name)<br>Check if a directory entry name is valid.  |
| int | **[build_path](Files/tree_8c#function-build-path)**(char * out, const char * parent, const char * name)<br>Build a full path from a parent path and a name.  |
| int | **[load_frame](Files/tree_8c#function-load-frame)**(struct [tree_frame](Classes/structtree__frame) * frame, const char * path, const char * prefix)<br>Load a directory frame for traversal.  |
| void | **[print_entry](Files/tree_8c#function-print-entry)**(const struct [tree_frame](Classes/structtree__frame) * frame, const struct fs_dirent * entry, const int is_last)<br>Print a directory entry with the appropriate formatting.  |
| int | **[print_tree](Files/tree_8c#function-print-tree)**(const char * path, const uint32_t root_type)<br>Recursively print the directory tree starting from a given path.  |
| int | **[main](Files/tree_8c#function-main)**(const int argc, char ** argv)<br>Main entry point for the tree command.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [tree_frame](Classes/structtree__frame)[TREE_MAX_DEPTH] | **[traversal_stack](Files/tree_8c#variable-traversal-stack)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[TREE_MAX_ENTRIES](Files/tree_8c#define-tree-max-entries)**  |
|  | **[TREE_MAX_DEPTH](Files/tree_8c#define-tree-max-depth)**  |
|  | **[TREE_MAX_PATH](Files/tree_8c#define-tree-max-path)**  |
|  | **[TREE_MAX_PREFIX](Files/tree_8c#define-tree-max-prefix)**  |


## Functions Documentation

### function valid_entry_name

```cpp
static int valid_entry_name(
    const char * name
)
```

Check if a directory entry name is valid. 

**Parameters**: 

  * **name** The name of the directory entry 


**Return**: A non-zero value if valid, 0 if invalid 

### function build_path

```cpp
static int build_path(
    char * out,
    const char * parent,
    const char * name
)
```

Build a full path from a parent path and a name. 

**Parameters**: 

  * **out** The output buffer for the full path 
  * **parent** The parent path 
  * **name** The name of the directory entry 


**Return**: 0 on success, -1 on failure 

### function load_frame

```cpp
static int load_frame(
    struct tree_frame * frame,
    const char * path,
    const char * prefix
)
```

Load a directory frame for traversal. 

**Parameters**: 

  * **frame** The frame to load 
  * **path** The path of the directory to load 
  * **prefix** The prefix string for formatting output 


**Return**: A non-zero value on error, 0 on success 

### function print_entry

```cpp
static void print_entry(
    const struct tree_frame * frame,
    const struct fs_dirent * entry,
    const int is_last
)
```

Print a directory entry with the appropriate formatting. 

**Parameters**: 

  * **frame** The current directory frame 
  * **entry** The directory entry to print 
  * **is_last** A flag indicating if this is the last entry in the directory 


### function print_tree

```cpp
static int print_tree(
    const char * path,
    const uint32_t root_type
)
```

Recursively print the directory tree starting from a given path. 

**Parameters**: 

  * **path** The starting path for the tree 
  * **root_type** The type of the root entry (file or directory) 


**Return**: 0 on success, 1 on error 

### function main

```cpp
int main(
    const int argc,
    char ** argv
)
```

Main entry point for the tree command. 

**Parameters**: 

  * **argc** The number of command-line arguments 
  * **argv** The array of command-line argument strings 


**Return**: An exit code: 0 on success, 1 on error 


## Attributes Documentation

### variable traversal_stack

```cpp
static struct tree_frame[TREE_MAX_DEPTH] traversal_stack;
```



## Macros Documentation

### define TREE_MAX_ENTRIES

```cpp
#define TREE_MAX_ENTRIES 64
```


### define TREE_MAX_DEPTH

```cpp
#define TREE_MAX_DEPTH 64
```


### define TREE_MAX_PATH

```cpp
#define TREE_MAX_PATH 128
```


### define TREE_MAX_PREFIX

```cpp
#define TREE_MAX_PREFIX 256
```


## Source code

```cpp
#include "runtime.h"
#include "../shared/fs_abi.h"

#define TREE_MAX_ENTRIES 64
#define TREE_MAX_DEPTH 64
#define TREE_MAX_PATH 128
#define TREE_MAX_PREFIX 256

struct tree_frame
{
    struct fs_dirent entries[TREE_MAX_ENTRIES];
    char path[TREE_MAX_PATH];
    char prefix[TREE_MAX_PREFIX];
    int count;
    int next_entry;
};

static struct tree_frame traversal_stack[TREE_MAX_DEPTH];

static int valid_entry_name(const char* name)
{
    if (!name || name[0] == '\0' ||
        (name[0] == '.' && name[1] == '\0') ||
        (name[0] == '.' && name[1] == '.' && name[2] == '\0'))
    {
        return 0;
    }

    for (const char* ch = name; *ch; ch++)
    {
        if (*ch == '/')
        {
            return 0;
        }
    }
    return 1;
}

static int build_path(char* out, const char* parent, const char* name)
{
    const size_t parent_len = user_strlen(parent);
    const size_t name_len = user_strlen(name);
    const int needs_separator = parent_len > 0 && parent[parent_len - 1] != '/';
    const size_t separator_len = needs_separator ? 1U : 0U;
    if (parent_len + separator_len + name_len >= TREE_MAX_PATH)
    {
        return -1;
    }

    copy_string(out, TREE_MAX_PATH, parent);
    if (needs_separator)
    {
        append_string(out, TREE_MAX_PATH, "/");
    }
    append_string(out, TREE_MAX_PATH, name);
    return 0;
}

static int load_frame(struct tree_frame* frame, const char* path, const char* prefix)
{
    if (user_strlen(path) >= TREE_MAX_PATH ||
        user_strlen(prefix) >= TREE_MAX_PREFIX)
    {
        return -1;
    }

    copy_string(frame->path, sizeof(frame->path), path);
    copy_string(frame->prefix, sizeof(frame->prefix), prefix);
    frame->count = readdir(frame->path, frame->entries, TREE_MAX_ENTRIES);
    frame->next_entry = 0;
    return frame->count < 0 ? -1 : 0;
}

static void print_entry(const struct tree_frame* frame,
                        const struct fs_dirent* entry, const int is_last)
{
    user_print(frame->prefix);
    user_print(is_last ? "`-- " : "|-- ");
    user_print(entry->name);
    if (entry->type == FS_ABI_TYPE_DIR)
    {
        user_putc('/');
    }
    user_putc('\n');
}


static int print_tree(const char* path, const uint32_t root_type)
{
    user_print(path);
    const size_t path_len = user_strlen(path);
    if (root_type == FS_ABI_TYPE_DIR &&
        (path_len == 0 || path[path_len - 1] != '/'))
    {
        user_putc('/');
    }
    user_putc('\n');

    if (root_type != FS_ABI_TYPE_DIR)
    {
        return 0;
    }

    if (load_frame(&traversal_stack[0], path, "") != 0)
    {
        user_print("tree: cannot read directory ");
        user_println(path);
        return 1;
    }

    int depth = 1;
    int result = 0;
    while (depth > 0)
    {
        struct tree_frame* frame = &traversal_stack[depth - 1];
        if (frame->next_entry >= frame->count)
        {
            depth--;
            continue;
        }

        const int index = frame->next_entry++;
        const struct fs_dirent* entry = &frame->entries[index];
        const int is_last = index == frame->count - 1;
        if (!valid_entry_name(entry->name))
        {
            user_print("tree: skipping invalid directory entry\n");
            result = 1;
            continue;
        }

        print_entry(frame, entry, is_last);
        if (entry->type != FS_ABI_TYPE_DIR)
        {
            continue;
        }

        if (depth >= TREE_MAX_DEPTH)
        {
            user_print("tree: maximum directory depth reached at ");
            user_println(entry->name);
            result = 1;
            continue;
        }

        struct tree_frame* child = &traversal_stack[depth];
        if (build_path(child->path, frame->path, entry->name) != 0)
        {
            user_print("tree: path too long at ");
            user_println(entry->name);
            result = 1;
            continue;
        }

        copy_string(child->prefix, sizeof(child->prefix), frame->prefix);
        append_string(child->prefix, sizeof(child->prefix), is_last ? "    " : "|   ");
        if (load_frame(child, child->path, child->prefix) != 0)
        {
            user_print("tree: cannot read directory ");
            user_println(child->path);
            result = 1;
            continue;
        }
        depth++;
    }

    return result;
}


int main(const int argc, char** argv)
{
    const char* path = (argc > 1) ? argv[1] : ".";
    struct fs_stat info;
    if (stat(path, &info) != 0)
    {
        user_print("tree: cannot access ");
        user_println(path);
        return 1;
    }

    return print_tree(path, info.type);
}
```


-------------------------------

Updated on 2026-12-06 at 13:32:59 +0000
