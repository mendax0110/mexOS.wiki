---
title: kernel/drivers/storage/blockdev.h

---

# kernel/drivers/storage/blockdev.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[blockdev_ops](Classes/structblockdev__ops)** <br>Generic interface for blockdev operations (ATA, USB etc).  |




## Source code

```cpp
#ifndef KERNEL_BLOCKDEV_H
#define KERNEL_BLOCKDEV_H

#include "../shared/types.h"

struct blockdev_ops
{
    int (*read_sectors)(void* ctx, uint32_t lba, uint8_t sector_count, void* buffer);

    int (*write_sectors)(void* ctx, uint32_t lba, uint8_t sector_count, void* buffer);

    void* ctx;

    const char* name;
};

#endif // KERNEL_BLOCKDEV_H
```


-------------------------------

Updated on 2026-12-06 at 13:38:49 +0000
