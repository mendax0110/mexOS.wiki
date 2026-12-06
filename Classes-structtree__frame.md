---
title: tree_frame
summary: Represents a frame in the directory traversal stack. 

---

# tree_frame



Represents a frame in the directory traversal stack. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct fs_dirent[TREE_MAX_ENTRIES] | **[entries](Classes/structtree__frame#variable-entries)**  |
| char[TREE_MAX_PATH] | **[path](Classes/structtree__frame#variable-path)**  |
| char[TREE_MAX_PREFIX] | **[prefix](Classes/structtree__frame#variable-prefix)**  |
| int | **[count](Classes/structtree__frame#variable-count)**  |
| int | **[next_entry](Classes/structtree__frame#variable-next-entry)**  |

## Public Attributes Documentation

### variable entries

```cpp
struct fs_dirent[TREE_MAX_ENTRIES] entries;
```


### variable path

```cpp
char[TREE_MAX_PATH] path;
```


### variable prefix

```cpp
char[TREE_MAX_PREFIX] prefix;
```


### variable count

```cpp
int count;
```


### variable next_entry

```cpp
int next_entry;
```


-------------------------------

Updated on 2026-12-06 at 13:26:10 +0000