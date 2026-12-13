---
title: kernel/drivers/usb/usb_msc.h

---

# kernel/drivers/usb/usb_msc.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[usb_msc_cbw](Classes/structusb__msc__cbw)** <br>USB Mass Storage Class Command Block Wrapper (CBW) structure.  |
| struct | **[usb_msc_csw](Classes/structusb__msc__csw)** <br>USB Mass Storage Class Command Status Wrapper (CSW) structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[usb_msc_build_read10](Files/usb__msc_8h#function-usb-msc-build-read10)**(struct [usb_msc_cbw](Classes/structusb__msc__cbw) * cbw, uint32_t tag, uint8_t lun, uint32_t lba, uint16_t block_count, uint16_t block_size)<br>Build a USB Mass Storage Class READ(10) command.  |
| bool | **[usb_msc_csw_is_success](Files/usb__msc_8h#function-usb-msc-csw-is-success)**(const struct [usb_msc_csw](Classes/structusb__msc__csw) * csw, uint32_t expected_tag, uint32_t expected_length)<br>Check if a USB Mass Storage Class Command Status Wrapper is successful.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [usb_msc_cbw](Classes/structusb__msc__cbw) | **[PACKED](Files/usb__msc_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[USB_MSC_CBW_SIGNATURE](Files/usb__msc_8h#define-usb-msc-cbw-signature)**  |
|  | **[USB_MSC_CSW_SIGNATURE](Files/usb__msc_8h#define-usb-msc-csw-signature)**  |
|  | **[USB_MSC_CBW_LENGTH](Files/usb__msc_8h#define-usb-msc-cbw-length)**  |
|  | **[USB_MSC_CSW_LENGTH](Files/usb__msc_8h#define-usb-msc-csw-length)**  |
|  | **[USB_MSC_SCSI_TEST_UNIT_READY](Files/usb__msc_8h#define-usb-msc-scsi-test-unit-ready)**  |
|  | **[USB_MSC_SCSI_INQUIRY](Files/usb__msc_8h#define-usb-msc-scsi-inquiry)**  |
|  | **[USB_MSC_SCSI_READ_CAPACITY10](Files/usb__msc_8h#define-usb-msc-scsi-read-capacity10)**  |
|  | **[USB_MSC_SCSI_READ10](Files/usb__msc_8h#define-usb-msc-scsi-read10)**  |
|  | **[USB_MSC_SCSI_WRITE10](Files/usb__msc_8h#define-usb-msc-scsi-write10)**  |
|  | **[USB_MSC_DIR_OUT](Files/usb__msc_8h#define-usb-msc-dir-out)**  |
|  | **[USB_MSC_DIR_IN](Files/usb__msc_8h#define-usb-msc-dir-in)**  |


## Functions Documentation

### function usb_msc_build_read10

```cpp
bool usb_msc_build_read10(
    struct usb_msc_cbw * cbw,
    uint32_t tag,
    uint8_t lun,
    uint32_t lba,
    uint16_t block_count,
    uint16_t block_size
)
```

Build a USB Mass Storage Class READ(10) command. 

**Parameters**: 

  * **cbw** The Command Block Wrapper to populate 
  * **tag** The unique tag for this command 
  * **lun** The Logical Unit Number to target 
  * **lba** The Logical Block Address to read from 
  * **block_count** The number of blocks to read 
  * **block_size** The size of each block in bytes 


**Return**: true on success, false on failure 

### function usb_msc_csw_is_success

```cpp
bool usb_msc_csw_is_success(
    const struct usb_msc_csw * csw,
    uint32_t expected_tag,
    uint32_t expected_length
)
```

Check if a USB Mass Storage Class Command Status Wrapper is successful. 

**Parameters**: 

  * **csw** The Command Status Wrapper to check 
  * **expected_tag** The expected tag for this command 
  * **expected_length** The expected transfer length for this command 


**Return**: true if the command was successful, false otherwise 


## Attributes Documentation

### variable PACKED

```cpp
struct usb_msc_cbw PACKED;
```



## Macros Documentation

### define USB_MSC_CBW_SIGNATURE

```cpp
#define USB_MSC_CBW_SIGNATURE 0x43425355u
```


### define USB_MSC_CSW_SIGNATURE

```cpp
#define USB_MSC_CSW_SIGNATURE 0x53425355u
```


### define USB_MSC_CBW_LENGTH

```cpp
#define USB_MSC_CBW_LENGTH 31
```


### define USB_MSC_CSW_LENGTH

```cpp
#define USB_MSC_CSW_LENGTH 13
```


### define USB_MSC_SCSI_TEST_UNIT_READY

```cpp
#define USB_MSC_SCSI_TEST_UNIT_READY 0x00
```


### define USB_MSC_SCSI_INQUIRY

```cpp
#define USB_MSC_SCSI_INQUIRY 0x12
```


### define USB_MSC_SCSI_READ_CAPACITY10

```cpp
#define USB_MSC_SCSI_READ_CAPACITY10 0x25
```


### define USB_MSC_SCSI_READ10

```cpp
#define USB_MSC_SCSI_READ10 0x28
```


### define USB_MSC_SCSI_WRITE10

```cpp
#define USB_MSC_SCSI_WRITE10 0x2A
```


### define USB_MSC_DIR_OUT

```cpp
#define USB_MSC_DIR_OUT 0x00
```


### define USB_MSC_DIR_IN

```cpp
#define USB_MSC_DIR_IN 0x80
```


## Source code

```cpp
#ifndef KERNEL_USB_MSC_H
#define KERNEL_USB_MSC_H

#include "../../../shared/types.h"

#define USB_MSC_CBW_SIGNATURE 0x43425355u // USBC on the wire
#define USB_MSC_CSW_SIGNATURE 0x53425355u // USBS on the wire

#define USB_MSC_CBW_LENGTH 31
#define USB_MSC_CSW_LENGTH 13

#define USB_MSC_SCSI_TEST_UNIT_READY 0x00
#define USB_MSC_SCSI_INQUIRY 0x12
#define USB_MSC_SCSI_READ_CAPACITY10 0x25
#define USB_MSC_SCSI_READ10 0x28
#define USB_MSC_SCSI_WRITE10 0x2A

#define USB_MSC_DIR_OUT 0x00
#define USB_MSC_DIR_IN 0x80

struct usb_msc_cbw
{
    uint32_t signature;
    uint32_t tag;
    uint32_t transfer_length;
    uint8_t flags;
    uint8_t lun;
    uint8_t command_length;
    uint8_t command[16];
} PACKED;

struct usb_msc_csw
{
    uint32_t signature;
    uint32_t tag;
    uint32_t residue;
    uint8_t status;
} PACKED;

bool usb_msc_build_read10(struct usb_msc_cbw* cbw, uint32_t tag, uint8_t lun, uint32_t lba, uint16_t block_count, uint16_t block_size);

bool usb_msc_csw_is_success(const struct usb_msc_csw* csw, uint32_t expected_tag, uint32_t expected_length);

#endif // KERNEL_USB_MSC_H
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000
