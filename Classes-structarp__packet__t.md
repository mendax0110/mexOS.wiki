---
title: arp_packet_t
summary: ARP packet structure (28 bytes). 

---

# arp_packet_t



ARP packet structure (28 bytes). 


`#include <net_stack.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[hardware_type](Classes/structarp__packet__t#variable-hardware-type)**  |
| uint16_t | **[protocol_type](Classes/structarp__packet__t#variable-protocol-type)**  |
| uint8_t | **[hardware_size](Classes/structarp__packet__t#variable-hardware-size)**  |
| uint8_t | **[protocol_size](Classes/structarp__packet__t#variable-protocol-size)**  |
| uint16_t | **[opcode](Classes/structarp__packet__t#variable-opcode)**  |
| uint8_t[6] | **[sender_mac](Classes/structarp__packet__t#variable-sender-mac)**  |
| uint32_t | **[sender_ip](Classes/structarp__packet__t#variable-sender-ip)**  |
| uint8_t[6] | **[target_mac](Classes/structarp__packet__t#variable-target-mac)**  |
| uint32_t | **[target_ip](Classes/structarp__packet__t#variable-target-ip)**  |

## Public Attributes Documentation

### variable hardware_type

```cpp
uint16_t hardware_type;
```


### variable protocol_type

```cpp
uint16_t protocol_type;
```


### variable hardware_size

```cpp
uint8_t hardware_size;
```


### variable protocol_size

```cpp
uint8_t protocol_size;
```


### variable opcode

```cpp
uint16_t opcode;
```


### variable sender_mac

```cpp
uint8_t[6] sender_mac;
```


### variable sender_ip

```cpp
uint32_t sender_ip;
```


### variable target_mac

```cpp
uint8_t[6] target_mac;
```


### variable target_ip

```cpp
uint32_t target_ip;
```


-------------------------------

Updated on 2026-12-06 at 13:36:03 +0000