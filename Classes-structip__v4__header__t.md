---
title: ip_v4_header_t
summary: IPv4 header structure (20 bytes, no options). 

---

# ip_v4_header_t



IPv4 header structure (20 bytes, no options). 


`#include <net_stack.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[version_ihl](Classes/structip__v4__header__t#variable-version-ihl)**  |
| uint8_t | **[type_of_service](Classes/structip__v4__header__t#variable-type-of-service)**  |
| uint16_t | **[total_length](Classes/structip__v4__header__t#variable-total-length)**  |
| uint16_t | **[identification](Classes/structip__v4__header__t#variable-identification)**  |
| uint16_t | **[flags_fragment_offset](Classes/structip__v4__header__t#variable-flags-fragment-offset)**  |
| uint8_t | **[time_to_live](Classes/structip__v4__header__t#variable-time-to-live)**  |
| uint8_t | **[protocol](Classes/structip__v4__header__t#variable-protocol)**  |
| uint16_t | **[header_checksum](Classes/structip__v4__header__t#variable-header-checksum)**  |
| uint32_t | **[source_ip](Classes/structip__v4__header__t#variable-source-ip)**  |
| uint32_t | **[dest_ip](Classes/structip__v4__header__t#variable-dest-ip)**  |

## Public Attributes Documentation

### variable version_ihl

```cpp
uint8_t version_ihl;
```


### variable type_of_service

```cpp
uint8_t type_of_service;
```


### variable total_length

```cpp
uint16_t total_length;
```


### variable identification

```cpp
uint16_t identification;
```


### variable flags_fragment_offset

```cpp
uint16_t flags_fragment_offset;
```


### variable time_to_live

```cpp
uint8_t time_to_live;
```


### variable protocol

```cpp
uint8_t protocol;
```


### variable header_checksum

```cpp
uint16_t header_checksum;
```


### variable source_ip

```cpp
uint32_t source_ip;
```


### variable dest_ip

```cpp
uint32_t dest_ip;
```


-------------------------------

Updated on 2026-11-01 at 19:06:38 +0000