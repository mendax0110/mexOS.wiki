---
title: kernel/fs/diskfs.c

---

# kernel/fs/diskfs.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[diskfs_ata_partition](Classes/structdiskfs__ata__partition)** <br>Represents a mounted diskfs filesystem.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[diskfs_ata_read_sectors](Files/diskfs_8c#function-diskfs-ata-read-sectors)**(void * ctx, const uint32_t lba, const uint8_t sector_count, void * buffer)<br>diskfs_ata_read_sectors - Read sectors from an ATA device  |
| int | **[diskfs_ata_write_sectors](Files/diskfs_8c#function-diskfs-ata-write-sectors)**(void * ctx, const uint32_t lba, const uint8_t sector_count, void * buffer)<br>diskfs_ata_write_sectors - Write sectors to an ATA device  |
| int | **[diskfs_partition_read_sectors](Files/diskfs_8c#function-diskfs-partition-read-sectors)**(void * ctx, const uint32_t lba, const uint8_t sector_count, void * buffer)<br>diskfs_partition_read_sectors - Read sectors from a diskfs partition  |
| int | **[diskfs_partition_write_sectors](Files/diskfs_8c#function-diskfs-partition-write-sectors)**(void * ctx, const uint32_t lba, const uint8_t sector_count, void * buffer)<br>diskfs_partition_write_sectors - Write sectors to a diskfs partition  |
| void | **[bitmap_set](Files/diskfs_8c#function-bitmap-set)**(uint8_t * bitmap, const uint32_t bit)<br>bitmap_set - Set a bit in a bitmap  |
| void | **[bitmap_clear](Files/diskfs_8c#function-bitmap-clear)**(uint8_t * bitmap, const uint32_t bit)<br>bitmap_clear - Clear a bit in a bitmap  |
| int | **[bitmap_test](Files/diskfs_8c#function-bitmap-test)**(const uint8_t * bitmap, const uint32_t bit)<br>bitmap_test - Test if a bit is set in a bitmap  |
| int | **[bitmap_find_free](Files/diskfs_8c#function-bitmap-find-free)**(const uint8_t * bitmap, const uint32_t max_bits)<br>bitmap_find_free - Find the first free bit in a bitmap  |
| int | **[read_superblock](Files/diskfs_8c#function-read-superblock)**()<br>read_superblock - Read the superblock from the mounted device  |
| int | **[write_superblock](Files/diskfs_8c#function-write-superblock)**()<br>write_superblock - Write the superblock to the mounted device  |
| int | **[read_bitmaps](Files/diskfs_8c#function-read-bitmaps)**()<br>read_bitmaps - Read the inode and block bitmaps from the mounted device  |
| int | **[write_bitmaps](Files/diskfs_8c#function-write-bitmaps)**()<br>write_bitmaps - Write the inode and block bitmaps to the mounted device  |
| int | **[read_inode](Files/diskfs_8c#function-read-inode)**(const uint32_t ino, struct [diskfs_inode](Classes/structdiskfs__inode) * inode)<br>read_inode - Read an inode from the mounted device  |
| int | **[write_inode](Files/diskfs_8c#function-write-inode)**(const uint32_t ino, const struct [diskfs_inode](Classes/structdiskfs__inode) * inode)<br>write_inode - Write an inode to the mounted device  |
| int | **[alloc_block](Files/diskfs_8c#function-alloc-block)**(void )<br>alloc_block - Allocate a block from the mounted device  |
| void | **[free_block](Files/diskfs_8c#function-free-block)**(const uint32_t block)<br>free_block - Free a block on the mounted device  |
| int | **[alloc_inode](Files/diskfs_8c#function-alloc-inode)**(void )<br>alloc_inode - Allocate an inode from the mounted device  |
| void | **[free_inode](Files/diskfs_8c#function-free-inode)**(const uint32_t ino)<br>free_inode - Free an inode on the mounted device  |
| int | **[diskfs_format_device](Files/diskfs_8c#function-diskfs-format-device)**(const struct [blockdev_ops](Classes/structblockdev__ops) * dev)<br>diskfs_format_device - Format a block device with the diskfs filesystem  |
| int | **[diskfs_format](Files/diskfs_8c#function-diskfs-format)**(uint8_t drive)<br>Format a disk with mexFS filesystem.  |
| int | **[diskfs_format_partition](Files/diskfs_8c#function-diskfs-format-partition)**(uint8_t drive, uint32_t first_lba, uint32_t sector_count)<br>Format a mexFS filesystem within an ATA partition range.  |
| int | **[diskfs_mount_dev](Files/diskfs_8c#function-diskfs-mount-dev)**(const struct [blockdev_ops](Classes/structblockdev__ops) * dev)<br>Mount a mexFS filesystem from an arbitrary blkdev.  |
| int | **[diskfs_mount](Files/diskfs_8c#function-diskfs-mount)**(uint8_t drive)<br>Mount a mexFS filesystem.  |
| int | **[diskfs_mount_partition](Files/diskfs_8c#function-diskfs-mount-partition)**(uint8_t drive, uint32_t first_lba, uint32_t sector_count)<br>Mount a mexFS filesystem within an ATA partition range.  |
| int | **[diskfs_unmount](Files/diskfs_8c#function-diskfs-unmount)**(void )<br>Unmount the current filesystem (flush all caches).  |
| int | **[diskfs_sync](Files/diskfs_8c#function-diskfs-sync)**(void )<br>Sync filesystem (write all cached data to disk).  |
| int | **[diskfs_init](Files/diskfs_8c#function-diskfs-init)**(uint8_t drive)<br>Initialize diskfs subsystem.  |
| int | **[diskfs_create](Files/diskfs_8c#function-diskfs-create)**(uint32_t parent_ino, const char * name, uint32_t type)<br>Create a file or directory.  |
| int | **[diskfs_lookup](Files/diskfs_8c#function-diskfs-lookup)**(uint32_t dir_ino, const char * name)<br>Lookup a file in a directory.  |
| int | **[diskfs_read](Files/diskfs_8c#function-diskfs-read)**(uint32_t ino, void * buffer, uint32_t offset, uint32_t size)<br>Read data from a file.  |
| int | **[diskfs_write](Files/diskfs_8c#function-diskfs-write)**(uint32_t ino, const void * buffer, uint32_t offset, uint32_t size)<br>Write data to a file.  |
| int | **[diskfs_truncate](Files/diskfs_8c#function-diskfs-truncate)**(uint32_t ino)<br>Truncate a file to zero bytes and release its data blocks.  |
| int | **[diskfs_readdir](Files/diskfs_8c#function-diskfs-readdir)**(uint32_t dir_ino, struct [diskfs_dirent](Classes/structdiskfs__dirent) * entries, uint32_t max_entries)<br>Read directory entries.  |
| int | **[diskfs_stat](Files/diskfs_8c#function-diskfs-stat)**(uint32_t ino, struct [diskfs_inode](Classes/structdiskfs__inode) * inode)<br>Get inode information.  |
| int | **[diskfs_delete](Files/diskfs_8c#function-diskfs-delete)**(uint32_t parent_ino, const char * name)<br>Delete a file or directory.  |
| int | **[diskfs_is_mounted](Files/diskfs_8c#function-diskfs-is-mounted)**(void )<br>Check if filesystem is mounted.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [blockdev_ops](Classes/structblockdev__ops) | **[mounted_dev_storage](Files/diskfs_8c#variable-mounted-dev-storage)**  |
| const struct [blockdev_ops](Classes/structblockdev__ops) * | **[mounted_dev](Files/diskfs_8c#variable-mounted-dev)**  |
| struct [diskfs_ata_partition](Classes/structdiskfs__ata__partition) | **[ata_partition](Files/diskfs_8c#variable-ata-partition)**  |
| struct [diskfs_superblock](Classes/structdiskfs__superblock) | **[superblock](Files/diskfs_8c#variable-superblock)**  |
| uint8_t[DISKFS_INODE_BITMAP_SECTORS *DISKFS_SECTOR_SIZE] | **[inode_bitmap](Files/diskfs_8c#variable-inode-bitmap)**  |
| uint8_t[DISKFS_BLOCK_BITMAP_SECTORS *DISKFS_SECTOR_SIZE] | **[block_bitmap](Files/diskfs_8c#variable-block-bitmap)**  |
| struct [diskfs_inode](Classes/structdiskfs__inode)[8] | **[inode_cache](Files/diskfs_8c#variable-inode-cache)**  |
| uint32_t[8] | **[inode_cache_num](Files/diskfs_8c#variable-inode-cache-num)**  |
| uint8_t[8] | **[inode_cache_valid](Files/diskfs_8c#variable-inode-cache-valid)**  |


## Functions Documentation

### function diskfs_ata_read_sectors

```cpp
static int diskfs_ata_read_sectors(
    void * ctx,
    const uint32_t lba,
    const uint8_t sector_count,
    void * buffer
)
```

diskfs_ata_read_sectors - Read sectors from an ATA device 

**Parameters**: 

  * **ctx** The context pointer, which is the ATA device number cast to void* 
  * **lba** The logical block address to start reading from 
  * **sector_count** The number of sectors to read 
  * **buffer** The buffer to read the data into 


**Return**: 0 on success, negative error code on failure 

### function diskfs_ata_write_sectors

```cpp
static int diskfs_ata_write_sectors(
    void * ctx,
    const uint32_t lba,
    const uint8_t sector_count,
    void * buffer
)
```

diskfs_ata_write_sectors - Write sectors to an ATA device 

**Parameters**: 

  * **ctx** The context pointer, which is the ATA device number cast to void* 
  * **lba** The logical block address to start writing to 
  * **sector_count** The number of sectors to write 
  * **buffer** The buffer containing the data to write 


**Return**: 0 on success, negative error code on failure 

### function diskfs_partition_read_sectors

```cpp
static int diskfs_partition_read_sectors(
    void * ctx,
    const uint32_t lba,
    const uint8_t sector_count,
    void * buffer
)
```

diskfs_partition_read_sectors - Read sectors from a diskfs partition 

**Parameters**: 

  * **ctx** The context pointer, which is a pointer to a [diskfs_ata_partition](Classes/structdiskfs__ata__partition) structure 
  * **lba** The logical block address to start reading from 
  * **sector_count** The number of sectors to read 
  * **buffer** The buffer to read the data into 


**Return**: 0 on success, negative error code on failure 

### function diskfs_partition_write_sectors

```cpp
static int diskfs_partition_write_sectors(
    void * ctx,
    const uint32_t lba,
    const uint8_t sector_count,
    void * buffer
)
```

diskfs_partition_write_sectors - Write sectors to a diskfs partition 

**Parameters**: 

  * **ctx** The context pointer, which is a pointer to a [diskfs_ata_partition](Classes/structdiskfs__ata__partition) structure 
  * **lba** The logical block address to start writing to 
  * **sector_count** The number of sectors to write 
  * **buffer** The buffer containing the data to write 


**Return**: 0 on success, negative error code on failure 

### function bitmap_set

```cpp
static void bitmap_set(
    uint8_t * bitmap,
    const uint32_t bit
)
```

bitmap_set - Set a bit in a bitmap 

**Parameters**: 

  * **bitmap** The bitmap to modify 
  * **bit** The bit to set 


### function bitmap_clear

```cpp
static void bitmap_clear(
    uint8_t * bitmap,
    const uint32_t bit
)
```

bitmap_clear - Clear a bit in a bitmap 

**Parameters**: 

  * **bitmap** The bitmap to modify 
  * **bit** The bit to clear 


### function bitmap_test

```cpp
static int bitmap_test(
    const uint8_t * bitmap,
    const uint32_t bit
)
```

bitmap_test - Test if a bit is set in a bitmap 

**Parameters**: 

  * **bitmap** The bitmap to test 
  * **bit** The bit to test 


**Return**: 1 if the bit is set, 0 if it is clear 

### function bitmap_find_free

```cpp
static int bitmap_find_free(
    const uint8_t * bitmap,
    const uint32_t max_bits
)
```

bitmap_find_free - Find the first free bit in a bitmap 

**Parameters**: 

  * **bitmap** The bitmap to search 
  * **max_bits** The maximum number of bits to search 


**Return**: The index of the first free bit, or -1 if none are free 

### function read_superblock

```cpp
static int read_superblock()
```

read_superblock - Read the superblock from the mounted device 

**Return**: 0 on success, negative error code on failure 

### function write_superblock

```cpp
static int write_superblock()
```

write_superblock - Write the superblock to the mounted device 

**Return**: 0 on success, negative error code on failure 

### function read_bitmaps

```cpp
static int read_bitmaps()
```

read_bitmaps - Read the inode and block bitmaps from the mounted device 

**Return**: 0 on success, negative error code on failure 

### function write_bitmaps

```cpp
static int write_bitmaps()
```

write_bitmaps - Write the inode and block bitmaps to the mounted device 

**Return**: 0 on success, negative error code on failure 

### function read_inode

```cpp
static int read_inode(
    const uint32_t ino,
    struct diskfs_inode * inode
)
```

read_inode - Read an inode from the mounted device 

**Parameters**: 

  * **ino** The inode number to read 
  * **inode** The inode structure to fill with data 


**Return**: 0 on success, negative error code on failure 

### function write_inode

```cpp
static int write_inode(
    const uint32_t ino,
    const struct diskfs_inode * inode
)
```

write_inode - Write an inode to the mounted device 

**Parameters**: 

  * **ino** The inode number to write 
  * **inode** The inode structure containing data to write 


**Return**: 0 on success, negative error code on failure 

### function alloc_block

```cpp
static int alloc_block(
    void 
)
```

alloc_block - Allocate a block from the mounted device 

**Return**: The block number on success, negative error code on failure 

### function free_block

```cpp
static void free_block(
    const uint32_t block
)
```

free_block - Free a block on the mounted device 

**Parameters**: 

  * **block** The block number to free 


### function alloc_inode

```cpp
static int alloc_inode(
    void 
)
```

alloc_inode - Allocate an inode from the mounted device 

**Return**: The inode number on success, negative error code on failure 

### function free_inode

```cpp
static void free_inode(
    const uint32_t ino
)
```

free_inode - Free an inode on the mounted device 

**Parameters**: 

  * **ino** The inode number to free 


### function diskfs_format_device

```cpp
static int diskfs_format_device(
    const struct blockdev_ops * dev
)
```

diskfs_format_device - Format a block device with the diskfs filesystem 

**Parameters**: 

  * **dev** The block device operations to use for formatting 


**Return**: 0 on success, negative error code on failure 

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

### function diskfs_is_mounted

```cpp
int diskfs_is_mounted(
    void 
)
```

Check if filesystem is mounted. 

**Return**: 1 if mounted, 0 if not 


## Attributes Documentation

### variable mounted_dev_storage

```cpp
static struct blockdev_ops mounted_dev_storage;
```


### variable mounted_dev

```cpp
static const struct blockdev_ops * mounted_dev = NULL;
```


### variable ata_partition

```cpp
static struct diskfs_ata_partition ata_partition;
```


### variable superblock

```cpp
static struct diskfs_superblock superblock;
```


### variable inode_bitmap

```cpp
static uint8_t[DISKFS_INODE_BITMAP_SECTORS *DISKFS_SECTOR_SIZE] inode_bitmap;
```


### variable block_bitmap

```cpp
static uint8_t[DISKFS_BLOCK_BITMAP_SECTORS *DISKFS_SECTOR_SIZE] block_bitmap;
```


### variable inode_cache

```cpp
static struct diskfs_inode[8] inode_cache;
```


### variable inode_cache_num

```cpp
static uint32_t[8] inode_cache_num;
```


### variable inode_cache_valid

```cpp
static uint8_t[8] inode_cache_valid;
```



## Source code

```cpp
#include "diskfs.h"
#include "drivers/storage/ata.h"
#include "lib/log.h"
#include "lib/string.h"
#include "sched/timer.h"
#include "ui/console.h"

static struct blockdev_ops mounted_dev_storage;
static const struct blockdev_ops* mounted_dev = NULL;

struct diskfs_ata_partition
{
    uint8_t drive;
    uint32_t first_lba;
    uint32_t sector_count;
};

static struct diskfs_ata_partition ata_partition;

static struct diskfs_superblock superblock;
static uint8_t inode_bitmap[DISKFS_INODE_BITMAP_SECTORS * DISKFS_SECTOR_SIZE];
static uint8_t block_bitmap[DISKFS_BLOCK_BITMAP_SECTORS * DISKFS_SECTOR_SIZE];

static struct diskfs_inode inode_cache[8];
static uint32_t inode_cache_num[8];
static uint8_t inode_cache_valid[8];

static int diskfs_ata_read_sectors(void* ctx, const uint32_t lba, const uint8_t sector_count, void* buffer)
{
    return ata_read_sectors((uint8_t)(uintptr_t)ctx, lba, sector_count, buffer);
}

static int diskfs_ata_write_sectors(void* ctx, const uint32_t lba, const uint8_t sector_count, void* buffer)
{
    return ata_write_sectors((uint8_t)(uintptr_t)ctx, lba, sector_count, buffer);
}

static int diskfs_partition_read_sectors(void* ctx, const uint32_t lba, const uint8_t sector_count, void* buffer)
{
    const struct diskfs_ata_partition* partition = ctx;
    if (!partition || lba > partition->sector_count ||
        sector_count > partition->sector_count - lba ||
        lba > UINT32_MAX - partition->first_lba)
    {
        return -1;
    }

    return ata_read_sectors(partition->drive, partition->first_lba + lba, sector_count, buffer);
}

static int diskfs_partition_write_sectors(void* ctx, const uint32_t lba, const uint8_t sector_count, void* buffer)
{
    const struct diskfs_ata_partition* partition = ctx;
    if (!partition || lba > partition->sector_count ||
        sector_count > partition->sector_count - lba ||
        lba > UINT32_MAX - partition->first_lba)
    {
        return -1;
    }

    return ata_write_sectors(partition->drive, partition->first_lba + lba, sector_count, buffer);
}

static void bitmap_set(uint8_t* bitmap, const uint32_t bit)
{
    bitmap[bit / 8] |= (1 << (bit % 8));
}

static void bitmap_clear(uint8_t* bitmap, const uint32_t bit)
{
    bitmap[bit / 8] &= ~(1 << (bit % 8));
}

static int bitmap_test(const uint8_t* bitmap, const uint32_t bit)
{
    return (bitmap[bit / 8] & (1 << (bit % 8))) != 0;
}

static int bitmap_find_free(const uint8_t* bitmap, const uint32_t max_bits)
{
    for (uint32_t i = 0; i < max_bits; i++)
    {
        if (!bitmap_test(bitmap, i))
        {
            return (int)i;
        }
    }
    return -1;
}

static int read_superblock()
{
    return mounted_dev->read_sectors(mounted_dev->ctx, DISKFS_SUPERBLOCK_SECTOR, 1, &superblock);
}

static int write_superblock()
{
    return mounted_dev->write_sectors(mounted_dev->ctx, DISKFS_SUPERBLOCK_SECTOR, 1, &superblock);
}

static int read_bitmaps()
{
    const int ret = mounted_dev->read_sectors(mounted_dev->ctx, DISKFS_INODE_BITMAP_START,
                                DISKFS_INODE_BITMAP_SECTORS, inode_bitmap);
    if (ret != 0) return ret;

    return mounted_dev->read_sectors(mounted_dev->ctx, DISKFS_BLOCK_BITMAP_START,
                        DISKFS_BLOCK_BITMAP_SECTORS, block_bitmap);
}

static int write_bitmaps()
{
    const int ret = mounted_dev->write_sectors(mounted_dev->ctx, DISKFS_INODE_BITMAP_START,
                            DISKFS_INODE_BITMAP_SECTORS, inode_bitmap);
    if (ret != 0) return ret;

    return mounted_dev->write_sectors(mounted_dev->ctx, DISKFS_BLOCK_BITMAP_START,
                        DISKFS_BLOCK_BITMAP_SECTORS, block_bitmap);
}

static int read_inode(const uint32_t ino, struct diskfs_inode* inode)
{
    if (ino >= DISKFS_MAX_INODES)
    {
        return -1;
    }

    for (int i = 0; i < 8; i++)
    {
        if (inode_cache_valid[i] && inode_cache_num[i] == ino)
        {
            memcpy(inode, &inode_cache[i], sizeof(struct diskfs_inode));
            return 0;
        }
    }

    const uint32_t sector = DISKFS_INODE_TABLE_START + (ino / DISKFS_INODES_PER_SECTOR);
    const uint32_t offset = (ino % DISKFS_INODES_PER_SECTOR) * DISKFS_INODE_SIZE;

    uint8_t sector_buf[DISKFS_SECTOR_SIZE];
    const int ret = mounted_dev->read_sectors(mounted_dev->ctx, sector, 1, sector_buf);
    if (ret != 0)
    {
        return ret;
    }

    memcpy(inode, sector_buf + offset, sizeof(struct diskfs_inode));

    static int cache_idx = 0;
    inode_cache_num[cache_idx] = ino;
    memcpy(&inode_cache[cache_idx], inode, sizeof(struct diskfs_inode));
    inode_cache_valid[cache_idx] = 1;
    cache_idx = (cache_idx + 1) % 8;

    return 0;
}

static int write_inode(const uint32_t ino, const struct diskfs_inode* inode)
{
    if (ino >= DISKFS_MAX_INODES)
    {
        return -1;
    }

    const uint32_t sector = DISKFS_INODE_TABLE_START + (ino / DISKFS_INODES_PER_SECTOR);
    const uint32_t offset = (ino % DISKFS_INODES_PER_SECTOR) * DISKFS_INODE_SIZE;

    uint8_t sector_buf[DISKFS_SECTOR_SIZE];
    int ret = mounted_dev->read_sectors(mounted_dev->ctx, sector, 1, sector_buf);
    if (ret != 0)
    {
        return ret;
    }

    memcpy(sector_buf + offset, inode, sizeof(struct diskfs_inode));

    ret = mounted_dev->write_sectors(mounted_dev->ctx, sector, 1, sector_buf);
    if (ret != 0)
    {
        return ret;
    }

    for (int i = 0; i < 8; i++)
    {
        if (inode_cache_valid[i] && inode_cache_num[i] == ino)
        {
            memcpy(&inode_cache[i], inode, sizeof(struct diskfs_inode));
            break;
        }
    }

    return 0;
}

static int alloc_block(void)
{
    const int block = bitmap_find_free(block_bitmap, superblock.total_blocks);
    if (block < 0)
    {
        return -1;
    }

    bitmap_set(block_bitmap, (uint32_t)block);
    superblock.free_blocks--;

    return block;
}

static void free_block(const uint32_t block)
{
    if (block >= superblock.total_blocks)
    {
        return;
    }

    bitmap_clear(block_bitmap, block);
    superblock.free_blocks++;
}

static int alloc_inode(void)
{
    const int ino = bitmap_find_free(inode_bitmap, superblock.total_inodes);
    if (ino < 0)
    {
        return -1;
    }

    bitmap_set(inode_bitmap, (uint32_t)ino);
    superblock.free_inodes--;

    return ino;
}

static void free_inode(const uint32_t ino)
{
    if (ino >= superblock.total_inodes)
    {
        return;
    }

    bitmap_clear(inode_bitmap, ino);
    superblock.free_inodes++;
}

static int diskfs_format_device(const struct blockdev_ops* dev)
{
    if (!dev || !dev->read_sectors || !dev->write_sectors)
    {
        log_error("diskfs_format_device: invalid block device");
        return -1;
    }

    mounted_dev_storage = *dev;
    mounted_dev = &mounted_dev_storage;
    log_info_fmt("Formatting device '%s'...", dev->name ? dev->name : "?");

    memset(&superblock, 0, sizeof(superblock));
    superblock.magic = DISKFS_MAGIC;
    superblock.version = DISKFS_VERSION;
    superblock.total_inodes = DISKFS_MAX_INODES;
    superblock.total_blocks = DISKFS_MAX_BLOCKS;
    superblock.free_inodes = DISKFS_MAX_INODES - 1;
    superblock.free_blocks = DISKFS_MAX_BLOCKS - 1;
    superblock.root_inode = 0;
    superblock.block_size = DISKFS_BLOCK_SIZE;

    memset(inode_bitmap, 0, sizeof(inode_bitmap));
    memset(block_bitmap, 0, sizeof(block_bitmap));

    bitmap_set(inode_bitmap, 0);
    bitmap_set(block_bitmap, 0);

    if (write_superblock() != 0)
    {
        console_write("diskfs_format: failed to write superblock\n");
        log_error("diskfs_format: failed to write superblock");
        goto failed;
    }

    if (mounted_dev->write_sectors(mounted_dev->ctx, DISKFS_INODE_BITMAP_START, DISKFS_INODE_BITMAP_SECTORS, inode_bitmap) != 0 ||
        mounted_dev->write_sectors(mounted_dev->ctx, DISKFS_BLOCK_BITMAP_START, DISKFS_BLOCK_BITMAP_SECTORS, block_bitmap) != 0)
    {
        console_write("diskfs_format: failed to write bitmaps\n");
        log_error("diskfs_format: failed to write bitmaps");
        goto failed;
    }

    struct diskfs_inode root;
    memset(&root, 0, sizeof(root));
    root.type = DISKFS_TYPE_DIR;
    root.size = 0;
    root.parent_inode = 0;
    root.ctime = timer_get_ticks();
    root.mtime = root.ctime;

    uint8_t inode_sector[DISKFS_SECTOR_SIZE];
    memset(inode_sector, 0, sizeof(inode_sector));
    memcpy(inode_sector, &root, sizeof(root));

    if (mounted_dev->write_sectors(mounted_dev->ctx, DISKFS_INODE_TABLE_START, 1, inode_sector) != 0)
    {
        console_write("diskfs_format: failed to write root inode\n");
        log_error("diskfs_format: failed to write root inode");
        goto failed;
    }

    mounted_dev = NULL;
    log_info("Format complete");
    return 0;

failed:
    mounted_dev = NULL;
    return -1;
}

int diskfs_format(const uint8_t drive)
{
    if (!ata_drive_exists(drive))
    {
        log_error_fmt("diskfs_format: drive does not exist (%d)", drive);
        return -1;
    }

    const struct blockdev_ops ata_ops = {
        .read_sectors = diskfs_ata_read_sectors,
        .write_sectors = diskfs_ata_write_sectors,
        .ctx = (void*)(uintptr_t)drive,
        .name = "ata",
    };

    return diskfs_format_device(&ata_ops);
}

int diskfs_format_partition(const uint8_t drive, const uint32_t first_lba, const uint32_t sector_count)
{
    const uint32_t minimum_sectors = DISKFS_DATA_START + DISKFS_MAX_BLOCKS;
    const uint32_t drive_sectors = ata_get_drive_size(drive);
    if (!drive_sectors || sector_count < minimum_sectors || first_lba > drive_sectors || sector_count > drive_sectors - first_lba)
    {
        log_error_fmt("diskfs_format_partition: invalid ATA partition range (%d, %u, %u)", drive, first_lba, sector_count);
        return -1;
    }

    ata_partition.drive = drive;
    ata_partition.first_lba = first_lba;
    ata_partition.sector_count = sector_count;
    const struct blockdev_ops partition_ops = {
        .read_sectors = diskfs_partition_read_sectors,
        .write_sectors = diskfs_partition_write_sectors,
        .ctx = &ata_partition,
        .name = "ata-partition",
    };

    return diskfs_format_device(&partition_ops);
}

int diskfs_mount_dev(const struct blockdev_ops* dev)
{
    if (!dev || !dev->read_sectors || !dev->write_sectors)
    {
        log_error("diskfs_mount_dev: invalid block device ops");
        return -1;
    }

    log_info_fmt("Mounting device '%s'...", dev->name ? dev->name : "?");

    mounted_dev_storage = *dev;
    mounted_dev = &mounted_dev_storage;

    if (read_superblock() != 0)
    {
        log_error("diskfs_mount_dev: failed to read superblock");
        mounted_dev = NULL;
        return -1;
    }

    if (superblock.magic != DISKFS_MAGIC)
    {
        log_error("diskfs_mount_dev: invalid magic number");
        mounted_dev = NULL;
        return -1;
    }

    if (superblock.version != DISKFS_VERSION)
    {
        log_error("diskfs_mount_dev: unsupported filesystem version");
        mounted_dev = NULL;
        return -1;
    }

    if (read_bitmaps() != 0)
    {
        log_error("diskfs_mount_dev: failed to read bitmaps");
        mounted_dev = NULL;
        return -1;
    }

    memset(inode_cache_valid, 0, sizeof(inode_cache_valid));

    struct diskfs_inode root;
    if (read_inode(superblock.root_inode, &root) != 0 || root.type != DISKFS_TYPE_DIR)
    {
        log_error("diskfs_mount_dev: invalid root inode");
        mounted_dev = NULL;
        return -1;
    }

    log_info_fmt("Mounted '%s' successfully (%d free inodes, %d free blocks)",
                dev->name ? dev->name : "?", superblock.free_inodes, superblock.free_blocks);

    return 0;
}

int diskfs_mount(const uint8_t drive)
{
    if (!ata_drive_exists(drive))
    {
        log_error_fmt("diskfs_mount: drive does not exist (%d)", drive);
        return -1;
    }

    const struct blockdev_ops ata_ops = {
        .read_sectors = diskfs_ata_read_sectors,
        .write_sectors = diskfs_ata_write_sectors,
        .ctx = (void*)(uintptr_t)drive,
        .name = "ata",
    };

    return diskfs_mount_dev(&ata_ops);
}

int diskfs_mount_partition(const uint8_t drive, const uint32_t first_lba, const uint32_t sector_count)
{
    const uint32_t minimum_sectors = DISKFS_DATA_START + DISKFS_MAX_BLOCKS;
    const uint32_t drive_sectors = ata_get_drive_size(drive);
    if (!drive_sectors || sector_count < minimum_sectors || first_lba > drive_sectors || sector_count > drive_sectors - first_lba)
    {
        log_error_fmt("diskfs_mount_partition: invalid ATA partition range (%d, %u, %u)", drive, first_lba, sector_count);
        return -1;
    }

    ata_partition.drive = drive;
    ata_partition.first_lba = first_lba;
    ata_partition.sector_count = sector_count;
    const struct blockdev_ops partition_ops = {
        .read_sectors = diskfs_partition_read_sectors,
        .write_sectors = diskfs_partition_write_sectors,
        .ctx = &ata_partition,
        .name = "ata-partition",
    };

    return diskfs_mount_dev(&partition_ops);
}

int diskfs_unmount(void)
{
    if (!mounted_dev)
    {
        return -1;
    }

    log_info("Unmounting...");
    diskfs_sync();
    mounted_dev = NULL;

    return 0;
}

int diskfs_sync(void)
{
    if (!mounted_dev)
    {
        return -1;
    }

    write_superblock();
    write_bitmaps();

    return 0;
}

int diskfs_init(const uint8_t drive)
{
    if (diskfs_mount(drive) == 0)
    {
        log_info_fmt("Existing filesystem found on drive %d", drive);
        return 0;
    }

    log_warn("No valid filesystem found, formatting...");
    if (diskfs_format(drive) != 0)
    {
        return -1;
    }

    return diskfs_mount(drive);
}

int diskfs_create(const uint32_t parent_ino, const char* name, const uint32_t type)
{
    if (!mounted_dev)
    {
        return -1;
    }

    if (strlen(name) >= DISKFS_MAX_FILENAME)
    {
        return -1;
    }

    struct diskfs_inode parent;
    if (read_inode(parent_ino, &parent) != 0)
    {
        return -1;
    }

    if (parent.type != DISKFS_TYPE_DIR)
    {
        return -1;
    }

    if (diskfs_lookup(parent_ino, name) >= 0)
    {
        return -2;
    }

    const int ino = alloc_inode();
    if (ino < 0)
    {
        return -3;
    }

    struct diskfs_inode new_inode;
    memset(&new_inode, 0, sizeof(new_inode));
    new_inode.type = type;
    new_inode.size = 0;
    new_inode.parent_inode = parent_ino;
    new_inode.ctime = timer_get_ticks();
    new_inode.mtime = new_inode.ctime;

    if (write_inode((uint32_t)ino, &new_inode) != 0)
    {
        free_inode((uint32_t)ino);
        return -1;
    }

    struct diskfs_dirent new_entry;
    new_entry.inode = (uint32_t)ino;
    strncpy(new_entry.name, name, DISKFS_MAX_FILENAME - 1);
    new_entry.name[DISKFS_MAX_FILENAME - 1] = '\0';

    const int ret = diskfs_write(parent_ino, &new_entry, parent.size, sizeof(new_entry));
    if (ret < 0)
    {
        free_inode((uint32_t)ino);
        return -1;
    }

    diskfs_sync();

    return ino;
}

int diskfs_lookup(const uint32_t dir_ino, const char* name)
{
    if (!mounted_dev)
    {
        return -1;
    }

    struct diskfs_inode dir;
    if (read_inode(dir_ino, &dir) != 0)
    {
        return -1;
    }

    if (dir.type != DISKFS_TYPE_DIR)
    {
        return -1;
    }

    const uint32_t num_entries = dir.size / sizeof(struct diskfs_dirent);

    for (uint32_t i = 0; i < num_entries; i++)
    {
        struct diskfs_dirent entry;
        const int ret = diskfs_read(dir_ino, &entry, i * sizeof(entry), sizeof(entry));
        if (ret < 0)
        {
            break;
        }

        if (entry.inode != 0 && strcmp(entry.name, name) == 0)
        {
            return (int)entry.inode;
        }
    }

    return -1;
}

int diskfs_read(const uint32_t ino, void* buffer, const uint32_t offset, uint32_t size)
{
    if (!mounted_dev)
    {
        return -1;
    }

    struct diskfs_inode inode;
    if (read_inode(ino, &inode) != 0)
    {
        return -1;
    }

    if (offset >= inode.size)
    {
        return 0;
    }

    if (offset + size > inode.size)
    {
        size = inode.size - offset;
    }

    uint32_t bytes_read = 0;
    uint8_t* buf = buffer;

    while (bytes_read < size)
    {
        const uint32_t block_idx = (offset + bytes_read) / DISKFS_BLOCK_SIZE;
        const uint32_t block_offset = (offset + bytes_read) % DISKFS_BLOCK_SIZE;
        const uint32_t to_read = (size - bytes_read < DISKFS_BLOCK_SIZE - block_offset) ?
                                 size - bytes_read : DISKFS_BLOCK_SIZE - block_offset;

        if (block_idx >= DISKFS_DIRECT_BLOCKS)
        {
            break;
        }

        if (inode.blocks[block_idx] == 0)
        {
            break;
        }

        uint8_t block_buf[DISKFS_BLOCK_SIZE];
        const uint32_t sector = DISKFS_DATA_START + inode.blocks[block_idx];

        if (mounted_dev->read_sectors(mounted_dev->ctx, sector, 1, block_buf) != 0)
        {
            return -1;
        }

        memcpy(buf + bytes_read, block_buf + block_offset, to_read);
        bytes_read += to_read;
    }

    return (int)bytes_read;
}

int diskfs_write(const uint32_t ino, const void* buffer, const uint32_t offset, uint32_t size)
{
    if (!mounted_dev)
    {
        return -1;
    }

    struct diskfs_inode inode;
    if (read_inode(ino, &inode) != 0)
    {
        return -1;
    }

    if (offset + size > DISKFS_MAX_FILE_SIZE)
    {
        size = DISKFS_MAX_FILE_SIZE - offset;
    }

    uint32_t bytes_written = 0;
    const uint8_t* buf = buffer;

    while (bytes_written < size)
    {
        const uint32_t block_idx = (offset + bytes_written) / DISKFS_BLOCK_SIZE;
        const uint32_t block_offset = (offset + bytes_written) % DISKFS_BLOCK_SIZE;
        const uint32_t to_write = (size - bytes_written < DISKFS_BLOCK_SIZE - block_offset) ?
                                  size - bytes_written : DISKFS_BLOCK_SIZE - block_offset;

        if (block_idx >= DISKFS_DIRECT_BLOCKS)
        {
            break;
        }

        if (inode.blocks[block_idx] == 0)
        {
            const int block = alloc_block();
            if (block < 0)
            {
                break;
            }
            inode.blocks[block_idx] = (uint32_t)block;
        }

        uint8_t block_buf[DISKFS_BLOCK_SIZE];
        const uint32_t sector = DISKFS_DATA_START + inode.blocks[block_idx];

        if (block_offset != 0 || to_write < DISKFS_BLOCK_SIZE)
        {
            if (mounted_dev->read_sectors(mounted_dev->ctx, sector, 1, block_buf) != 0)
            {
                return -1;
            }
        }

        memcpy(block_buf + block_offset, buf + bytes_written, to_write);

        if (mounted_dev->write_sectors(mounted_dev->ctx, sector, 1, block_buf) != 0)
        {
            return -1;
        }

        bytes_written += to_write;
    }

    if (offset + bytes_written > inode.size)
    {
        inode.size = offset + bytes_written;
    }

    inode.mtime = timer_get_ticks();
    write_inode(ino, &inode);

    return (int)bytes_written;
}

int diskfs_truncate(const uint32_t ino)
{
    if (!mounted_dev)
    {
        return -1;
    }

    struct diskfs_inode inode;
    if (read_inode(ino, &inode) != 0)
    {
        return -1;
    }

    if (inode.type != DISKFS_TYPE_FILE)
    {
        return -1;
    }

    for (uint32_t i = 0; i < DISKFS_DIRECT_BLOCKS; i++)
    {
        if (inode.blocks[i] != 0)
        {
            free_block(inode.blocks[i]);
            inode.blocks[i] = 0;
        }
    }

    inode.size = 0;
    inode.mtime = timer_get_ticks();

    if (write_inode(ino, &inode) != 0)
    {
        return -1;
    }

    diskfs_sync();
    return 0;
}

int diskfs_readdir(const uint32_t dir_ino, struct diskfs_dirent* entries, const uint32_t max_entries)
{
    if (!mounted_dev)
    {
        return -1;
    }

    struct diskfs_inode dir;
    if (read_inode(dir_ino, &dir) != 0)
    {
        return -1;
    }

    if (dir.type != DISKFS_TYPE_DIR)
    {
        return -1;
    }

    const uint32_t num_entries = dir.size / sizeof(struct diskfs_dirent);
    const uint32_t to_read = (num_entries < max_entries) ? num_entries : max_entries;

    for (uint32_t i = 0; i < to_read; i++)
    {
        const int ret = diskfs_read(dir_ino, &entries[i], i * sizeof(struct diskfs_dirent),
                                   sizeof(struct diskfs_dirent));
        if (ret < 0)
        {
            return -1;
        }
    }

    return (int)to_read;
}

int diskfs_stat(const uint32_t ino, struct diskfs_inode* inode)
{
    if (!mounted_dev)
    {
        return -1;
    }

    return read_inode(ino, inode);
}

int diskfs_delete(const uint32_t parent_ino, const char* name)
{
    if (!mounted_dev)
    {
        return -1;
    }

    const int ino = diskfs_lookup(parent_ino, name);
    if (ino < 0)
    {
        return -1;
    }

    struct diskfs_inode inode;
    if (read_inode((uint32_t)ino, &inode) != 0)
    {
        return -1;
    }

    if (inode.type == DISKFS_TYPE_DIR && inode.size > 0)
    {
        return -2;
    }

    for (uint32_t i = 0; i < DISKFS_DIRECT_BLOCKS; i++)
    {
        if (inode.blocks[i] != 0)
        {
            free_block(inode.blocks[i]);
        }
    }

    free_inode((uint32_t)ino);

    struct diskfs_inode parent;
    if (read_inode(parent_ino, &parent) != 0)
    {
        return -1;
    }

    const uint32_t num_entries = parent.size / sizeof(struct diskfs_dirent);

    for (uint32_t i = 0; i < num_entries; i++)
    {
        struct diskfs_dirent entry;
        diskfs_read(parent_ino, &entry, i * sizeof(entry), sizeof(entry));

        if (entry.inode == (uint32_t)ino)
        {
            entry.inode = 0;
            diskfs_write(parent_ino, &entry, i * sizeof(entry), sizeof(entry));
            break;
        }
    }

    diskfs_sync();

    return 0;
}

int diskfs_is_mounted(void)
{
    return mounted_dev != NULL;
}
```


-------------------------------

Updated on 2026-12-06 at 13:00:36 +0000
