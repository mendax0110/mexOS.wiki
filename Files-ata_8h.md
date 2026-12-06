---
title: kernel/drivers/storage/ata.h

---

# kernel/drivers/storage/ata.h



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[ata_init](Files/ata_8h#function-ata-init)**(void )<br>Initialize the ATA driver Detects and initializes ATA drives on primary and secondary channels.  |
| int | **[ata_read_sectors](Files/ata_8h#function-ata-read-sectors)**(uint8_t drive, uint32_t lba, uint8_t sector_count, void * buffer)<br>Read sectors from an ATA drive.  |
| int | **[ata_write_sectors](Files/ata_8h#function-ata-write-sectors)**(uint8_t drive, uint32_t lba, uint8_t sector_count, const void * buffer)<br>Write sectors to an ATA drive.  |
| bool | **[ata_drive_exists](Files/ata_8h#function-ata-drive-exists)**(uint8_t drive)<br>Check if a drive exists.  |
| uint32_t | **[ata_get_drive_size](Files/ata_8h#function-ata-get-drive-size)**(uint8_t drive)<br>Get drive size in sectors.  |
| void | **[ata_shutdown](Files/ata_8h#function-ata-shutdown)**(void )<br>Shutdown the ATA driver Cleans up resources and prepares for system shutdown.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[ATA_PRIMARY_IO](Files/ata_8h#define-ata-primary-io)** <br>ATA port addresses.  |
|  | **[ATA_PRIMARY_CTRL](Files/ata_8h#define-ata-primary-ctrl)**  |
|  | **[ATA_SECONDARY_IO](Files/ata_8h#define-ata-secondary-io)**  |
|  | **[ATA_SECONDARY_CTRL](Files/ata_8h#define-ata-secondary-ctrl)**  |
|  | **[ATA_REG_DATA](Files/ata_8h#define-ata-reg-data)** <br>ATA registers (offset from base I/O port).  |
|  | **[ATA_REG_ERROR](Files/ata_8h#define-ata-reg-error)**  |
|  | **[ATA_REG_FEATURES](Files/ata_8h#define-ata-reg-features)**  |
|  | **[ATA_REG_SECCOUNT](Files/ata_8h#define-ata-reg-seccount)**  |
|  | **[ATA_REG_LBA_LO](Files/ata_8h#define-ata-reg-lba-lo)**  |
|  | **[ATA_REG_LBA_MID](Files/ata_8h#define-ata-reg-lba-mid)**  |
|  | **[ATA_REG_LBA_HI](Files/ata_8h#define-ata-reg-lba-hi)**  |
|  | **[ATA_REG_DRIVE](Files/ata_8h#define-ata-reg-drive)**  |
|  | **[ATA_REG_STATUS](Files/ata_8h#define-ata-reg-status)**  |
|  | **[ATA_REG_COMMAND](Files/ata_8h#define-ata-reg-command)**  |
|  | **[ATA_SR_BSY](Files/ata_8h#define-ata-sr-bsy)** <br>ATA status register bits.  |
|  | **[ATA_SR_DRDY](Files/ata_8h#define-ata-sr-drdy)**  |
|  | **[ATA_SR_DF](Files/ata_8h#define-ata-sr-df)**  |
|  | **[ATA_SR_DSC](Files/ata_8h#define-ata-sr-dsc)**  |
|  | **[ATA_SR_DRQ](Files/ata_8h#define-ata-sr-drq)**  |
|  | **[ATA_SR_CORR](Files/ata_8h#define-ata-sr-corr)**  |
|  | **[ATA_SR_IDX](Files/ata_8h#define-ata-sr-idx)**  |
|  | **[ATA_SR_ERR](Files/ata_8h#define-ata-sr-err)**  |
|  | **[ATA_ER_BBK](Files/ata_8h#define-ata-er-bbk)** <br>ATA error register bits.  |
|  | **[ATA_ER_UNC](Files/ata_8h#define-ata-er-unc)**  |
|  | **[ATA_ER_MC](Files/ata_8h#define-ata-er-mc)**  |
|  | **[ATA_ER_IDNF](Files/ata_8h#define-ata-er-idnf)**  |
|  | **[ATA_ER_MCR](Files/ata_8h#define-ata-er-mcr)**  |
|  | **[ATA_ER_ABRT](Files/ata_8h#define-ata-er-abrt)**  |
|  | **[ATA_ER_TK0NF](Files/ata_8h#define-ata-er-tk0nf)**  |
|  | **[ATA_ER_AMNF](Files/ata_8h#define-ata-er-amnf)**  |
|  | **[ATA_CMD_READ_PIO](Files/ata_8h#define-ata-cmd-read-pio)** <br>ATA commands.  |
|  | **[ATA_CMD_READ_PIO_EXT](Files/ata_8h#define-ata-cmd-read-pio-ext)**  |
|  | **[ATA_CMD_WRITE_PIO](Files/ata_8h#define-ata-cmd-write-pio)**  |
|  | **[ATA_CMD_WRITE_PIO_EXT](Files/ata_8h#define-ata-cmd-write-pio-ext)**  |
|  | **[ATA_CMD_CACHE_FLUSH](Files/ata_8h#define-ata-cmd-cache-flush)**  |
|  | **[ATA_CMD_IDENTIFY](Files/ata_8h#define-ata-cmd-identify)**  |
|  | **[ATA_MASTER](Files/ata_8h#define-ata-master)** <br>ATA drive selection.  |
|  | **[ATA_SLAVE](Files/ata_8h#define-ata-slave)**  |
|  | **[ATA_SECTOR_SIZE](Files/ata_8h#define-ata-sector-size)** <br>Sector size (512 bytes).  |
|  | **[ATA_POLL_TIMEOUT](Files/ata_8h#define-ata-poll-timeout)** <br>Timeout for polling ATA status registers (in microseconds).  |
|  | **[ATA_LBA28_SECTOR_LIMIT](Files/ata_8h#define-ata-lba28-sector-limit)**  |


## Functions Documentation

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



## Macros Documentation

### define ATA_PRIMARY_IO

```cpp
#define ATA_PRIMARY_IO 0x1F0
```

ATA port addresses. 

### define ATA_PRIMARY_CTRL

```cpp
#define ATA_PRIMARY_CTRL 0x3F6
```


### define ATA_SECONDARY_IO

```cpp
#define ATA_SECONDARY_IO 0x170
```


### define ATA_SECONDARY_CTRL

```cpp
#define ATA_SECONDARY_CTRL 0x376
```


### define ATA_REG_DATA

```cpp
#define ATA_REG_DATA 0
```

ATA registers (offset from base I/O port). 

### define ATA_REG_ERROR

```cpp
#define ATA_REG_ERROR 1
```


### define ATA_REG_FEATURES

```cpp
#define ATA_REG_FEATURES 1
```


### define ATA_REG_SECCOUNT

```cpp
#define ATA_REG_SECCOUNT 2
```


### define ATA_REG_LBA_LO

```cpp
#define ATA_REG_LBA_LO 3
```


### define ATA_REG_LBA_MID

```cpp
#define ATA_REG_LBA_MID 4
```


### define ATA_REG_LBA_HI

```cpp
#define ATA_REG_LBA_HI 5
```


### define ATA_REG_DRIVE

```cpp
#define ATA_REG_DRIVE 6
```


### define ATA_REG_STATUS

```cpp
#define ATA_REG_STATUS 7
```


### define ATA_REG_COMMAND

```cpp
#define ATA_REG_COMMAND 7
```


### define ATA_SR_BSY

```cpp
#define ATA_SR_BSY 0x80
```

ATA status register bits. 

### define ATA_SR_DRDY

```cpp
#define ATA_SR_DRDY 0x40
```


### define ATA_SR_DF

```cpp
#define ATA_SR_DF 0x20
```


### define ATA_SR_DSC

```cpp
#define ATA_SR_DSC 0x10
```


### define ATA_SR_DRQ

```cpp
#define ATA_SR_DRQ 0x08
```


### define ATA_SR_CORR

```cpp
#define ATA_SR_CORR 0x04
```


### define ATA_SR_IDX

```cpp
#define ATA_SR_IDX 0x02
```


### define ATA_SR_ERR

```cpp
#define ATA_SR_ERR 0x01
```


### define ATA_ER_BBK

```cpp
#define ATA_ER_BBK 0x80
```

ATA error register bits. 

### define ATA_ER_UNC

```cpp
#define ATA_ER_UNC 0x40
```


### define ATA_ER_MC

```cpp
#define ATA_ER_MC 0x20
```


### define ATA_ER_IDNF

```cpp
#define ATA_ER_IDNF 0x10
```


### define ATA_ER_MCR

```cpp
#define ATA_ER_MCR 0x08
```


### define ATA_ER_ABRT

```cpp
#define ATA_ER_ABRT 0x04
```


### define ATA_ER_TK0NF

```cpp
#define ATA_ER_TK0NF 0x02
```


### define ATA_ER_AMNF

```cpp
#define ATA_ER_AMNF 0x01
```


### define ATA_CMD_READ_PIO

```cpp
#define ATA_CMD_READ_PIO 0x20
```

ATA commands. 

### define ATA_CMD_READ_PIO_EXT

```cpp
#define ATA_CMD_READ_PIO_EXT 0x24
```


### define ATA_CMD_WRITE_PIO

```cpp
#define ATA_CMD_WRITE_PIO 0x30
```


### define ATA_CMD_WRITE_PIO_EXT

```cpp
#define ATA_CMD_WRITE_PIO_EXT 0x34
```


### define ATA_CMD_CACHE_FLUSH

```cpp
#define ATA_CMD_CACHE_FLUSH 0xE7
```


### define ATA_CMD_IDENTIFY

```cpp
#define ATA_CMD_IDENTIFY 0xEC
```


### define ATA_MASTER

```cpp
#define ATA_MASTER 0
```

ATA drive selection. 

### define ATA_SLAVE

```cpp
#define ATA_SLAVE 1
```


### define ATA_SECTOR_SIZE

```cpp
#define ATA_SECTOR_SIZE 512
```

Sector size (512 bytes). 

### define ATA_POLL_TIMEOUT

```cpp
#define ATA_POLL_TIMEOUT 5000000U
```

Timeout for polling ATA status registers (in microseconds). 

### define ATA_LBA28_SECTOR_LIMIT

```cpp
#define ATA_LBA28_SECTOR_LIMIT 0x10000000U
```


## Source code

```cpp
#ifndef KERNEL_ATA_H
#define KERNEL_ATA_H

#include "../../../shared/types.h"

#define ATA_PRIMARY_IO      0x1F0
#define ATA_PRIMARY_CTRL    0x3F6
#define ATA_SECONDARY_IO    0x170
#define ATA_SECONDARY_CTRL  0x376

#define ATA_REG_DATA        0
#define ATA_REG_ERROR       1
#define ATA_REG_FEATURES    1
#define ATA_REG_SECCOUNT    2
#define ATA_REG_LBA_LO      3
#define ATA_REG_LBA_MID     4
#define ATA_REG_LBA_HI      5
#define ATA_REG_DRIVE       6
#define ATA_REG_STATUS      7
#define ATA_REG_COMMAND     7

#define ATA_SR_BSY          0x80  // Busy
#define ATA_SR_DRDY         0x40  // Drive ready
#define ATA_SR_DF           0x20  // Drive write fault
#define ATA_SR_DSC          0x10  // Drive seek complete
#define ATA_SR_DRQ          0x08  // Data request ready
#define ATA_SR_CORR         0x04  // Corrected data
#define ATA_SR_IDX          0x02  // Index
#define ATA_SR_ERR          0x01  // Error

#define ATA_ER_BBK          0x80  // Bad block
#define ATA_ER_UNC          0x40  // Uncorrectable data
#define ATA_ER_MC           0x20  // Media changed
#define ATA_ER_IDNF         0x10  // ID mark not found
#define ATA_ER_MCR          0x08  // Media change request
#define ATA_ER_ABRT         0x04  // Command aborted
#define ATA_ER_TK0NF        0x02  // Track 0 not found
#define ATA_ER_AMNF         0x01  // Address mark not found

#define ATA_CMD_READ_PIO    0x20
#define ATA_CMD_READ_PIO_EXT 0x24
#define ATA_CMD_WRITE_PIO   0x30
#define ATA_CMD_WRITE_PIO_EXT 0x34
#define ATA_CMD_CACHE_FLUSH 0xE7
#define ATA_CMD_IDENTIFY    0xEC

#define ATA_MASTER          0
#define ATA_SLAVE           1

#define ATA_SECTOR_SIZE     512

#define ATA_POLL_TIMEOUT 5000000U
#define ATA_LBA28_SECTOR_LIMIT 0x10000000U

int ata_init(void);

int ata_read_sectors(uint8_t drive, uint32_t lba, uint8_t sector_count, void* buffer);

int ata_write_sectors(uint8_t drive, uint32_t lba, uint8_t sector_count, const void* buffer);

bool ata_drive_exists(uint8_t drive);

uint32_t ata_get_drive_size(uint8_t drive);

void ata_shutdown(void);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:00:36 +0000
