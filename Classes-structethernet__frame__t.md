---
title: ethernet_frame_t
summary: Ethernet frame structure (14 bytes header + payload). 

---

# ethernet_frame_t



Ethernet frame structure (14 bytes header + payload). 


`#include <net_stack.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t[6] | **[dest_mac](Classes/structethernet__frame__t#variable-dest-mac)**  |
| uint8_t[6] | **[source_mac](Classes/structethernet__frame__t#variable-source-mac)**  |
| uint16_t | **[ethertype](Classes/structethernet__frame__t#variable-ethertype)**  |
| uint8_t[1500] | **[payload](Classes/structethernet__frame__t#variable-payload)**  |

## Public Attributes Documentation

### variable dest_mac

```cpp
uint8_t[6] dest_mac;
```


### variable source_mac

```cpp
uint8_t[6] source_mac;
```


### variable ethertype

```cpp
uint16_t ethertype;
```


### variable payload

```cpp
uint8_t[1500] payload;
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000