---
title: fs_open_file
summary: Struct to represent filesystem open file. 

---

# fs_open_file



Struct to represent filesystem open file. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[used](Classes-structfs__open__file#variable-used)**  |
| uint8_t | **[disk_backed](Classes-structfs__open__file#variable-disk-backed)**  |
| pid_t | **[owner](Classes-structfs__open__file#variable-owner)**  |
| int | **[fd](Classes-structfs__open__file#variable-fd)**  |
| uint8_t | **[pipe_backed](Classes-structfs__open__file#variable-pipe-backed)**  |
| uint8_t | **[pipe_read_end](Classes-structfs__open__file#variable-pipe-read-end)**  |
| int | **[pipe_id](Classes-structfs__open__file#variable-pipe-id)**  |
| int | **[flags](Classes-structfs__open__file#variable-flags)**  |
| uint32_t | **[pos](Classes-structfs__open__file#variable-pos)**  |
| int | **[node_idx](Classes-structfs__open__file#variable-node-idx)**  |
| int | **[disk_ino](Classes-structfs__open__file#variable-disk-ino)**  |
| char[FS_MAX_PATH] | **[path](Classes-structfs__open__file#variable-path)**  |

## Public Attributes Documentation

### variable used

```cpp
uint8_t used;
```


### variable disk_backed

```cpp
uint8_t disk_backed;
```


### variable owner

```cpp
pid_t owner;
```


### variable fd

```cpp
int fd;
```


### variable pipe_backed

```cpp
uint8_t pipe_backed;
```


### variable pipe_read_end

```cpp
uint8_t pipe_read_end;
```


### variable pipe_id

```cpp
int pipe_id;
```


### variable flags

```cpp
int flags;
```


### variable pos

```cpp
uint32_t pos;
```


### variable node_idx

```cpp
int node_idx;
```


### variable disk_ino

```cpp
int disk_ino;
```


### variable path

```cpp
char[FS_MAX_PATH] path;
```


-------------------------------

Updated on 2026-08-31 at 17:57:29 +0000