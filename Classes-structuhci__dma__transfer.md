---
title: uhci_dma_transfer
summary: Represents a UHCI DMA Transfer structure, containing a Queue Head, Transfer Descriptors, and Setup Packet. 

---

# uhci_dma_transfer



Represents a UHCI DMA Transfer structure, containing a Queue Head, Transfer Descriptors, and Setup Packet. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct [uhci_queue_head](Classes/structuhci__queue__head) | **[qh](Classes/structuhci__dma__transfer#variable-qh)**  |
| struct [uhci_transfer_descriptor](Classes/structuhci__transfer__descriptor)[3] | **[td](Classes/structuhci__dma__transfer#variable-td)**  |
| uint8_t[8] | **[setup](Classes/structuhci__dma__transfer#variable-setup)**  |

## Public Attributes Documentation

### variable qh

```cpp
struct uhci_queue_head qh;
```


### variable td

```cpp
struct uhci_transfer_descriptor[3] td;
```


### variable setup

```cpp
uint8_t[8] setup;
```


-------------------------------

Updated on 2026-12-06 at 13:26:10 +0000