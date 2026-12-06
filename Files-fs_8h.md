---
title: kernel/fs/fs.h

---

# kernel/fs/fs.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[fs_node](Classes/structfs__node)** <br>Filesystem node structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[fs_init](Files/fs_8h#function-fs-init)**(void )<br>Initialize the filesystem.  |
| int | **[fs_create_file](Files/fs_8h#function-fs-create-file)**(const char * path)<br>Create a file at the specified path.  |
| int | **[fs_create_dir](Files/fs_8h#function-fs-create-dir)**(const char * path)<br>Create a directory at the specified path.  |
| int | **[fs_remove](Files/fs_8h#function-fs-remove)**(const char * path)<br>Remove a file or directory at the specified path.  |
| int | **[fs_read](Files/fs_8h#function-fs-read)**(const char * path, char * buffer, uint32_t size)<br>Read data from a file at the specified path.  |
| int | **[fs_write](Files/fs_8h#function-fs-write)**(const char * path, const char * data, uint32_t size)<br>Write data to a file at the specified path.  |
| int | **[fs_read_fd](Files/fs_8h#function-fs-read-fd)**(int fd, char * buffer, uint32_t size)<br>Read from an opened file descriptor.  |
| int | **[fs_write_fd](Files/fs_8h#function-fs-write-fd)**(int fd, const char * data, uint32_t size)<br>Write to an opened file descriptor.  |
| int | **[fs_append](Files/fs_8h#function-fs-append)**(const char * path, const char * data, uint32_t size)<br>Append data to a file at the specified path.  |
| int | **[fs_list_dir](Files/fs_8h#function-fs-list-dir)**(const char * path, char * buffer, uint32_t size)<br>List the contents of a directory at the specified path.  |
| int | **[fs_readdir](Files/fs_8h#function-fs-readdir)**(const char * path, struct fs_dirent * entries, uint32_t max_entries)<br>Read directory entries into a structured buffer.  |
| int | **[fs_stat](Files/fs_8h#function-fs-stat)**(const char * path, struct fs_stat * info)<br>Get metadata about a filesystem node.  |
| int | **[fs_change_dir](Files/fs_8h#function-fs-change-dir)**(const char * path)<br>Change the current working directory.  |
| const char * | **[fs_get_cwd](Files/fs_8h#function-fs-get-cwd)**(void )<br>Get the current working directory.  |
| int | **[fs_get_cwd_copy](Files/fs_8h#function-fs-get-cwd-copy)**(char * buffer, uint32_t size)<br>Copy the current working directory into a user buffer.  |
| int | **[fs_exists](Files/fs_8h#function-fs-exists)**(const char * path)<br>Check if a file or directory exists at the specified path.  |
| int | **[fs_is_dir](Files/fs_8h#function-fs-is-dir)**(const char * path)<br>Check if the path is a directory.  |
| uint32_t | **[fs_get_size](Files/fs_8h#function-fs-get-size)**(const char * path)<br>Get the size of a file at the specified path.  |
| void | **[fs_clear_cache](Files/fs_8h#function-fs-clear-cache)**(void )<br>Clear the filesystem cache (if any).  |
| int | **[fs_enable_disk](Files/fs_8h#function-fs-enable-disk)**(uint8_t drive)<br>Enable disk-based filesystem on the specified drive.  |
| int | **[fs_enable_disk_partition](Files/fs_8h#function-fs-enable-disk-partition)**(uint8_t drive, uint32_t first_lba, uint32_t sector_count)<br>Enable persistent storage from an existing mexFS partition.  |
| int | **[fs_sync](Files/fs_8h#function-fs-sync)**(void )<br>Disable the disk-based filesystem.  |
| int | **[fs_is_disk_enabled](Files/fs_8h#function-fs-is-disk-enabled)**(void )<br>Check if disk-based filesystem is enabled.  |
| int | **[fs_open](Files/fs_8h#function-fs-open)**(const char * path, int flags)<br>Open a file at the specified path.  |
| int | **[fs_close](Files/fs_8h#function-fs-close)**(int fd)<br>Closes a file descriptor.  |
| void | **[fs_process_fork](Files/fs_8h#function-fs-process-fork)**(pid_t parent, pid_t child)<br>Duplicate a process' descriptor state after fork.  |
| void | **[fs_process_cleanup](Files/fs_8h#function-fs-process-cleanup)**(pid_t pid)<br>Cleans up all filesystem descriptors associated with a process.  |
| int | **[fs_pipe](Files/fs_8h#function-fs-pipe)**(int fds[2])<br>Create a pipe and return two file descriptors.  |
| int | **[fs_dup2](Files/fs_8h#function-fs-dup2)**(int old_fd, int new_fd)<br>Duplicate a file descriptor to a new file descriptor.  |
| int | **[fs_poll_fd](Files/fs_8h#function-fs-poll-fd)**(int fd, int events)<br>Poll a file descriptor for events.  |
| int | **[fs_fd_is_open](Files/fs_8h#function-fs-fd-is-open)**(int fd)<br>Check if a file descriptor is open.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[FS_MAX_NAME](Files/fs_8h#define-fs-max-name)** <br>Simple in-memory filesystem definitions.  |
|  | **[FS_MAX_PATH](Files/fs_8h#define-fs-max-path)**  |
|  | **[FS_MAX_FILES](Files/fs_8h#define-fs-max-files)**  |
|  | **[FS_MAX_FILE_SIZE](Files/fs_8h#define-fs-max-file-size)**  |
|  | **[FS_MAX_DIR_ENTRIES](Files/fs_8h#define-fs-max-dir-entries)**  |
|  | **[FS_MAX_PATH_DEPTH](Files/fs_8h#define-fs-max-path-depth)**  |
|  | **[FS_MAX_OPEN_FILES](Files/fs_8h#define-fs-max-open-files)**  |
|  | **[FS_OPEN_READ](Files/fs_8h#define-fs-open-read)**  |
|  | **[FS_OPEN_WRITE](Files/fs_8h#define-fs-open-write)**  |
|  | **[FS_TYPE_FILE](Files/fs_8h#define-fs-type-file)**  |
|  | **[FS_TYPE_DIR](Files/fs_8h#define-fs-type-dir)**  |
|  | **[FS_ERR_OK](Files/fs_8h#define-fs-err-ok)**  |
|  | **[FS_ERR_NOT_FOUND](Files/fs_8h#define-fs-err-not-found)**  |
|  | **[FS_ERR_EXISTS](Files/fs_8h#define-fs-err-exists)**  |
|  | **[FS_ERR_FULL](Files/fs_8h#define-fs-err-full)**  |
|  | **[FS_ERR_INVALID](Files/fs_8h#define-fs-err-invalid)**  |
|  | **[FS_ERR_NOT_EMPTY](Files/fs_8h#define-fs-err-not-empty)**  |
|  | **[FS_ERR_IS_DIR](Files/fs_8h#define-fs-err-is-dir)**  |
|  | **[FS_ERR_NOT_DIR](Files/fs_8h#define-fs-err-not-dir)**  |


## Functions Documentation

### function fs_init

```cpp
void fs_init(
    void 
)
```

Initialize the filesystem. 

### function fs_create_file

```cpp
int fs_create_file(
    const char * path
)
```

Create a file at the specified path. 

**Parameters**: 

  * **path** The path of the file to create 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_create_dir

```cpp
int fs_create_dir(
    const char * path
)
```

Create a directory at the specified path. 

**Parameters**: 

  * **path** The path of the directory to create 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_remove

```cpp
int fs_remove(
    const char * path
)
```

Remove a file or directory at the specified path. 

**Parameters**: 

  * **path** The path of the file or directory to remove 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_read

```cpp
int fs_read(
    const char * path,
    char * buffer,
    uint32_t size
)
```

Read data from a file at the specified path. 

**Parameters**: 

  * **path** The path of the file to read 
  * **buffer** The buffer to read data into 
  * **size** The maximum number of bytes to read 


**Return**: The number of bytes read, or a negative error code 

### function fs_write

```cpp
int fs_write(
    const char * path,
    const char * data,
    uint32_t size
)
```

Write data to a file at the specified path. 

**Parameters**: 

  * **path** The path of the file to write to 
  * **data** The data to write 
  * **size** The number of bytes to write 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_read_fd

```cpp
int fs_read_fd(
    int fd,
    char * buffer,
    uint32_t size
)
```

Read from an opened file descriptor. 

**Parameters**: 

  * **fd** The file descriptor returned by fs_open 
  * **buffer** The destination buffer 
  * **size** The maximum number of bytes to read 


**Return**: The number of bytes read, or a negative error code 

### function fs_write_fd

```cpp
int fs_write_fd(
    int fd,
    const char * data,
    uint32_t size
)
```

Write to an opened file descriptor. 

**Parameters**: 

  * **fd** The file descriptor returned by fs_open 
  * **data** The source buffer 
  * **size** The number of bytes to write 


**Return**: The number of bytes written, or a negative error code 

### function fs_append

```cpp
int fs_append(
    const char * path,
    const char * data,
    uint32_t size
)
```

Append data to a file at the specified path. 

**Parameters**: 

  * **path** The path of the file to append to 
  * **data** The data to append 
  * **size** The number of bytes to append 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_list_dir

```cpp
int fs_list_dir(
    const char * path,
    char * buffer,
    uint32_t size
)
```

List the contents of a directory at the specified path. 

**Parameters**: 

  * **path** The path of the directory to list 
  * **buffer** The buffer to write the directory listing into 
  * **size** The maximum size of the buffer 


**Return**: The number of bytes written to the buffer, or a negative error code 

### function fs_readdir

```cpp
int fs_readdir(
    const char * path,
    struct fs_dirent * entries,
    uint32_t max_entries
)
```

Read directory entries into a structured buffer. 

**Parameters**: 

  * **path** The path of the directory to read 
  * **entries** The destination entry array 
  * **max_entries** Maximum number of entries to return 


**Return**: Number of entries written, or a negative error code 

### function fs_stat

```cpp
int fs_stat(
    const char * path,
    struct fs_stat * info
)
```

Get metadata about a filesystem node. 

**Parameters**: 

  * **path** The path to inspect 
  * **info** The destination metadata buffer 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_change_dir

```cpp
int fs_change_dir(
    const char * path
)
```

Change the current working directory. 

**Parameters**: 

  * **path** The path of the directory to change to 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_get_cwd

```cpp
const char * fs_get_cwd(
    void 
)
```

Get the current working directory. 

**Return**: The current working directory path 

### function fs_get_cwd_copy

```cpp
int fs_get_cwd_copy(
    char * buffer,
    uint32_t size
)
```

Copy the current working directory into a user buffer. 

**Parameters**: 

  * **buffer** Destination buffer 
  * **size** Size of destination buffer 


**Return**: Number of bytes copied excluding the terminator, or a negative error code 

### function fs_exists

```cpp
int fs_exists(
    const char * path
)
```

Check if a file or directory exists at the specified path. 

**Parameters**: 

  * **path** The path to check 


**Return**: 1 if exists, 0 if not 

### function fs_is_dir

```cpp
int fs_is_dir(
    const char * path
)
```

Check if the path is a directory. 

**Parameters**: 

  * **path** The path to check 


**Return**: 1 if directory, 0 if not 

### function fs_get_size

```cpp
uint32_t fs_get_size(
    const char * path
)
```

Get the size of a file at the specified path. 

**Parameters**: 

  * **path** The path of the file 


**Return**: The size of the file in bytes 

### function fs_clear_cache

```cpp
void fs_clear_cache(
    void 
)
```

Clear the filesystem cache (if any). 

### function fs_enable_disk

```cpp
int fs_enable_disk(
    uint8_t drive
)
```

Enable disk-based filesystem on the specified drive. 

**Parameters**: 

  * **drive** The drive number to enable 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_enable_disk_partition

```cpp
int fs_enable_disk_partition(
    uint8_t drive,
    uint32_t first_lba,
    uint32_t sector_count
)
```

Enable persistent storage from an existing mexFS partition. 

**Parameters**: 

  * **drive** ATA drive number 
  * **first_lba** First sector of the mexFS partition 
  * **sector_count** Number of sectors in the partition 


**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_sync

```cpp
int fs_sync(
    void 
)
```

Disable the disk-based filesystem. 

**Return**: FS_ERR_OK on success, or a negative error code 

### function fs_is_disk_enabled

```cpp
int fs_is_disk_enabled(
    void 
)
```

Check if disk-based filesystem is enabled. 

**Return**: 1 if enabled, 0 if not 

### function fs_open

```cpp
int fs_open(
    const char * path,
    int flags
)
```

Open a file at the specified path. 

**Parameters**: 

  * **path** The path of the file to open 
  * **flags** The flags for opening the file 


**Return**: 0 if successful, -1 if failed 

### function fs_close

```cpp
int fs_close(
    int fd
)
```

Closes a file descriptor. 

**Parameters**: 

  * **fd** The file descriptor to close 


**Return**: 0 if successful, -1 if failed 

### function fs_process_fork

```cpp
void fs_process_fork(
    pid_t parent,
    pid_t child
)
```

Duplicate a process' descriptor state after fork. 

**Parameters**: 

  * **parent** The PID of the parent process. 
  * **child** The PID of the child process. 


### function fs_process_cleanup

```cpp
void fs_process_cleanup(
    pid_t pid
)
```

Cleans up all filesystem descriptors associated with a process. 

**Parameters**: 

  * **pid** The PID of the process to clean up. 


### function fs_pipe

```cpp
int fs_pipe(
    int fds[2]
)
```

Create a pipe and return two file descriptors. 

**Parameters**: 

  * **fds** An array of two integers to hold the read and write file descriptors. 


**Return**: 0 on success, -1 on failure. 

### function fs_dup2

```cpp
int fs_dup2(
    int old_fd,
    int new_fd
)
```

Duplicate a file descriptor to a new file descriptor. 

**Parameters**: 

  * **old_fd** The old file descriptor to duplicate. 
  * **new_fd** The new file descriptor to duplicate to. 


**Return**: 0 on success, -1 on failure. 

### function fs_poll_fd

```cpp
int fs_poll_fd(
    int fd,
    int events
)
```

Poll a file descriptor for events. 

**Parameters**: 

  * **fd** The file descriptor to poll. 
  * **events** The events to poll for (e.g., read, write). 


**Return**: 0 if no events, >0 if events occurred, -1 on error. 

### function fs_fd_is_open

```cpp
int fs_fd_is_open(
    int fd
)
```

Check if a file descriptor is open. 

**Parameters**: 

  * **fd** The file descriptor to check. 


**Return**: 1 if open, 0 if closed. 



## Macros Documentation

### define FS_MAX_NAME

```cpp
#define FS_MAX_NAME 32
```

Simple in-memory filesystem definitions. 

### define FS_MAX_PATH

```cpp
#define FS_MAX_PATH 128
```


### define FS_MAX_FILES

```cpp
#define FS_MAX_FILES 64
```


### define FS_MAX_FILE_SIZE

```cpp
#define FS_MAX_FILE_SIZE CONFIG_FS_MAX_FILE_SIZE
```


### define FS_MAX_DIR_ENTRIES

```cpp
#define FS_MAX_DIR_ENTRIES 16
```


### define FS_MAX_PATH_DEPTH

```cpp
#define FS_MAX_PATH_DEPTH 8
```


### define FS_MAX_OPEN_FILES

```cpp
#define FS_MAX_OPEN_FILES 32
```


### define FS_OPEN_READ

```cpp
#define FS_OPEN_READ 0x01
```


### define FS_OPEN_WRITE

```cpp
#define FS_OPEN_WRITE 0x02
```


### define FS_TYPE_FILE

```cpp
#define FS_TYPE_FILE 0
```


### define FS_TYPE_DIR

```cpp
#define FS_TYPE_DIR 1
```


### define FS_ERR_OK

```cpp
#define FS_ERR_OK 0
```


### define FS_ERR_NOT_FOUND

```cpp
#define FS_ERR_NOT_FOUND (-1)
```


### define FS_ERR_EXISTS

```cpp
#define FS_ERR_EXISTS (-2)
```


### define FS_ERR_FULL

```cpp
#define FS_ERR_FULL (-3)
```


### define FS_ERR_INVALID

```cpp
#define FS_ERR_INVALID (-4)
```


### define FS_ERR_NOT_EMPTY

```cpp
#define FS_ERR_NOT_EMPTY (-5)
```


### define FS_ERR_IS_DIR

```cpp
#define FS_ERR_IS_DIR (-6)
```


### define FS_ERR_NOT_DIR

```cpp
#define FS_ERR_NOT_DIR (-7)
```


## Source code

```cpp
#ifndef KERNEL_FS_H
#define KERNEL_FS_H

#include "../../shared/types.h"
#include "include/config.h"
#include "../shared/fs_abi.h"

#define FS_MAX_NAME         32
#define FS_MAX_PATH         128
#define FS_MAX_FILES        64
#define FS_MAX_FILE_SIZE    CONFIG_FS_MAX_FILE_SIZE
#define FS_MAX_DIR_ENTRIES  16
#define FS_MAX_PATH_DEPTH   8
#define FS_MAX_OPEN_FILES   32
#define FS_OPEN_READ        0x01
#define FS_OPEN_WRITE       0x02

#define FS_TYPE_FILE        0
#define FS_TYPE_DIR         1

#define FS_ERR_OK           0
#define FS_ERR_NOT_FOUND    (-1)
#define FS_ERR_EXISTS       (-2)
#define FS_ERR_FULL         (-3)
#define FS_ERR_INVALID      (-4)
#define FS_ERR_NOT_EMPTY    (-5)
#define FS_ERR_IS_DIR       (-6)
#define FS_ERR_NOT_DIR      (-7)

struct fs_node
{
    char name[FS_MAX_NAME];
    uint8_t type;
    uint8_t used;
    uint32_t size;
    uint32_t parent_idx;
    uint8_t data[FS_MAX_FILE_SIZE];
};

void fs_init(void);

int fs_create_file(const char* path);

int fs_create_dir(const char* path);

int fs_remove(const char* path);

int fs_read(const char* path, char* buffer, uint32_t size);

int fs_write(const char* path, const char* data, uint32_t size);

int fs_read_fd(int fd, char* buffer, uint32_t size);

int fs_write_fd(int fd, const char* data, uint32_t size);

int fs_append(const char* path, const char* data, uint32_t size);

int fs_list_dir(const char* path, char* buffer, uint32_t size);

int fs_readdir(const char* path, struct fs_dirent* entries, uint32_t max_entries);

int fs_stat(const char* path, struct fs_stat* info);

int fs_change_dir(const char* path);

const char* fs_get_cwd(void);

int fs_get_cwd_copy(char* buffer, uint32_t size);

int fs_exists(const char* path);

int fs_is_dir(const char* path);

uint32_t fs_get_size(const char* path);

void fs_clear_cache(void);

int fs_enable_disk(uint8_t drive);

int fs_enable_disk_partition(uint8_t drive, uint32_t first_lba, uint32_t sector_count);

int fs_sync(void);

int fs_is_disk_enabled(void);

int fs_open(const char* path, int flags);

int fs_close(int fd);

void fs_process_fork(pid_t parent, pid_t child);

void fs_process_cleanup(pid_t pid);

int fs_pipe(int fds[2]);

int fs_dup2(int old_fd, int new_fd);

int fs_poll_fd(int fd, int events);

int fs_fd_is_open(int fd);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:00:36 +0000
