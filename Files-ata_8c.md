---
title: kernel/drivers/storage/ata.c

---

# kernel/drivers/storage/ata.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[ata_drive](Classes/structata__drive)** <br>ATA I/O port bases.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[ata_wait_bsy](Files/ata_8c#function-ata-wait-bsy)**(const uint16_t base_io)<br>Wait for the drive to be ready (not busy).  |
| int | **[ata_wait_drq](Files/ata_8c#function-ata-wait-drq)**(const uint16_t base_io)<br>Wait for the drive to be ready for data transfer.  |
| uint32_t | **[ata_identify](Files/ata_8c#function-ata-identify)**(const uint16_t base_io, const uint16_t ctrl_io, const uint8_t drive_select)<br>Detect and identify an ATA drive.  |
| int | **[ata_init](Files/ata_8c#function-ata-init)**(void )<br>Initialize the ATA driver Detects and initializes ATA drives on primary and secondary channels.  |
| int | **[ata_read_sectors](Files/ata_8c#function-ata-read-sectors)**(uint8_t drive, uint32_t lba, uint8_t sector_count, void * buffer)<br>Read sectors from an ATA drive.  |
| int | **[ata_write_sectors](Files/ata_8c#function-ata-write-sectors)**(uint8_t drive, uint32_t lba, uint8_t sector_count, const void * buffer)<br>Write sectors to an ATA drive.  |
| bool | **[ata_drive_exists](Files/ata_8c#function-ata-drive-exists)**(uint8_t drive)<br>Check if a drive exists.  |
| uint32_t | **[ata_get_drive_size](Files/ata_8c#function-ata-get-drive-size)**(uint8_t drive)<br>Get drive size in sectors.  |
| void | **[ata_shutdown](Files/ata_8c#function-ata-shutdown)**(void )<br>Shutdown the ATA driver Cleans up resources and prepares for system shutdown.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [ata_drive](Classes/structata__drive)[4] | **[drives](Files/ata_8c#variable-drives)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[ATA_POLL_TIMEOUT](Files/ata_8c#define-ata-poll-timeout)**  |


## Functions Documentation

### function ata_wait_bsy

```cpp
static int ata_wait_bsy(
    const uint16_t base_io
)
```

Wait for the drive to be ready (not busy). 

**Parameters**: 

  * **base_io** Base I/O port 


**Return**: 0 on success, -1 on timeout 

### function ata_wait_drq

```cpp
static int ata_wait_drq(
    const uint16_t base_io
)
```

Wait for the drive to be ready for data transfer. 

**Parameters**: 

  * **base_io** Base I/O port 


**Return**: 0 on success, -1 on error 

### function ata_identify

```cpp
static uint32_t ata_identify(
    const uint16_t base_io,
    const uint16_t ctrl_io,
    const uint8_t drive_select
)
```

Detect and identify an ATA drive. 

**Parameters**: 

  * **base_io** Base I/O port 
  * **ctrl_io** Control I/O port 
  * **drive_select** 0 for master, 1 for slave 


**Return**: true if drive exists, false otherwise 

### function ata_init

```cpp
int ata_init(
    void 
)
```

Initialize the ATA driver Detects and initializes ATA drives on primary and secondary channels. 

**Return**: 0 on success, -1 on failure 

### function ata_read_sectors

```cpp
int ata_read_sectors(
    uint8_t drive,
    uint32_t lba,
    uint8_t sector_count,
    void * buffer
)
```

Read sectors from an ATA drive. 

**Parameters**: 

  * **drive** Drive number (0 = primary master, 1 = primary slave, etc.) 
  * **lba** Logical Block Address to read from 
  * **sector_count** Number of sectors to read 
  * **buffer** Buffer to store read data (must be at least sector_count * 512 bytes) 


**Return**: 0 on success, negative error code on failure 

### function ata_write_sectors

```cpp
int ata_write_sectors(
    uint8_t drive,
    uint32_t lba,
    uint8_t sector_count,
    const void * buffer
)
```

Write sectors to an ATA drive. 

**Parameters**: 

  * **drive** Drive number (0 = primary master, 1 = primary slave, etc.) 
  * **lba** Logical Block Address to write to 
  * **sector_count** Number of sectors to write 
  * **buffer** Buffer containing data to write (must be at least sector_count * 512 bytes) 


**Return**: 0 on success, negative error code on failure 

### function ata_drive_exists

```cpp
bool ata_drive_exists(
    uint8_t drive
)
```

Check if a drive exists. 

**Parameters**: 

  * **drive** Drive number 


**Return**: true if drive exists, false otherwise 

### function ata_get_drive_size

```cpp
uint32_t ata_get_drive_size(
    uint8_t drive
)
```

Get drive size in sectors. 

**Parameters**: 

  * **drive** Drive number 


**Return**: Number of sectors, or 0 if drive doesn't exist 

### function ata_shutdown

```cpp
void ata_shutdown(
    void 
)
```

Shutdown the ATA driver Cleans up resources and prepares for system shutdown. 


## Attributes Documentation

### variable drives

```cpp
static struct ata_drive[4] drives;
```



## Macros Documentation

### define ATA_POLL_TIMEOUT

```cpp
#define ATA_POLL_TIMEOUT 5000000U
```


## Source code

```cpp
#include "ata.h"
#include "arch/i686/arch.h"
#include "lib/log.h"
#include "lib/string.h"
#include "ui/console.h"

struct ata_drive
{
    bool exists;
    uint16_t base_io;
    uint16_t ctrl_io;
    uint8_t drive_select;  // 0 for master, 1 for slave
    uint32_t size;         // Size in sectors
};

static struct ata_drive drives[4];  // Primary master/slave, Secondary master/slave

#define ATA_POLL_TIMEOUT 5000000U

static int ata_wait_bsy(const uint16_t base_io)
{
    uint32_t timeout = ATA_POLL_TIMEOUT;
    while (timeout--)
    {
        const uint8_t status = inb(base_io + ATA_REG_STATUS);
        if (!(status & ATA_SR_BSY))
        {
            return 0;
        }
    }

    log_error_fmt("ATA drive timeout waiting for BSY, status: 0x%x", (uint32_t)inb(base_io + ATA_REG_STATUS));
    return -1;  // Timeout
}

static int ata_wait_drq(const uint16_t base_io)
{
    uint32_t timeout = ATA_POLL_TIMEOUT;
    while (timeout--)
    {
        const uint8_t status = inb(base_io + ATA_REG_STATUS);
        if (status & ATA_SR_BSY)
        {
            continue;
        }
        if (status & (ATA_SR_ERR | ATA_SR_DF))
        {
            console_write("ata_wait_drq: status=");
            console_write_hex(status);
            console_write(" error=");
            console_write_hex(inb(base_io + ATA_REG_ERROR));
            console_write("\n");
            log_error_fmt("ATA drive error, status: 0x%x", (uint32_t)status);
            return -1;  // Error
        }
        if (status & ATA_SR_DRQ)
        {
            return 0;  // Ready
        }
    }

    log_error_fmt("ATA drive timeout waiting for DRQ, status: 0x%x", (uint32_t)inb(base_io + ATA_REG_STATUS));
    return -1;  // Timeout
}

static uint32_t ata_identify(const uint16_t base_io, const uint16_t ctrl_io, const uint8_t drive_select)
{
    UNUSED(ctrl_io, "use ctrl_io for bus master IDE support");
    const char* role = drive_select == ATA_MASTER ? "master" : "slave";

    //select drive
    outb(base_io + ATA_REG_DRIVE, 0xA0 | (drive_select << 4));
    io_wait();

    //identify send
    outb(base_io + ATA_REG_COMMAND, ATA_CMD_IDENTIFY);
    io_wait();

    const uint8_t status = inb(base_io + ATA_REG_STATUS);
    if (status == 0)
    {
        log_warn_fmt("ATA %s drive not present at I/O 0x%x", role, (uint32_t)base_io);
        return false;  // No drive
    }

    if (ata_wait_bsy(base_io) != 0)
    {
        log_warn_fmt("ATA %s drive at I/O 0x%x busy timeout",  role, (uint32_t)base_io);
        return false;
    }

    if (inb(base_io + ATA_REG_LBA_MID) != 0 || inb(base_io + ATA_REG_LBA_HI) != 0)
    {
        log_warn_fmt("ATA %s drive at I/O 0x%x is not ATA device",  role, (uint32_t)base_io);
        return false;
    }

    if (ata_wait_drq(base_io) != 0)
    {
        log_warn_fmt("ATA %s drive at I/O 0x%x error waiting for DRQ", role, (uint32_t)base_io);
        return false;
    }

    // Read identification 512 bytes
    uint16_t identify_data[256];
    for (int i = 0; i < 256; i++)
    {
        identify_data[i] = inw(base_io + ATA_REG_DATA);
    }

    // Extract drive size (LBA28 sector count)
    const uint32_t size = ((uint32_t)identify_data[61] << 16) | identify_data[60];

    return size;
}

int ata_init(void)
{
    log_info("Initializing ATA driver");

    memset(drives, 0, sizeof(drives));

    drives[0].base_io = ATA_PRIMARY_IO;
    drives[0].ctrl_io = ATA_PRIMARY_CTRL;
    drives[0].drive_select = ATA_MASTER;
    drives[0].size = ata_identify(ATA_PRIMARY_IO, ATA_PRIMARY_CTRL, ATA_MASTER);
    drives[0].exists = drives[0].size > 0;
    if (drives[0].exists)
    {
        log_info_fmt("Primary master detected, size: %u MB", (drives[0].size * ATA_SECTOR_SIZE) / (1024 * 1024));
    }

    drives[1].base_io = ATA_PRIMARY_IO;
    drives[1].ctrl_io = ATA_PRIMARY_CTRL;
    drives[1].drive_select = ATA_SLAVE;
    drives[1].size = ata_identify(ATA_PRIMARY_IO, ATA_PRIMARY_CTRL, ATA_SLAVE);
    drives[1].exists = drives[1].size > 0;
    if (drives[1].exists)
    {
        log_info_fmt("Primary slave detected, size: %u MB", (drives[1].size * ATA_SECTOR_SIZE) / (1024 * 1024));
    }

    drives[2].base_io = ATA_SECONDARY_IO;
    drives[2].ctrl_io = ATA_SECONDARY_CTRL;
    drives[2].drive_select = ATA_MASTER;
    drives[2].size = ata_identify(ATA_SECONDARY_IO, ATA_SECONDARY_CTRL, ATA_MASTER);
    drives[2].exists = drives[2].size > 0;
    if (drives[2].exists)
    {
        log_info_fmt("Secondary master detected, size: %u MB", (drives[2].size * ATA_SECTOR_SIZE) / (1024 * 1024));
    }

    drives[3].base_io = ATA_SECONDARY_IO;
    drives[3].ctrl_io = ATA_SECONDARY_CTRL;
    drives[3].drive_select = ATA_SLAVE;
    drives[3].size = ata_identify(ATA_SECONDARY_IO, ATA_SECONDARY_CTRL, ATA_SLAVE);
    drives[3].exists = drives[3].size > 0;
    if (drives[3].exists)
    {
        log_info_fmt("Secondary slave detected, size: %u MB", (drives[3].size * ATA_SECTOR_SIZE) / (1024 * 1024));
    }

    return 0;
}

int ata_read_sectors(const uint8_t drive, const uint32_t lba, const uint8_t sector_count, void* buffer)
{
    if (drive >= 4 || !drives[drive].exists)
    {
        log_error_fmt("Invalid drive number %d for read", drive);
        return -1;
    }

    if (sector_count == 0)
    {
        log_warn_fmt("Zero sector count for read on drive %d", drive);
        return 0;
    }

    const struct ata_drive* d = &drives[drive];
    uint16_t* buf = buffer;

    // Wait for drive to be ready
    if (ata_wait_bsy(d->base_io) != 0)
    {
        log_error_fmt("Drive %d not ready for read", drive);
        return -1;
    }

    outb(d->base_io + ATA_REG_DRIVE, 0xE0 | (d->drive_select << 4) | ((lba >> 24) & 0x0F));
    io_wait();
    if (ata_wait_bsy(d->base_io) != 0)
    {
        log_error_fmt("Drive %d not ready after select for read", drive);
        return -1;
    }

    outb(d->base_io + ATA_REG_SECCOUNT, sector_count);
    outb(d->base_io + ATA_REG_LBA_LO, (uint8_t)lba);
    outb(d->base_io + ATA_REG_LBA_MID, (uint8_t)(lba >> 8));
    outb(d->base_io + ATA_REG_LBA_HI, (uint8_t)(lba >> 16));

    outb(d->base_io + ATA_REG_COMMAND, ATA_CMD_READ_PIO);

    for (int i = 0; i < sector_count; i++)
    {
        if (ata_wait_drq(d->base_io) != 0)
        {
            log_error_fmt("Error waiting for data on drive %d", drive);
            return -1;
        }

        for (int j = 0; j < 256; j++)
        {
            buf[i * 256 + j] = inw(d->base_io + ATA_REG_DATA);
        }
    }

    return 0;
}

int ata_write_sectors(const uint8_t drive, const uint32_t lba, const uint8_t sector_count, const void* buffer)
{
    if (drive >= 4 || !drives[drive].exists)
    {
        log_error_fmt("Invalid drive number %d for write", drive);
        return -1;
    }

    if (sector_count == 0)
    {
        log_warn_fmt("Zero sector count for write on drive %d", drive);
        return 0;
    }

    const struct ata_drive* d = &drives[drive];
    const uint16_t* buf = buffer;

    if (ata_wait_bsy(d->base_io) != 0)
    {
        log_error_fmt("Drive %d not ready for write", drive);
        return -1;
    }

    outb(d->base_io + ATA_REG_DRIVE, 0xE0 | (d->drive_select << 4) | ((lba >> 24) & 0x0F));
    io_wait();
    if (ata_wait_bsy(d->base_io) != 0)
    {
        log_error_fmt("Drive %d not ready after select for write", drive);
        return -1;
    }

    outb(d->base_io + ATA_REG_SECCOUNT, sector_count);
    outb(d->base_io + ATA_REG_LBA_LO, (uint8_t)lba);
    outb(d->base_io + ATA_REG_LBA_MID, (uint8_t)(lba >> 8));
    outb(d->base_io + ATA_REG_LBA_HI, (uint8_t)(lba >> 16));

    outb(d->base_io + ATA_REG_COMMAND, ATA_CMD_WRITE_PIO);

    for (int i = 0; i < sector_count; i++)
    {
        if (ata_wait_drq(d->base_io) != 0)
        {
            log_error_fmt("Error waiting for write ready on drive %d", drive);
            return -1;
        }

        for (int j = 0; j < 256; j++)
        {
            outw(d->base_io + ATA_REG_DATA, buf[i * 256 + j]);
        }
    }

    outb(d->base_io + ATA_REG_COMMAND, ATA_CMD_CACHE_FLUSH);
    if (ata_wait_bsy(d->base_io) != 0)
    {
        log_error_fmt("Error waiting for cache flush on drive %d", drive);
        return -1;
    }

    return 0;
}


bool ata_drive_exists(const uint8_t drive)
{
    if (drive >= 4)
    {
        log_warn_fmt("Invalid drive number %d for existence check", drive);
        return false;
    }
    return drives[drive].exists;
}

uint32_t ata_get_drive_size(const uint8_t drive)
{
    if (drive >= 4 || !drives[drive].exists)
    {
        log_warn_fmt("Invalid drive number %d for size query", drive);
        return 0;
    }
    return drives[drive].size;
}

void ata_shutdown(void)
{
    log_info_fmt("Shutting down ATA driver, %d drives detected", drives[0].exists + drives[1].exists + drives[2].exists + drives[3].exists);
    if (drives[0].exists) log_info_fmt("  Primary master: %u MB", (drives[0].size * ATA_SECTOR_SIZE) / (1024 * 1024));
    if (drives[1].exists) log_info_fmt("  Primary slave: %u MB", (drives[1].size * ATA_SECTOR_SIZE) / (1024 * 1024));
    if (drives[2].exists) log_info_fmt("  Secondary master: %u MB", (drives[2].size * ATA_SECTOR_SIZE) / (1024 * 1024));
    if (drives[3].exists) log_info_fmt("  Secondary slave: %u MB", (drives[3].size * ATA_SECTOR_SIZE) / (1024 * 1024));

    for (int i = 0; i < 4; i++)
    {
        drives[i].exists = false;
        drives[i].size = 0;
    }

    memset(drives, 0, sizeof(drives));
    char msg[64];
    snprintf(msg, sizeof(msg), "%s: ATA driver shutdown complete\n", __FUNCTION__);
    console_write(msg);
}
```


-------------------------------

Updated on 2026-10-29 at 06:11:06 +0000
