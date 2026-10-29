---
title: blockdev_ops
summary: Generic interface for blockdev operations (ATA, USB etc). 

---

# blockdev_ops



Generic interface for blockdev operations (ATA, USB etc). 


`#include <blockdev.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int(*)(void *ctx, uint32_t lba, uint8_t sector_count, void *buffer) | **[read_sectors](Classes/structblockdev__ops#variable-read-sectors)** <br>Reads sectors from the block device.  |
| int(*)(void *ctx, uint32_t lba, uint8_t sector_count, void *buffer) | **[write_sectors](Classes/structblockdev__ops#variable-write-sectors)** <br>Writes sectors to the block device.  |
| void * | **[ctx](Classes/structblockdev__ops#variable-ctx)** <br>The context for the block device.  |
| const char * | **[name](Classes/structblockdev__ops#variable-name)** <br>The name of the block device.  |

## Public Attributes Documentation

### variable read_sectors

```cpp
int(*)(void *ctx, uint32_t lba, uint8_t sector_count, void *buffer) read_sectors;
```

Reads sectors from the block device. 

**Parameters**: 

  * **ctx** The context for the block device 
  * **lba** The logical block address 
  * **sector_count** The number of sectors to read 
  * **buffer** The buffer to store the read data 


**Return**: 0 on success, -1 on failure 

### variable write_sectors

```cpp
int(*)(void *ctx, uint32_t lba, uint8_t sector_count, void *buffer) write_sectors;
```

Writes sectors to the block device. 

**Parameters**: 

  * **ctx** The context for the block device 
  * **lba** The logical block address 
  * **sector_count** The number of sectors to write 
  * **buffer** The buffer containing the data to write 


**Return**: 0 on success, -1 on failure 

### variable ctx

```cpp
void * ctx;
```

The context for the block device. 

### variable name

```cpp
const char * name;
```

The name of the block device. 

-------------------------------

Updated on 2026-10-29 at 06:11:06 +0000