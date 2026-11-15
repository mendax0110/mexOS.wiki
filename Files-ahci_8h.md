---
title: kernel/drivers/storage/ahci.h

---

# kernel/drivers/storage/ahci.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[fis_reg_h2d](Classes/structfis__reg__h2d)** <br>FIS - Register Host to Device.  |
| struct | **[hba_cmd_header](Classes/structhba__cmd__header)** <br>HBA Command Header.  |
| struct | **[hba_prdt_entry](Classes/structhba__prdt__entry)** <br>Physical Region Descriptor Table entry.  |
| struct | **[hba_cmd_tbl](Classes/structhba__cmd__tbl)** <br>Command Table.  |
| struct | **[hba_fis](Classes/structhba__fis)** <br>Received FIS structure.  |
| struct | **[hba_port](Classes/structhba__port)** <br>HBA Port structure.  |
| struct | **[hba_mem](Classes/structhba__mem)** <br>HBA Memory structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[ahci_init](Files/ahci_8h#function-ahci-init)**(void )<br>Initialize AHCI driver.  |
| int | **[ahci_read_sectors](Files/ahci_8h#function-ahci-read-sectors)**(uint8_t port, uint64_t lba, uint16_t count, void * buffer)<br>Read sectors from AHCI drive.  |
| int | **[ahci_write_sectors](Files/ahci_8h#function-ahci-write-sectors)**(uint8_t port, uint64_t lba, uint16_t count, const void * buffer)<br>Write sectors to AHCI drive.  |
| int | **[ahci_identify_device](Files/ahci_8h#function-ahci-identify-device)**(uint8_t port, const uint16_t * buffer)<br>Identifies the device.  |
| bool | **[ahci_port_exists](Files/ahci_8h#function-ahci-port-exists)**(uint8_t port)<br>Check if a port has a device attached.  |
| uint64_t | **[ahci_get_port_size](Files/ahci_8h#function-ahci-get-port-size)**(uint8_t port)<br>Get device size in sectors.  |
| void | **[ahci_shutdown](Files/ahci_8h#function-ahci-shutdown)**(void )<br>Shutdown AHCI driver Cleans up resources and prepares for system shutdown.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [fis_reg_h2d](Classes/structfis__reg__h2d) | **[PACKED](Files/ahci_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[AHCI_HBA_CAP](Files/ahci_8h#define-ahci-hba-cap)**  |
|  | **[AHCI_HBA_GHC](Files/ahci_8h#define-ahci-hba-ghc)**  |
|  | **[AHCI_HBA_IS](Files/ahci_8h#define-ahci-hba-is)**  |
|  | **[AHCI_HBA_PI](Files/ahci_8h#define-ahci-hba-pi)**  |
|  | **[AHCI_HBA_VS](Files/ahci_8h#define-ahci-hba-vs)**  |
|  | **[AHCI_PORT_CLB](Files/ahci_8h#define-ahci-port-clb)**  |
|  | **[AHCI_PORT_CLBU](Files/ahci_8h#define-ahci-port-clbu)**  |
|  | **[AHCI_PORT_FB](Files/ahci_8h#define-ahci-port-fb)**  |
|  | **[AHCI_PORT_FBU](Files/ahci_8h#define-ahci-port-fbu)**  |
|  | **[AHCI_PORT_IS](Files/ahci_8h#define-ahci-port-is)**  |
|  | **[AHCI_PORT_IE](Files/ahci_8h#define-ahci-port-ie)**  |
|  | **[AHCI_PORT_CMD](Files/ahci_8h#define-ahci-port-cmd)**  |
|  | **[AHCI_PORT_TFD](Files/ahci_8h#define-ahci-port-tfd)**  |
|  | **[AHCI_PORT_SIG](Files/ahci_8h#define-ahci-port-sig)**  |
|  | **[AHCI_PORT_SSTS](Files/ahci_8h#define-ahci-port-ssts)**  |
|  | **[AHCI_PORT_SCTL](Files/ahci_8h#define-ahci-port-sctl)**  |
|  | **[AHCI_PORT_SERR](Files/ahci_8h#define-ahci-port-serr)**  |
|  | **[AHCI_PORT_SACT](Files/ahci_8h#define-ahci-port-sact)**  |
|  | **[AHCI_PORT_CI](Files/ahci_8h#define-ahci-port-ci)**  |
|  | **[AHCI_PORT_CMD_ST](Files/ahci_8h#define-ahci-port-cmd-st)**  |
|  | **[AHCI_PORT_CMD_FRE](Files/ahci_8h#define-ahci-port-cmd-fre)**  |
|  | **[AHCI_PORT_CMD_FR](Files/ahci_8h#define-ahci-port-cmd-fr)**  |
|  | **[AHCI_PORT_CMD_CR](Files/ahci_8h#define-ahci-port-cmd-cr)**  |
|  | **[AHCI_GHC_AHCI_EN](Files/ahci_8h#define-ahci-ghc-ahci-en)**  |
|  | **[AHCI_GHC_IE](Files/ahci_8h#define-ahci-ghc-ie)**  |
|  | **[AHCI_GHC_HR](Files/ahci_8h#define-ahci-ghc-hr)**  |
|  | **[AHCI_DEV_NULL](Files/ahci_8h#define-ahci-dev-null)**  |
|  | **[AHCI_DEV_SATA](Files/ahci_8h#define-ahci-dev-sata)**  |
|  | **[AHCI_DEV_SATAPI](Files/ahci_8h#define-ahci-dev-satapi)**  |
|  | **[AHCI_DEV_SEMB](Files/ahci_8h#define-ahci-dev-semb)**  |
|  | **[AHCI_DEV_PM](Files/ahci_8h#define-ahci-dev-pm)**  |
|  | **[AHCI_SIG_ATA](Files/ahci_8h#define-ahci-sig-ata)**  |
|  | **[AHCI_SIG_ATAPI](Files/ahci_8h#define-ahci-sig-atapi)**  |
|  | **[AHCI_SIG_SEMB](Files/ahci_8h#define-ahci-sig-semb)**  |
|  | **[AHCI_SIG_PM](Files/ahci_8h#define-ahci-sig-pm)**  |
|  | **[FIS_TYPE_REG_H2D](Files/ahci_8h#define-fis-type-reg-h2d)**  |
|  | **[FIS_TYPE_REG_D2H](Files/ahci_8h#define-fis-type-reg-d2h)**  |
|  | **[FIS_TYPE_DMA_ACT](Files/ahci_8h#define-fis-type-dma-act)**  |
|  | **[FIS_TYPE_DMA_SETUP](Files/ahci_8h#define-fis-type-dma-setup)**  |
|  | **[FIS_TYPE_DATA](Files/ahci_8h#define-fis-type-data)**  |
|  | **[FIS_TYPE_BIST](Files/ahci_8h#define-fis-type-bist)**  |
|  | **[FIS_TYPE_PIO_SETU](Files/ahci_8h#define-fis-type-pio-setu)**  |
|  | **[FIS_TYPE_DEV_BITS](Files/ahci_8h#define-fis-type-dev-bits)**  |
|  | **[ATA_CMD_READ_DMA_EX](Files/ahci_8h#define-ata-cmd-read-dma-ex)**  |
|  | **[ATA_CMD_WRITE_DMA_EX](Files/ahci_8h#define-ata-cmd-write-dma-ex)**  |
|  | **[ATA_CMD_IDENTIFY](Files/ahci_8h#define-ata-cmd-identify)**  |


## Functions Documentation

### function ahci_init

```cpp
int ahci_init(
    void 
)
```

Initialize AHCI driver. 

**Return**: 0 on success, negative on error 

### function ahci_read_sectors

```cpp
int ahci_read_sectors(
    uint8_t port,
    uint64_t lba,
    uint16_t count,
    void * buffer
)
```

Read sectors from AHCI drive. 

**Parameters**: 

  * **port** Port number (0-31) 
  * **lba** Logical block address 
  * **count** Number of sectors to read 
  * **buffer** Buffer to store read data 


**Return**: 0 on success, negative on error 

### function ahci_write_sectors

```cpp
int ahci_write_sectors(
    uint8_t port,
    uint64_t lba,
    uint16_t count,
    const void * buffer
)
```

Write sectors to AHCI drive. 

**Parameters**: 

  * **port** Port number (0-31) 
  * **lba** Logical block address 
  * **count** Number of sectors to write 
  * **buffer** Buffer containing data to write 


**Return**: 0 on success, negative on error 

### function ahci_identify_device

```cpp
int ahci_identify_device(
    uint8_t port,
    const uint16_t * buffer
)
```

Identifies the device. 

**Parameters**: 

  * **port** The port 
  * **buffer** The buffer to store the identification data 


**Return**: 0 on success, negative on error 

### function ahci_port_exists

```cpp
bool ahci_port_exists(
    uint8_t port
)
```

Check if a port has a device attached. 

**Parameters**: 

  * **port** Port number (0-31) 


**Return**: true if device exists, false otherwise 

### function ahci_get_port_size

```cpp
uint64_t ahci_get_port_size(
    uint8_t port
)
```

Get device size in sectors. 

**Parameters**: 

  * **port** Port number (0-31) 


**Return**: Number of sectors, or 0 if port doesn't exist 

### function ahci_shutdown

```cpp
void ahci_shutdown(
    void 
)
```

Shutdown AHCI driver Cleans up resources and prepares for system shutdown. 


## Attributes Documentation

### variable PACKED

```cpp
struct fis_reg_h2d PACKED;
```



## Macros Documentation

### define AHCI_HBA_CAP

```cpp
#define AHCI_HBA_CAP 0x00
```


### define AHCI_HBA_GHC

```cpp
#define AHCI_HBA_GHC 0x04
```


### define AHCI_HBA_IS

```cpp
#define AHCI_HBA_IS 0x08
```


### define AHCI_HBA_PI

```cpp
#define AHCI_HBA_PI 0x0C
```


### define AHCI_HBA_VS

```cpp
#define AHCI_HBA_VS 0x10
```


### define AHCI_PORT_CLB

```cpp
#define AHCI_PORT_CLB 0x00
```


### define AHCI_PORT_CLBU

```cpp
#define AHCI_PORT_CLBU 0x04
```


### define AHCI_PORT_FB

```cpp
#define AHCI_PORT_FB 0x08
```


### define AHCI_PORT_FBU

```cpp
#define AHCI_PORT_FBU 0x0C
```


### define AHCI_PORT_IS

```cpp
#define AHCI_PORT_IS 0x10
```


### define AHCI_PORT_IE

```cpp
#define AHCI_PORT_IE 0x14
```


### define AHCI_PORT_CMD

```cpp
#define AHCI_PORT_CMD 0x18
```


### define AHCI_PORT_TFD

```cpp
#define AHCI_PORT_TFD 0x20
```


### define AHCI_PORT_SIG

```cpp
#define AHCI_PORT_SIG 0x24
```


### define AHCI_PORT_SSTS

```cpp
#define AHCI_PORT_SSTS 0x28
```


### define AHCI_PORT_SCTL

```cpp
#define AHCI_PORT_SCTL 0x2C
```


### define AHCI_PORT_SERR

```cpp
#define AHCI_PORT_SERR 0x30
```


### define AHCI_PORT_SACT

```cpp
#define AHCI_PORT_SACT 0x34
```


### define AHCI_PORT_CI

```cpp
#define AHCI_PORT_CI 0x38
```


### define AHCI_PORT_CMD_ST

```cpp
#define AHCI_PORT_CMD_ST (1 << 0)
```


### define AHCI_PORT_CMD_FRE

```cpp
#define AHCI_PORT_CMD_FRE (1 << 4)
```


### define AHCI_PORT_CMD_FR

```cpp
#define AHCI_PORT_CMD_FR (1 << 14)
```


### define AHCI_PORT_CMD_CR

```cpp
#define AHCI_PORT_CMD_CR (1 << 15)
```


### define AHCI_GHC_AHCI_EN

```cpp
#define AHCI_GHC_AHCI_EN (1 << 31)
```


### define AHCI_GHC_IE

```cpp
#define AHCI_GHC_IE (1 << 1)
```


### define AHCI_GHC_HR

```cpp
#define AHCI_GHC_HR (1 << 0)
```


### define AHCI_DEV_NULL

```cpp
#define AHCI_DEV_NULL 0
```


### define AHCI_DEV_SATA

```cpp
#define AHCI_DEV_SATA 1
```


### define AHCI_DEV_SATAPI

```cpp
#define AHCI_DEV_SATAPI 2
```


### define AHCI_DEV_SEMB

```cpp
#define AHCI_DEV_SEMB 3
```


### define AHCI_DEV_PM

```cpp
#define AHCI_DEV_PM 4
```


### define AHCI_SIG_ATA

```cpp
#define AHCI_SIG_ATA 0x00000101
```


### define AHCI_SIG_ATAPI

```cpp
#define AHCI_SIG_ATAPI 0xEB140101
```


### define AHCI_SIG_SEMB

```cpp
#define AHCI_SIG_SEMB 0xC33C0101
```


### define AHCI_SIG_PM

```cpp
#define AHCI_SIG_PM 0x96690101
```


### define FIS_TYPE_REG_H2D

```cpp
#define FIS_TYPE_REG_H2D 0x27
```


### define FIS_TYPE_REG_D2H

```cpp
#define FIS_TYPE_REG_D2H 0x34
```


### define FIS_TYPE_DMA_ACT

```cpp
#define FIS_TYPE_DMA_ACT 0x39
```


### define FIS_TYPE_DMA_SETUP

```cpp
#define FIS_TYPE_DMA_SETUP 0x41
```


### define FIS_TYPE_DATA

```cpp
#define FIS_TYPE_DATA 0x46
```


### define FIS_TYPE_BIST

```cpp
#define FIS_TYPE_BIST 0x58
```


### define FIS_TYPE_PIO_SETU

```cpp
#define FIS_TYPE_PIO_SETU 0x5F
```


### define FIS_TYPE_DEV_BITS

```cpp
#define FIS_TYPE_DEV_BITS 0xA1
```


### define ATA_CMD_READ_DMA_EX

```cpp
#define ATA_CMD_READ_DMA_EX 0x25
```


### define ATA_CMD_WRITE_DMA_EX

```cpp
#define ATA_CMD_WRITE_DMA_EX 0x35
```


### define ATA_CMD_IDENTIFY

```cpp
#define ATA_CMD_IDENTIFY 0xEC
```


## Source code

```cpp
#ifndef KERNEL_AHCI_H
#define KERNEL_AHCI_H

#include "../../../shared/types.h"

// HBA (Host Bus Adapter) Memory Registers
#define AHCI_HBA_CAP 0x00
#define AHCI_HBA_GHC 0x04
#define AHCI_HBA_IS 0x08
#define AHCI_HBA_PI 0x0C
#define AHCI_HBA_VS 0x10

// Port Registers (offset from port base)
#define AHCI_PORT_CLB 0x00
#define AHCI_PORT_CLBU 0x04
#define AHCI_PORT_FB 0x08
#define AHCI_PORT_FBU 0x0C
#define AHCI_PORT_IS 0x10
#define AHCI_PORT_IE 0x14
#define AHCI_PORT_CMD 0x18
#define AHCI_PORT_TFD 0x20
#define AHCI_PORT_SIG 0x24
#define AHCI_PORT_SSTS 0x28
#define AHCI_PORT_SCTL 0x2C
#define AHCI_PORT_SERR 0x30
#define AHCI_PORT_SACT 0x34
#define AHCI_PORT_CI 0x38

// Port Command Register bits
#define AHCI_PORT_CMD_ST (1 << 0)
#define AHCI_PORT_CMD_FRE (1 << 4)
#define AHCI_PORT_CMD_FR (1 << 14)
#define AHCI_PORT_CMD_CR (1 << 15)

// Global HBA Control bits
#define AHCI_GHC_AHCI_EN (1 << 31)
#define AHCI_GHC_IE (1 << 1)
#define AHCI_GHC_HR (1 << 0)

// Device types
#define AHCI_DEV_NULL 0
#define AHCI_DEV_SATA 1
#define AHCI_DEV_SATAPI 2
#define AHCI_DEV_SEMB 3
#define AHCI_DEV_PM 4

// SATA signature values
#define AHCI_SIG_ATA 0x00000101
#define AHCI_SIG_ATAPI 0xEB140101
#define AHCI_SIG_SEMB 0xC33C0101
#define AHCI_SIG_PM 0x96690101

// FIS (Frame Information Structure) types
#define FIS_TYPE_REG_H2D 0x27
#define FIS_TYPE_REG_D2H 0x34
#define FIS_TYPE_DMA_ACT 0x39
#define FIS_TYPE_DMA_SETUP 0x41
#define FIS_TYPE_DATA 0x46
#define FIS_TYPE_BIST 0x58
#define FIS_TYPE_PIO_SETU 0x5F
#define FIS_TYPE_DEV_BITS 0xA1

// ATA commands
#define ATA_CMD_READ_DMA_EX 0x25
#define ATA_CMD_WRITE_DMA_EX 0x35
#define ATA_CMD_IDENTIFY 0xEC

struct fis_reg_h2d
{
    uint8_t fis_type;
    uint8_t pmport:4;
    uint8_t rsv0:3;
    uint8_t c:1;
    uint8_t command;
    uint8_t featurel;

    uint8_t lba0;
    uint8_t lba1;
    uint8_t lba2;
    uint8_t device;

    uint8_t lba3;
    uint8_t lba4;
    uint8_t lba5;
    uint8_t featureh;

    uint16_t count;
    uint8_t icc;
    uint8_t control;

    uint8_t rsv1[4];
} PACKED;

struct hba_cmd_header
{
    uint8_t cfl:5;
    uint8_t a:1;
    uint8_t w:1;
    uint8_t p:1;

    uint8_t r:1;
    uint8_t b:1;
    uint8_t c:1;
    uint8_t rsv0:1;
    uint8_t pmp:4;

    uint16_t prdtl;
    uint32_t prdbc;
    uint32_t ctba;
    uint32_t ctbau;
    uint32_t rsv1[4];
} PACKED;

struct hba_prdt_entry
{
    uint32_t dba;
    uint32_t dbau;
    uint32_t rsv0;
    uint32_t dbc:22;
    uint32_t rsv1:9;
    uint32_t i:1;
} PACKED;

struct hba_cmd_tbl
{
    uint8_t cfis[64];
    uint8_t acmd[16];
    uint8_t rsv[48];
    struct hba_prdt_entry prdt_entry[1];
} PACKED;

struct hba_fis
{
    uint8_t dsfis[0x20];
    uint8_t rsv0[4];
    uint8_t psfis[0x20];
    uint8_t rsv1[12];
    uint8_t rfis[0x18];
    uint8_t rsv2[4];
    uint8_t sdbfis[8];
    uint8_t ufis[64];
    uint8_t rsv3[96];
} PACKED;

struct hba_port
{
    uint32_t clb;
    uint32_t clbu;
    uint32_t fb;
    uint32_t fbu;
    uint32_t is;
    uint32_t ie;
    uint32_t cmd;
    uint32_t rsv0;
    uint32_t tfd;
    uint32_t sig;
    uint32_t ssts;
    uint32_t sctl;
    uint32_t serr;
    uint32_t sact;
    uint32_t ci;
    uint32_t sntf;
    uint32_t fbs;
    uint32_t rsv1[11];
    uint32_t vendor[4];
} PACKED;

struct hba_mem
{
    uint32_t cap;
    uint32_t ghc;
    uint32_t is;
    uint32_t pi;
    uint32_t vs;
    uint32_t ccc_ctl;
    uint32_t ccc_pts;
    uint32_t em_loc;
    uint32_t em_ctl;
    uint32_t cap2;
    uint32_t bohc;
    uint8_t rsv[0xA0-0x2C];
    uint8_t vendor[0x100-0xA0];
    struct hba_port ports[32];
} PACKED;

int ahci_init(void);

int ahci_read_sectors(uint8_t port, uint64_t lba, uint16_t count, void* buffer);

int ahci_write_sectors(uint8_t port, uint64_t lba, uint16_t count, const void* buffer);

int ahci_identify_device(uint8_t port, const uint16_t* buffer);

bool ahci_port_exists(uint8_t port);

uint64_t ahci_get_port_size(uint8_t port);

void ahci_shutdown(void);

#endif // KERNEL_AHCI_H
```


-------------------------------

Updated on 2026-11-15 at 14:09:38 +0000
