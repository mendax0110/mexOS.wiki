---
title: uhci_controller
summary: Represents a UHCI Controller structure, containing I/O base address, frame list, and status flags. 

---

# uhci_controller



Represents a UHCI Controller structure, containing I/O base address, frame list, and status flags. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[io_base](Classes/structuhci__controller#variable-io-base)**  |
| uint32_t * | **[frame_list](Classes/structuhci__controller#variable-frame-list)**  |
| uint32_t | **[frame_list_phys](Classes/structuhci__controller#variable-frame-list-phys)**  |
| bool | **[initialized](Classes/structuhci__controller#variable-initialized)**  |
| bool | **[transfer_active](Classes/structuhci__controller#variable-transfer-active)**  |
| bool | **[unusable](Classes/structuhci__controller#variable-unusable)**  |

## Public Attributes Documentation

### variable io_base

```cpp
uint16_t io_base;
```


### variable frame_list

```cpp
uint32_t * frame_list;
```


### variable frame_list_phys

```cpp
uint32_t frame_list_phys;
```


### variable initialized

```cpp
bool initialized;
```


### variable transfer_active

```cpp
bool transfer_active;
```


### variable unusable

```cpp
bool unusable;
```


-------------------------------

Updated on 2026-12-06 at 12:47:00 +0000