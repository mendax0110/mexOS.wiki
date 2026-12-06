---
title: usb_msc_cbw
summary: USB Mass Storage Class Command Block Wrapper (CBW) structure. 

---

# usb_msc_cbw



USB Mass Storage Class Command Block Wrapper (CBW) structure. 


`#include <usb_msc.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[signature](Classes/structusb__msc__cbw#variable-signature)**  |
| uint32_t | **[tag](Classes/structusb__msc__cbw#variable-tag)**  |
| uint32_t | **[transfer_length](Classes/structusb__msc__cbw#variable-transfer-length)**  |
| uint8_t | **[flags](Classes/structusb__msc__cbw#variable-flags)**  |
| uint8_t | **[lun](Classes/structusb__msc__cbw#variable-lun)**  |
| uint8_t | **[command_length](Classes/structusb__msc__cbw#variable-command-length)**  |
| uint8_t[16] | **[command](Classes/structusb__msc__cbw#variable-command)**  |

## Public Attributes Documentation

### variable signature

```cpp
uint32_t signature;
```


### variable tag

```cpp
uint32_t tag;
```


### variable transfer_length

```cpp
uint32_t transfer_length;
```


### variable flags

```cpp
uint8_t flags;
```


### variable lun

```cpp
uint8_t lun;
```


### variable command_length

```cpp
uint8_t command_length;
```


### variable command

```cpp
uint8_t[16] command;
```


-------------------------------

Updated on 2026-12-06 at 13:26:10 +0000