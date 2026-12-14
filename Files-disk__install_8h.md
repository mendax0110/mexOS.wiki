---
title: kernel/apps/disk_install.h

---

# kernel/apps/disk_install.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[mbr_partition](Classes/structmbr__partition)** <br>MBR partition entry structure.  |
| struct | **[mbr_sector](Classes/structmbr__sector)** <br>MBR sector structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[disk_install_find_data_partition](Files/disk__install_8h#function-disk-install-find-data-partition)**(uint8_t drive, uint32_t * first_lba, uint32_t * sector_count)<br>Find the data partition on a given ATA drive.  |
| int | **[disk_install_hdd](Files/disk__install_8h#function-disk-install-hdd)**(uint8_t drive)<br>Install mexOS on a given ATA drive.  |
| int | **[disk_install_hdd_mexfs_only](Files/disk__install_8h#function-disk-install-hdd-mexfs-only)**(uint8_t drive)<br>Install only the mexFS data partition on a given ATA drive, without creating a boot partition.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [mbr_partition](Classes/structmbr__partition) | **[PACKED](Files/disk__install_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[MEXOS_BOOT_PARTITION_LBA](Files/disk__install_8h#define-mexos-boot-partition-lba)** <br>Constants for disk installation.  |
|  | **[MEXOS_BOOT_PARTITION_SECTORS](Files/disk__install_8h#define-mexos-boot-partition-sectors)**  |
|  | **[MEXOS_DATA_PARTITION_TYPE](Files/disk__install_8h#define-mexos-data-partition-type)**  |
|  | **[MBR_SIGNATURE](Files/disk__install_8h#define-mbr-signature)** <br>Constants for FAT32 formatting.  |
|  | **[MBR_PARTITION_TABLE_OFFSET](Files/disk__install_8h#define-mbr-partition-table-offset)**  |
|  | **[MEXFS_ONLY_PARTITION_LBA](Files/disk__install_8h#define-mexfs-only-partition-lba)** <br>LBA of the only partition for mexFS-only installation.  |


## Functions Documentation

### function disk_install_find_data_partition

```cpp
bool disk_install_find_data_partition(
    uint8_t drive,
    uint32_t * first_lba,
    uint32_t * sector_count
)
```

Find the data partition on a given ATA drive. 

**Parameters**: 

  * **drive** The ATA drive number (0-3) 
  * **first_lba** Pointer to store the first LBA of the data partition 
  * **sector_count** Pointer to store the number of sectors in the data partition 
  * **drive** The ATA drive number (0-3) 
  * **first_lba** Pointer to store the first LBA of the data partition 
  * **sector_count** Pointer to store the number of sectors in the data partition 


**Return**: 

  * true if the data partition is found, false otherwise
  * true if the drive exists, false otherwise 



Find the data partition on a given ATA drive.


### function disk_install_hdd

```cpp
int disk_install_hdd(
    uint8_t drive
)
```

Install mexOS on a given ATA drive. 

**Parameters**: 

  * **drive** The ATA drive number (0-3) 


**Return**: 0 on success, -1 on error 

### function disk_install_hdd_mexfs_only

```cpp
int disk_install_hdd_mexfs_only(
    uint8_t drive
)
```

Install only the mexFS data partition on a given ATA drive, without creating a boot partition. 

**Parameters**: 

  * **drive** The ATA drive number (0-3) 


**Return**: A non-negative value on success, or -1 on error 


## Attributes Documentation

### variable PACKED

```cpp
struct mbr_partition PACKED;
```



## Macros Documentation

### define MEXOS_BOOT_PARTITION_LBA

```cpp
#define MEXOS_BOOT_PARTITION_LBA 4096U
```

Constants for disk installation. 

### define MEXOS_BOOT_PARTITION_SECTORS

```cpp
#define MEXOS_BOOT_PARTITION_SECTORS 131072U
```


### define MEXOS_DATA_PARTITION_TYPE

```cpp
#define MEXOS_DATA_PARTITION_TYPE 0x83
```


### define MBR_SIGNATURE

```cpp
#define MBR_SIGNATURE 0xAA55
```

Constants for FAT32 formatting. 

### define MBR_PARTITION_TABLE_OFFSET

```cpp
#define MBR_PARTITION_TABLE_OFFSET 446
```


### define MEXFS_ONLY_PARTITION_LBA

```cpp
#define MEXFS_ONLY_PARTITION_LBA 2048U
```

LBA of the only partition for mexFS-only installation. 

## Source code

```cpp
#ifndef KERNEL_DISK_INSTALL_H
#define KERNEL_DISK_INSTALL_H

#include "../../shared/types.h"

#define MEXOS_BOOT_PARTITION_LBA 4096U
#define MEXOS_BOOT_PARTITION_SECTORS 131072U
#define MEXOS_DATA_PARTITION_TYPE 0x83

#define MBR_SIGNATURE 0xAA55
#define MBR_PARTITION_TABLE_OFFSET 446

#define MEXFS_ONLY_PARTITION_LBA 2048U

struct mbr_partition
{
    uint8_t status;
    uint8_t first_chs[3];
    uint8_t type;
    uint8_t last_chs[3];
    uint32_t first_lba;
    uint32_t sector_count;
} PACKED;

struct mbr_sector
{
    uint8_t boot_code[MBR_PARTITION_TABLE_OFFSET];
    struct mbr_partition partitions[4];
    uint16_t signature;
} PACKED;

bool disk_install_find_data_partition(uint8_t drive, uint32_t* first_lba, uint32_t* sector_count);

int disk_install_hdd(uint8_t drive);

int disk_install_hdd_mexfs_only(uint8_t drive);

#endif
```


-------------------------------

Updated on 2026-12-14 at 19:32:30 +0000
