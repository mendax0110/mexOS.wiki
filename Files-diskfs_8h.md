---
title: kernel/fs/diskfs.h

---

# kernel/fs/diskfs.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[diskfs_superblock](Classes/structdiskfs__superblock)** <br>Superblock structure (fits in 512-byte sector).  |
| struct | **[diskfs_inode](Classes/structdiskfs__inode)** <br>Inode structure (512 bytes).  |
| struct | **[diskfs_dirent](Classes/structdiskfs__dirent)** <br>Directory entry structure (32 bytes).  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[diskfs_init](Files/diskfs_8h#function-diskfs-init)**(uint8_t drive)<br>Initialize diskfs subsystem.  |
| int | **[diskfs_format](Files/diskfs_8h#function-diskfs-format)**(uint8_t drive)<br>Format a disk with mexFS filesystem.  |
| int | **[diskfs_format_partition](Files/diskfs_8h#function-diskfs-format-partition)**(uint8_t drive, uint32_t first_lba, uint32_t sector_count)<br>Format a mexFS filesystem within an ATA partition range.  |
| int | **[diskfs_mount](Files/diskfs_8h#function-diskfs-mount)**(uint8_t drive)<br>Mount a mexFS filesystem.  |
| int | **[diskfs_mount_partition](Files/diskfs_8h#function-diskfs-mount-partition)**(uint8_t drive, uint32_t first_lba, uint32_t sector_count)<br>Mount a mexFS filesystem within an ATA partition range.  |
| int | **[diskfs_unmount](Files/diskfs_8h#function-diskfs-unmount)**(void )<br>Unmount the current filesystem (flush all caches).  |
| int | **[diskfs_sync](Files/diskfs_8h#function-diskfs-sync)**(void )<br>Sync filesystem (write all cached data to disk).  |
| int | **[diskfs_create](Files/diskfs_8h#function-diskfs-create)**(uint32_t parent_ino, const char * name, uint32_t type)<br>Create a file or directory.  |
| int | **[diskfs_delete](Files/diskfs_8h#function-diskfs-delete)**(uint32_t parent_ino, const char * name)<br>Delete a file or directory.  |
| int | **[diskfs_read](Files/diskfs_8h#function-diskfs-read)**(uint32_t ino, void * buffer, uint32_t offset, uint32_t size)<br>Read data from a file.  |
| int | **[diskfs_write](Files/diskfs_8h#function-diskfs-write)**(uint32_t ino, const void * buffer, uint32_t offset, uint32_t size)<br>Write data to a file.  |
| int | **[diskfs_truncate](Files/diskfs_8h#function-diskfs-truncate)**(uint32_t ino)<br>Truncate a file to zero bytes and release its data blocks.  |
| int | **[diskfs_lookup](Files/diskfs_8h#function-diskfs-lookup)**(uint32_t dir_ino, const char * name)<br>Lookup a file in a directory.  |
| int | **[diskfs_readdir](Files/diskfs_8h#function-diskfs-readdir)**(uint32_t dir_ino, struct [diskfs_dirent](Classes/structdiskfs__dirent) * entries, uint32_t max_entries)<br>Read directory entries.  |
| int | **[diskfs_stat](Files/diskfs_8h#function-diskfs-stat)**(uint32_t ino, struct [diskfs_inode](Classes/structdiskfs__inode) * inode)<br>Get inode information.  |
| int | **[diskfs_is_mounted](Files/diskfs_8h#function-diskfs-is-mounted)**(void )<br>Check if filesystem is mounted.  |
| int | **[diskfs_mount_dev](Files/diskfs_8h#function-diskfs-mount-dev)**(const struct [blockdev_ops](Classes/structblockdev__ops) * dev)<br>Mount a mexFS filesystem from an arbitrary blkdev.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [diskfs_superblock](Classes/structdiskfs__superblock) | **[PACKED](Files/diskfs_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[DISKFS_MAGIC](Files/diskfs_8h#define-diskfs-magic)**  |
|  | **[DISKFS_VERSION](Files/diskfs_8h#define-diskfs-version)**  |
|  | **[DISKFS_SECTOR_SIZE](Files/diskfs_8h#define-diskfs-sector-size)**  |
|  | **[DISKFS_BLOCK_SIZE](Files/diskfs_8h#define-diskfs-block-size)**  |
|  | **[DISKFS_SUPERBLOCK_SECTOR](Files/diskfs_8h#define-diskfs-superblock-sector)**  |
|  | **[DISKFS_INODE_BITMAP_START](Files/diskfs_8h#define-diskfs-inode-bitmap-start)**  |
|  | **[DISKFS_INODE_BITMAP_SECTORS](Files/diskfs_8h#define-diskfs-inode-bitmap-sectors)**  |
|  | **[DISKFS_BLOCK_BITMAP_START](Files/diskfs_8h#define-diskfs-block-bitmap-start)**  |
|  | **[DISKFS_BLOCK_BITMAP_SECTORS](Files/diskfs_8h#define-diskfs-block-bitmap-sectors)**  |
|  | **[DISKFS_INODE_TABLE_START](Files/diskfs_8h#define-diskfs-inode-table-start)**  |
|  | **[DISKFS_INODE_TABLE_SECTORS](Files/diskfs_8h#define-diskfs-inode-table-sectors)**  |
|  | **[DISKFS_DATA_START](Files/diskfs_8h#define-diskfs-data-start)**  |
|  | **[DISKFS_MAX_INODES](Files/diskfs_8h#define-diskfs-max-inodes)**  |
|  | **[DISKFS_MAX_BLOCKS](Files/diskfs_8h#define-diskfs-max-blocks)**  |
|  | **[DISKFS_MAX_FILENAME](Files/diskfs_8h#define-diskfs-max-filename)**  |
|  | **[DISKFS_INODE_SIZE](Files/diskfs_8h#define-diskfs-inode-size)**  |
|  | **[DISKFS_INODES_PER_SECTOR](Files/diskfs_8h#define-diskfs-inodes-per-sector)**  |
|  | **[DISKFS_DIRECT_BLOCKS](Files/diskfs_8h#define-diskfs-direct-blocks)**  |
|  | **[DISKFS_MAX_FILE_SIZE](Files/diskfs_8h#define-diskfs-max-file-size)**  |
|  | **[DISKFS_TYPE_FREE](Files/diskfs_8h#define-diskfs-type-free)**  |
|  | **[DISKFS_TYPE_FILE](Files/diskfs_8h#define-diskfs-type-file)**  |
|  | **[DISKFS_TYPE_DIR](Files/diskfs_8h#define-diskfs-type-dir)**  |


## Functions Documentation

### function diskfs_init

```cpp
int diskfs_init(
    uint8_t drive
)
```

Initialize diskfs subsystem. 

**Parameters**: 

  * **drive** ATA drive number (0 = primary master) 


**Return**: 0 on success, negative on error 

### function diskfs_format

```cpp
int diskfs_format(
    uint8_t drive
)
```

Format a disk with mexFS filesystem. 

**Parameters**: 

  * **drive** ATA drive number 


**Return**: 0 on success, negative on error 

### function diskfs_format_partition

```cpp
int diskfs_format_partition(
    uint8_t drive,
    uint32_t first_lba,
    uint32_t sector_count
)
```

Format a mexFS filesystem within an ATA partition range. 

**Parameters**: 

  * **drive** ATA drive number 
  * **first_lba** First sector of the partition 
  * **sector_count** Number of sectors in the partition 


**Return**: 0 on success, negative on error 

### function diskfs_mount

```cpp
int diskfs_mount(
    uint8_t drive
)
```

Mount a mexFS filesystem. 

**Parameters**: 

  * **drive** ATA drive number 


**Return**: 0 on success, negative on error 

### function diskfs_mount_partition

```cpp
int diskfs_mount_partition(
    uint8_t drive,
    uint32_t first_lba,
    uint32_t sector_count
)
```

Mount a mexFS filesystem within an ATA partition range. 

**Parameters**: 

  * **drive** ATA drive number 
  * **first_lba** First sector of the partition 
  * **sector_count** Number of sectors in the partition 


**Return**: 0 on success, negative on error 

### function diskfs_unmount

```cpp
int diskfs_unmount(
    void 
)
```

Unmount the current filesystem (flush all caches). 

**Return**: 0 on success, negative on error 

### function diskfs_sync

```cpp
int diskfs_sync(
    void 
)
```

Sync filesystem (write all cached data to disk). 

**Return**: 0 on success, negative on error 

### function diskfs_create

```cpp
int diskfs_create(
    uint32_t parent_ino,
    const char * name,
    uint32_t type
)
```

Create a file or directory. 

**Parameters**: 

  * **parent_ino** Parent directory inode number 
  * **name** Filename 
  * **type** File type (DISKFS_TYPE_FILE or DISKFS_TYPE_DIR) 


**Return**: Inode number on success, negative on error 

### function diskfs_delete

```cpp
int diskfs_delete(
    uint32_t parent_ino,
    const char * name
)
```

Delete a file or directory. 

**Parameters**: 

  * **parent_ino** Parent directory inode number 
  * **name** Filename 


**Return**: 0 on success, negative on error 

### function diskfs_read

```cpp
int diskfs_read(
    uint32_t ino,
    void * buffer,
    uint32_t offset,
    uint32_t size
)
```

Read data from a file. 

**Parameters**: 

  * **ino** Inode number 
  * **buffer** Buffer to read into 
  * **offset** Offset in file 
  * **size** Number of bytes to read 


**Return**: Number of bytes read, or negative on error 

### function diskfs_write

```cpp
int diskfs_write(
    uint32_t ino,
    const void * buffer,
    uint32_t offset,
    uint32_t size
)
```

Write data to a file. 

**Parameters**: 

  * **ino** Inode number 
  * **buffer** Buffer to write from 
  * **offset** Offset in file 
  * **size** Number of bytes to write 


**Return**: Number of bytes written, or negative on error 

### function diskfs_truncate

```cpp
int diskfs_truncate(
    uint32_t ino
)
```

Truncate a file to zero bytes and release its data blocks. 

**Parameters**: 

  * **ino** Inode number 


**Return**: 0 on success, negative on error 

### function diskfs_lookup

```cpp
int diskfs_lookup(
    uint32_t dir_ino,
    const char * name
)
```

Lookup a file in a directory. 

**Parameters**: 

  * **dir_ino** Directory inode number 
  * **name** Filename to look up 


**Return**: Inode number on success, negative on error 

### function diskfs_readdir

```cpp
int diskfs_readdir(
    uint32_t dir_ino,
    struct diskfs_dirent * entries,
    uint32_t max_entries
)
```

Read directory entries. 

**Parameters**: 

  * **dir_ino** Directory inode number 
  * **entries** Buffer to store directory entries 
  * **max_entries** Maximum number of entries to read 


**Return**: Number of entries read, or negative on error 

### function diskfs_stat

```cpp
int diskfs_stat(
    uint32_t ino,
    struct diskfs_inode * inode
)
```

Get inode information. 

**Parameters**: 

  * **ino** Inode number 
  * **inode** Buffer to store inode data 


**Return**: 0 on success, negative on error 

### function diskfs_is_mounted

```cpp
int diskfs_is_mounted(
    void 
)
```

Check if filesystem is mounted. 

**Return**: 1 if mounted, 0 if not 

### function diskfs_mount_dev

```cpp
int diskfs_mount_dev(
    const struct blockdev_ops * dev
)
```

Mount a mexFS filesystem from an arbitrary blkdev. 

**Parameters**: 

  * **dev** The block device to mount from 


**Return**: 0 on success, negative on failure 


## Attributes Documentation

### variable PACKED

```cpp
struct diskfs_superblock PACKED;
```



## Macros Documentation

### define DISKFS_MAGIC

```cpp
#define DISKFS_MAGIC 0x6D786673U
```


### define DISKFS_VERSION

```cpp
#define DISKFS_VERSION 4
```


### define DISKFS_SECTOR_SIZE

```cpp
#define DISKFS_SECTOR_SIZE 512
```


### define DISKFS_BLOCK_SIZE

```cpp
#define DISKFS_BLOCK_SIZE 512
```


### define DISKFS_SUPERBLOCK_SECTOR

```cpp
#define DISKFS_SUPERBLOCK_SECTOR 0
```


### define DISKFS_INODE_BITMAP_START

```cpp
#define DISKFS_INODE_BITMAP_START 1
```


### define DISKFS_INODE_BITMAP_SECTORS

```cpp
#define DISKFS_INODE_BITMAP_SECTORS 16
```


### define DISKFS_BLOCK_BITMAP_START

```cpp
#define DISKFS_BLOCK_BITMAP_START 17
```


### define DISKFS_BLOCK_BITMAP_SECTORS

```cpp
#define DISKFS_BLOCK_BITMAP_SECTORS 16
```


### define DISKFS_INODE_TABLE_START

```cpp
#define DISKFS_INODE_TABLE_START 33
```


### define DISKFS_INODE_TABLE_SECTORS

```cpp
#define DISKFS_INODE_TABLE_SECTORS 512
```


### define DISKFS_DATA_START

```cpp
#define DISKFS_DATA_START 545
```


### define DISKFS_MAX_INODES

```cpp
#define DISKFS_MAX_INODES 512
```


### define DISKFS_MAX_BLOCKS

```cpp
#define DISKFS_MAX_BLOCKS 65536
```


### define DISKFS_MAX_FILENAME

```cpp
#define DISKFS_MAX_FILENAME 28
```


### define DISKFS_INODE_SIZE

```cpp
#define DISKFS_INODE_SIZE 512
```


### define DISKFS_INODES_PER_SECTOR

```cpp
#define DISKFS_INODES_PER_SECTOR (DISKFS_SECTOR_SIZE / DISKFS_INODE_SIZE)
```


### define DISKFS_DIRECT_BLOCKS

```cpp
#define DISKFS_DIRECT_BLOCKS 120
```


### define DISKFS_MAX_FILE_SIZE

```cpp
#define DISKFS_MAX_FILE_SIZE (DISKFS_DIRECT_BLOCKS * DISKFS_BLOCK_SIZE)
```


### define DISKFS_TYPE_FREE

```cpp
#define DISKFS_TYPE_FREE 0
```


### define DISKFS_TYPE_FILE

```cpp
#define DISKFS_TYPE_FILE 1
```


### define DISKFS_TYPE_DIR

```cpp
#define DISKFS_TYPE_DIR 2
```


## Source code

```cpp
#ifndef KERNEL_DISKFS_H
#define KERNEL_DISKFS_H

#include "../../shared/types.h"
#include "../drivers/storage/blockdev.h"

#define DISKFS_MAGIC 0x6D786673U   // "mxfs1" in hex
#define DISKFS_VERSION 4
#define DISKFS_SECTOR_SIZE 512
#define DISKFS_BLOCK_SIZE 512

// Disk layout constants
#define DISKFS_SUPERBLOCK_SECTOR 0
#define DISKFS_INODE_BITMAP_START 1
#define DISKFS_INODE_BITMAP_SECTORS 16
#define DISKFS_BLOCK_BITMAP_START 17
#define DISKFS_BLOCK_BITMAP_SECTORS 16
#define DISKFS_INODE_TABLE_START 33
#define DISKFS_INODE_TABLE_SECTORS 512
#define DISKFS_DATA_START 545

// Limits
#define DISKFS_MAX_INODES 512     // Limited by inode table size
#define DISKFS_MAX_BLOCKS 65536   // Limited by bitmap
#define DISKFS_MAX_FILENAME 28      // Fits in dir entry with inode
#define DISKFS_INODE_SIZE 512
#define DISKFS_INODES_PER_SECTOR (DISKFS_SECTOR_SIZE / DISKFS_INODE_SIZE)
#define DISKFS_DIRECT_BLOCKS 120      // Direct block pointers in inode
#define DISKFS_MAX_FILE_SIZE  (DISKFS_DIRECT_BLOCKS * DISKFS_BLOCK_SIZE)

// File types
#define DISKFS_TYPE_FREE 0
#define DISKFS_TYPE_FILE 1
#define DISKFS_TYPE_DIR 2

struct diskfs_superblock
{
    uint32_t magic;
    uint32_t version;
    uint32_t total_inodes;
    uint32_t total_blocks;
    uint32_t free_inodes;
    uint32_t free_blocks;
    uint32_t root_inode;
    uint32_t block_size;
    uint8_t pad[480];
} PACKED;

struct diskfs_inode
{
    uint32_t type;
    uint32_t size;
    uint32_t blocks[DISKFS_DIRECT_BLOCKS];
    uint32_t ctime;
    uint32_t mtime;
    uint32_t parent_inode;
    uint8_t pad[12];
} PACKED;

struct diskfs_dirent
{
    uint32_t inode;
    char     name[DISKFS_MAX_FILENAME];
} PACKED;

int diskfs_init(uint8_t drive);

int diskfs_format(uint8_t drive);

int diskfs_format_partition(uint8_t drive, uint32_t first_lba, uint32_t sector_count);

int diskfs_mount(uint8_t drive);

int diskfs_mount_partition(uint8_t drive, uint32_t first_lba, uint32_t sector_count);

int diskfs_unmount(void);

int diskfs_sync(void);

int diskfs_create(uint32_t parent_ino, const char* name, uint32_t type);

int diskfs_delete(uint32_t parent_ino, const char* name);

int diskfs_read(uint32_t ino, void* buffer, uint32_t offset, uint32_t size);

int diskfs_write(uint32_t ino, const void* buffer, uint32_t offset, uint32_t size);

int diskfs_truncate(uint32_t ino);

int diskfs_lookup(uint32_t dir_ino, const char* name);

int diskfs_readdir(uint32_t dir_ino, struct diskfs_dirent* entries, uint32_t max_entries);

int diskfs_stat(uint32_t ino, struct diskfs_inode* inode);

int diskfs_is_mounted(void);

int diskfs_mount_dev(const struct blockdev_ops* dev);

#endif // KERNEL_DISKFS_H
```


-------------------------------

Updated on 2026-12-06 at 13:26:11 +0000
