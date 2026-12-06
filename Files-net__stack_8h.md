---
title: kernel/drivers/network/net_stack.h

---

# kernel/drivers/network/net_stack.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[net_packet](Classes/structnet__packet)** <br>Represents a network packet with its data and length.  |
| struct | **[net_stack_t](Classes/structnet__stack__t)** <br>Represents the network stack with its packet handler.  |
| struct | **[ip_v4_header_t](Classes/structip__v4__header__t)** <br>IPv4 header structure (20 bytes, no options).  |
| struct | **[ethernet_frame_t](Classes/structethernet__frame__t)** <br>Ethernet frame structure (14 bytes header + payload).  |
| struct | **[arp_packet_t](Classes/structarp__packet__t)** <br>ARP packet structure (28 bytes).  |
| struct | **[udp_header_t](Classes/structudp__header__t)** <br>UDP header structure (8 bytes).  |
| struct | **[tcp_header_t](Classes/structtcp__header__t)** <br>TCP header structure (20 bytes, no options).  |
| struct | **[icmp_header_t](Classes/structicmp__header__t)** <br>ICMP header structure (8 bytes).  |
| struct | **[net_stack_config_t](Classes/structnet__stack__config__t)** <br>Network stack configuration structure.  |
| struct | **[net_stack_debug_stats_t](Classes/structnet__stack__debug__stats__t)** <br>Network stack debug statistics structure.  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef void(*)(const struct net_packet *packet) | **[net_packet_handler](Files/net__stack_8h#typedef-net-packet-handler)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[net_stack_init](Files/net__stack_8h#function-net-stack-init)**([net_packet_handler](Classes/structnet__packet__handler) handler)<br>Initialize the network stack.  |
| bool | **[configure_hardware_address](Files/net__stack_8h#function-configure-hardware-address)**(const uint8_t * mac_address)<br>Record the NIC's MAC address, used as the source for outgoing frames and to answer ARP requests.  |
| void | **[net_stack_set_ip_config](Files/net__stack_8h#function-net-stack-set-ip-config)**(uint32_t ip_address, uint32_t subnet_mask, uint32_t gateway)<br>Assign the stack's IPv4 address, subnet mask, and default gateway.  |
| void | **[net_stack_handle_frame](Files/net__stack_8h#function-net-stack-handle-frame)**(const uint8_t * data, size_t length)<br>Entry point called by the NIC driver's RX path for every received frame.  |
| bool | **[net_stack_send_frame](Files/net__stack_8h#function-net-stack-send-frame)**(const uint8_t dest_mac[6], uint16_t ethertype, const uint8_t * payload, size_t payload_length)<br>Send a raw ethernet frame via the active NIC.  |
| bool | **[net_stack_send_arp_request](Files/net__stack_8h#function-net-stack-send-arp-request)**(uint32_t target_ip)<br>Broadcast an ARP "who-has" request for the given target IP (host byte order).  |
| uint16_t | **[net_htons](Files/net__stack_8h#function-net-htons)**(uint16_t host16)<br>Convert a 16-bit value from host to network byte order.  |
| uint32_t | **[net_htonl](Files/net__stack_8h#function-net-htonl)**(uint32_t host32)<br>Convert a 32-bit value from host to network byte order.  |
| uint16_t | **[net_ntohs](Files/net__stack_8h#function-net-ntohs)**(uint16_t net16)<br>Convert a 16-bit value from network to host byte order.  |
| uint32_t | **[net_ntohl](Files/net__stack_8h#function-net-ntohl)**(uint32_t net32)<br>Convert a 32-bit value from network to host byte order.  |
| int | **[net_aton](Files/net__stack_8h#function-net-aton)**(const char * ip_addr, uint32_t * out_ip)<br>Check if a string is a valid IPv4 address and convert it to a 32-bit integer in host byte order.  |
| uint16_t | **[net_checksum](Files/net__stack_8h#function-net-checksum)**(const void * data, size_t length)<br>Standard Internet checksum (RFC 1071) over a buffer.  |
| struct net_stack_config | **[net_stack_get_config](Files/net__stack_8h#function-net-stack-get-config)**(void )<br>Retrieve the current network stack configuration.  |
| [net_stack_debug_stats_t](Classes/structnet__stack__debug__stats__t) | **[net_stack_get_debug_stats](Files/net__stack_8h#function-net-stack-get-debug-stats)**(void )<br>Retrieve counters showing how received frames progressed through ARP.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[ETHERTYPE_IPV4](Files/net__stack_8h#define-ethertype-ipv4)** <br>Ethertype values (network byte order handled internally, these are host-order constants).  |
|  | **[ETHERTYPE_ARP](Files/net__stack_8h#define-ethertype-arp)**  |
|  | **[IP_PROTO_ICMP](Files/net__stack_8h#define-ip-proto-icmp)** <br>IPv4 protocol numbers.  |
|  | **[IP_PROTO_TCP](Files/net__stack_8h#define-ip-proto-tcp)**  |
|  | **[IP_PROTO_UDP](Files/net__stack_8h#define-ip-proto-udp)**  |
|  | **[ARP_HTYPE_ETHERNET](Files/net__stack_8h#define-arp-htype-ethernet)** <br>ARP hardware/protocol types and opcodes.  |
|  | **[ARP_PTYPE_IPV4](Files/net__stack_8h#define-arp-ptype-ipv4)**  |
|  | **[ARP_OPCODE_REQUEST](Files/net__stack_8h#define-arp-opcode-request)**  |
|  | **[ARP_OPCODE_REPLY](Files/net__stack_8h#define-arp-opcode-reply)**  |
|  | **[ICMP_TYPE_ECHO_REPLY](Files/net__stack_8h#define-icmp-type-echo-reply)** <br>ICMP message types used by the minimal handler.  |
|  | **[ICMP_TYPE_ECHO_REQUEST](Files/net__stack_8h#define-icmp-type-echo-request)**  |

## Types Documentation

### typedef net_packet_handler

```cpp
typedef void(* net_packet_handler) (const struct net_packet *packet);
```



## Functions Documentation

### function net_stack_init

```cpp
void net_stack_init(
    net_packet_handler handler
)
```

Initialize the network stack. 

**Parameters**: 

  * **handler** Optional callback invoked for every packet the stack doesn't 


### function configure_hardware_address

```cpp
bool configure_hardware_address(
    const uint8_t * mac_address
)
```

Record the NIC's MAC address, used as the source for outgoing frames and to answer ARP requests. 

**Parameters**: 

  * **mac_address** Pointer to a 6-byte MAC address 


**Return**: true if the MAC address was accepted and stored, false if invalid 

### function net_stack_set_ip_config

```cpp
void net_stack_set_ip_config(
    uint32_t ip_address,
    uint32_t subnet_mask,
    uint32_t gateway
)
```

Assign the stack's IPv4 address, subnet mask, and default gateway. 

**Parameters**: 

  * **ip_address** IPv4 address in host byte order 
  * **subnet_mask** Subnet mask in host byte order 
  * **gateway** Default gateway in host byte order 


### function net_stack_handle_frame

```cpp
void net_stack_handle_frame(
    const uint8_t * data,
    size_t length
)
```

Entry point called by the NIC driver's RX path for every received frame. 

**Parameters**: 

  * **data** Pointer to the raw ethernet frame (starting at dest MAC), owned by the driver 
  * **length** Frame length in bytes, not including the trailing CRC 


### function net_stack_send_frame

```cpp
bool net_stack_send_frame(
    const uint8_t dest_mac[6],
    uint16_t ethertype,
    const uint8_t * payload,
    size_t payload_length
)
```

Send a raw ethernet frame via the active NIC. 

**Parameters**: 

  * **dest_mac** Pointer to a 6-byte destination MAC address 
  * **ethertype** EtherType value (host byte order) 
  * **payload** Pointer to the payload data to send 
  * **payload_length** Length of the payload in bytes (must be <= 1500) 


**Return**: true if handed off to the driver successfully 

### function net_stack_send_arp_request

```cpp
bool net_stack_send_arp_request(
    uint32_t target_ip
)
```

Broadcast an ARP "who-has" request for the given target IP (host byte order). 

**Parameters**: 

  * **target_ip** IPv4 address to query in host byte order 


**Return**: true if the request was sent successfully, false otherwise 

### function net_htons

```cpp
uint16_t net_htons(
    uint16_t host16
)
```

Convert a 16-bit value from host to network byte order. 

**Parameters**: 

  * **host16** Value in host byte order 


**Return**: Value in network byte order 

### function net_htonl

```cpp
uint32_t net_htonl(
    uint32_t host32
)
```

Convert a 32-bit value from host to network byte order. 

**Parameters**: 

  * **host32** Value in host byte order 


**Return**: Value in network byte order 

### function net_ntohs

```cpp
uint16_t net_ntohs(
    uint16_t net16
)
```

Convert a 16-bit value from network to host byte order. 

**Parameters**: 

  * **net16** Value in network byte order 


**Return**: Value in host byte order 

### function net_ntohl

```cpp
uint32_t net_ntohl(
    uint32_t net32
)
```

Convert a 32-bit value from network to host byte order. 

**Parameters**: 

  * **net32** Value in network byte order 


**Return**: Value in host byte order 

### function net_aton

```cpp
int net_aton(
    const char * ip_addr,
    uint32_t * out_ip
)
```

Check if a string is a valid IPv4 address and convert it to a 32-bit integer in host byte order. 

**Parameters**: 

  * **ip_addr** The null-terminated string containing the IPv4 address (e.g., " 
  * **out_ip** The pointer to a uint32_t that will receive the converted IP address in host byte order 


**Return**: A non-zero value if the conversion was successful, zero if the string is not a valid IPv4 address 

### function net_checksum

```cpp
uint16_t net_checksum(
    const void * data,
    size_t length
)
```

Standard Internet checksum (RFC 1071) over a buffer. 

**Parameters**: 

  * **data** Pointer to the data to checksum 
  * **length** Length in bytes 


**Return**: Checksum in network byte order, ready to place directly into a header field 

### function net_stack_get_config

```cpp
struct net_stack_config net_stack_get_config(
    void 
)
```

Retrieve the current network stack configuration. 

**Return**: A [net_stack_config_t](Classes/structnet__stack__config__t) struct containing the current MAC address, IPv4 address, subnet mask, and gateway 

### function net_stack_get_debug_stats

```cpp
net_stack_debug_stats_t net_stack_get_debug_stats(
    void 
)
```

Retrieve counters showing how received frames progressed through ARP. 

**Return**: A [net_stack_debug_stats_t](Classes/structnet__stack__debug__stats__t) struct containing the counters 



## Macros Documentation

### define ETHERTYPE_IPV4

```cpp
#define ETHERTYPE_IPV4 0x0800
```

Ethertype values (network byte order handled internally, these are host-order constants). 

### define ETHERTYPE_ARP

```cpp
#define ETHERTYPE_ARP 0x0806
```


### define IP_PROTO_ICMP

```cpp
#define IP_PROTO_ICMP 1
```

IPv4 protocol numbers. 

### define IP_PROTO_TCP

```cpp
#define IP_PROTO_TCP 6
```


### define IP_PROTO_UDP

```cpp
#define IP_PROTO_UDP 17
```


### define ARP_HTYPE_ETHERNET

```cpp
#define ARP_HTYPE_ETHERNET 1
```

ARP hardware/protocol types and opcodes. 

### define ARP_PTYPE_IPV4

```cpp
#define ARP_PTYPE_IPV4 0x0800
```


### define ARP_OPCODE_REQUEST

```cpp
#define ARP_OPCODE_REQUEST 1
```


### define ARP_OPCODE_REPLY

```cpp
#define ARP_OPCODE_REPLY 2
```


### define ICMP_TYPE_ECHO_REPLY

```cpp
#define ICMP_TYPE_ECHO_REPLY 0
```

ICMP message types used by the minimal handler. 

### define ICMP_TYPE_ECHO_REQUEST

```cpp
#define ICMP_TYPE_ECHO_REQUEST 8
```


## Source code

```cpp
#ifndef KERNEL_NET_STACK_H
#define KERNEL_NET_STACK_H

#include "../../shared/types.h"

struct net_packet
{
    uint8_t* data;
    size_t length;
};

typedef void (*net_packet_handler)(const struct net_packet* packet);

typedef struct net_stack
{
    net_packet_handler handler;
} net_stack_t;

#define ETHERTYPE_IPV4 0x0800
#define ETHERTYPE_ARP 0x0806

#define IP_PROTO_ICMP 1
#define IP_PROTO_TCP 6
#define IP_PROTO_UDP 17

#define ARP_HTYPE_ETHERNET 1
#define ARP_PTYPE_IPV4 0x0800
#define ARP_OPCODE_REQUEST 1
#define ARP_OPCODE_REPLY 2

#define ICMP_TYPE_ECHO_REPLY 0
#define ICMP_TYPE_ECHO_REQUEST 8

typedef struct ip_v4_header
{
    uint8_t version_ihl;
    uint8_t type_of_service;
    uint16_t total_length;
    uint16_t identification;
    uint16_t flags_fragment_offset;
    uint8_t time_to_live;
    uint8_t protocol;
    uint16_t header_checksum;
    uint32_t source_ip;
    uint32_t dest_ip;
} PACKED ip_v4_header_t;

typedef struct ethernet_frame
{
    uint8_t dest_mac[6];
    uint8_t source_mac[6];
    uint16_t ethertype;
    uint8_t payload[1500];
} PACKED ethernet_frame_t;

typedef struct arp_packet
{
    uint16_t hardware_type;
    uint16_t protocol_type;
    uint8_t hardware_size;
    uint8_t protocol_size;
    uint16_t opcode;
    uint8_t sender_mac[6];
    uint32_t sender_ip;
    uint8_t target_mac[6];
    uint32_t target_ip;
} PACKED arp_packet_t;

typedef struct udp_header
{
    uint16_t source_port;
    uint16_t dest_port;
    uint16_t length;
    uint16_t checksum;
} PACKED udp_header_t;

typedef struct tcp_header
{
    uint16_t source_port;
    uint16_t dest_port;
    uint32_t sequence_number;
    uint32_t acknowledgment_number;
    uint8_t data_offset_reserved;
    uint8_t flags;
    uint16_t window_size;
    uint16_t checksum;
    uint16_t urgent_pointer;
} PACKED tcp_header_t;

typedef struct icmp_header
{
    uint8_t type;
    uint8_t code;
    uint16_t checksum;
    uint32_t rest_of_header;
} PACKED icmp_header_t;

typedef struct net_stack_config
{
    uint8_t mac_address[6];
    uint32_t ip_address;
    uint32_t subnet_mask;
    uint32_t gateway;
} net_stack_config_t;

typedef struct net_stack_debug_stats
{
    uint32_t frames_received;
    uint32_t arp_frames;
    uint32_t arp_requests;
    uint32_t arp_requests_for_us;
    uint32_t arp_replies_queued;
    uint32_t arp_replies_failed;
    uint32_t last_arp_sender_ip;
    uint32_t last_arp_target_ip;
} net_stack_debug_stats_t;

void net_stack_init(net_packet_handler handler);

bool configure_hardware_address(const uint8_t* mac_address);

void net_stack_set_ip_config(uint32_t ip_address, uint32_t subnet_mask, uint32_t gateway);

void net_stack_handle_frame(const uint8_t* data, size_t length);

bool net_stack_send_frame(const uint8_t dest_mac[6], uint16_t ethertype, const uint8_t* payload, size_t payload_length);

bool net_stack_send_arp_request(uint32_t target_ip);

uint16_t net_htons(uint16_t host16);

uint32_t net_htonl(uint32_t host32);

uint16_t net_ntohs(uint16_t net16);

uint32_t net_ntohl(uint32_t net32);

int net_aton(const char* ip_addr, uint32_t* out_ip);

uint16_t net_checksum(const void* data, size_t length);

struct net_stack_config net_stack_get_config(void);

net_stack_debug_stats_t net_stack_get_debug_stats(void);

#endif // KERNEL_NET_STACK_H
```


-------------------------------

Updated on 2026-12-06 at 13:32:59 +0000
