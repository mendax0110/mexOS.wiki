---
title: kernel/drivers/network/net_stack.c

---

# kernel/drivers/network/net_stack.c



## Functions

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[net_htons](Files/net__stack_8c#function-net-htons)**(uint16_t host16)<br>Convert a 16-bit value from host to network byte order.  |
| uint32_t | **[net_htonl](Files/net__stack_8c#function-net-htonl)**(uint32_t host32)<br>Convert a 32-bit value from host to network byte order.  |
| uint16_t | **[net_ntohs](Files/net__stack_8c#function-net-ntohs)**(uint16_t net16)<br>Convert a 16-bit value from network to host byte order.  |
| uint32_t | **[net_ntohl](Files/net__stack_8c#function-net-ntohl)**(uint32_t net32)<br>Convert a 32-bit value from network to host byte order.  |
| int | **[net_aton](Files/net__stack_8c#function-net-aton)**(const char * ip_addr, uint32_t * out_ip)<br>Check if a string is a valid IPv4 address and convert it to a 32-bit integer in host byte order.  |
| struct net_stack_config | **[net_stack_get_config](Files/net__stack_8c#function-net-stack-get-config)**(void )<br>Retrieve the current network stack configuration.  |
| [net_stack_debug_stats_t](Classes/structnet__stack__debug__stats__t) | **[net_stack_get_debug_stats](Files/net__stack_8c#function-net-stack-get-debug-stats)**(void )<br>Retrieve counters showing how received frames progressed through ARP.  |
| uint16_t | **[net_checksum](Files/net__stack_8c#function-net-checksum)**(const void * data, size_t length)<br>Standard Internet checksum (RFC 1071) over a buffer.  |
| void | **[net_stack_init](Files/net__stack_8c#function-net-stack-init)**([net_packet_handler](Classes/structnet__packet__handler) handler)<br>Initialize the network stack.  |
| bool | **[configure_hardware_address](Files/net__stack_8c#function-configure-hardware-address)**(const uint8_t * mac_address)<br>Record the NIC's MAC address, used as the source for outgoing frames and to answer ARP requests.  |
| void | **[net_stack_set_ip_config](Files/net__stack_8c#function-net-stack-set-ip-config)**(uint32_t ip_address, uint32_t subnet_mask, uint32_t gateway)<br>Assign the stack's IPv4 address, subnet mask, and default gateway.  |
| bool | **[net_stack_send_frame](Files/net__stack_8c#function-net-stack-send-frame)**(const uint8_t dest_mac[6], uint16_t ethertype, const uint8_t * payload, size_t payload_length)<br>Send a raw ethernet frame via the active NIC.  |
| bool | **[net_stack_send_arp_request](Files/net__stack_8c#function-net-stack-send-arp-request)**(uint32_t target_ip)<br>Broadcast an ARP "who-has" request for the given target IP (host byte order).  |
| void | **[net_stack_handle_arp](Files/net__stack_8c#function-net-stack-handle-arp)**(const [arp_packet_t](Classes/structarp__packet__t) * arp) |
| void | **[net_stack_handle_icmp](Files/net__stack_8c#function-net-stack-handle-icmp)**(const [ip_v4_header_t](Classes/structip__v4__header__t) * ip, const uint8_t * icmp_data, const size_t icmp_length, const uint8_t sender_mac[6]) |
| void | **[net_stack_handle_ipv4](Files/net__stack_8c#function-net-stack-handle-ipv4)**(const [ip_v4_header_t](Classes/structip__v4__header__t) * ip, const size_t frame_remaining, const uint8_t sender_mac[6]) |
| void | **[net_stack_handle_frame](Files/net__stack_8c#function-net-stack-handle-frame)**(const uint8_t * data, size_t length)<br>Entry point called by the NIC driver's RX path for every received frame.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [net_stack_t](Classes/structnet__stack__t) | **[g_stack](Files/net__stack_8c#variable-g-stack)**  |
| [net_stack_config_t](Classes/structnet__stack__config__t) | **[g_config](Files/net__stack_8c#variable-g-config)**  |
| [net_stack_debug_stats_t](Classes/structnet__stack__debug__stats__t) | **[g_debug_stats](Files/net__stack_8c#variable-g-debug-stats)**  |
| const uint8_t[6] | **[BROADCAST_MAC](Files/net__stack_8c#variable-broadcast-mac)**  |


## Functions Documentation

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

### function net_stack_handle_arp

```cpp
static void net_stack_handle_arp(
    const arp_packet_t * arp
)
```


### function net_stack_handle_icmp

```cpp
static void net_stack_handle_icmp(
    const ip_v4_header_t * ip,
    const uint8_t * icmp_data,
    const size_t icmp_length,
    const uint8_t sender_mac[6]
)
```


### function net_stack_handle_ipv4

```cpp
static void net_stack_handle_ipv4(
    const ip_v4_header_t * ip,
    const size_t frame_remaining,
    const uint8_t sender_mac[6]
)
```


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



## Attributes Documentation

### variable g_stack

```cpp
static net_stack_t g_stack;
```


### variable g_config

```cpp
static net_stack_config_t g_config;
```


### variable g_debug_stats

```cpp
static net_stack_debug_stats_t g_debug_stats;
```


### variable BROADCAST_MAC

```cpp
static const uint8_t[6] BROADCAST_MAC = { 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF };
```



## Source code

```cpp
#include "net_stack.h"
#include "network.h"
#include "lib/log.h"
#include "lib/string.h"

static net_stack_t g_stack;
static net_stack_config_t g_config;
static net_stack_debug_stats_t g_debug_stats;

static const uint8_t BROADCAST_MAC[6] = { 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF };

uint16_t net_htons(const uint16_t host16)
{
    return (uint16_t)((host16 << 8) | (host16 >> 8));
}

uint32_t net_htonl(const uint32_t host32)
{
    return ((host32 & 0x000000FFu) << 24) |
           ((host32 & 0x0000FF00u) << 8)  |
           ((host32 & 0x00FF0000u) >> 8)  |
           ((host32 & 0xFF000000u) >> 24);
}

uint16_t net_ntohs(const uint16_t net16)
{
    return net_htons(net16); // Symmetric
}

uint32_t net_ntohl(const uint32_t net32)
{
    return net_htonl(net32); // Symmetric
}

int net_aton(const char* ip_addr, uint32_t* out_ip)
{
    if (!ip_addr || !out_ip)
    {
        return 0;
    }

    uint32_t result = 0;
    int octet_count = 0;
    const char* ptr = ip_addr;

    while (*ptr && octet_count < 4)
    {
        char* endptr;
        const long_t octet = strtol(ptr, &endptr, 10);

        if (octet < 0 || octet > 255 || endptr == ptr)
        {
            return 0;
        }

        result = (result << 8) | (uint32_t)octet;
        octet_count++;

        if (*endptr == '.')
        {
            ptr = endptr + 1;
        }
        else if (*endptr == '\0' && octet_count == 4)
        {
            break;
        }
        else
        {
            return 0;
        }
    }

    if (octet_count != 4)
    {
        return 0;
    }

    *out_ip = result;
    return 1;
}

struct net_stack_config net_stack_get_config(void)
{
    return g_config;
}

net_stack_debug_stats_t net_stack_get_debug_stats(void)
{
    return g_debug_stats;
}

uint16_t net_checksum(const void* data, size_t length)
{
    const uint8_t* bytes = data;
    uint32_t sum = 0;

    while (length > 1)
    {
        const uint16_t word = (uint16_t)((bytes[0] << 8) | bytes[1]);
        sum += word;
        bytes += 2;
        length -= 2;
    }

    if (length == 1)
    {
        sum += (uint16_t)(bytes[0] << 8);
    }

    while (sum >> 16)
    {
        sum = (sum & 0xFFFF) + (sum >> 16);
    }

    return net_htons((uint16_t)~sum);
}

void net_stack_init(const net_packet_handler handler)
{
    memset(&g_stack, 0, sizeof(g_stack));
    memset(&g_config, 0, sizeof(g_config));
    memset(&g_debug_stats, 0, sizeof(g_debug_stats));
    g_stack.handler = handler;
    log_info("Network stack initialized");
}

bool configure_hardware_address(const uint8_t* mac_address)
{
    if (!mac_address)
    {
        return false;
    }

    memcpy(g_config.mac_address, mac_address, 6);
    return true;
}

void net_stack_set_ip_config(const uint32_t ip_address, const uint32_t subnet_mask, const uint32_t gateway)
{
    g_config.ip_address = ip_address;
    g_config.subnet_mask = subnet_mask;
    g_config.gateway = gateway;

    log_info_fmt("Network stack IP configured: %d.%d.%d.%d",
                 (ip_address >> 24) & 0xFF, (ip_address >> 16) & 0xFF,
                 (ip_address >> 8) & 0xFF, ip_address & 0xFF);
}

bool net_stack_send_frame(const uint8_t dest_mac[6], const uint16_t ethertype, const uint8_t* payload, const size_t payload_length)
{
    if (!network_is_present() || payload_length > sizeof(((ethernet_frame_t*)0)->payload))
    {
        return false;
    }

    uint8_t frame[sizeof(ethernet_frame_t)];
    ethernet_frame_t* eth = (ethernet_frame_t*)frame;

    memcpy(eth->dest_mac, dest_mac, 6);
    memcpy(eth->source_mac, g_config.mac_address, 6);
    eth->ethertype = net_htons(ethertype);
    memcpy(eth->payload, payload, payload_length);

    const size_t total_length = 14 + payload_length; // header (dest+src+ethertype) + payload
    return network_send(frame, total_length);
}

bool net_stack_send_arp_request(const uint32_t target_ip)
{
    arp_packet_t arp;
    memset(&arp, 0, sizeof(arp));

    arp.hardware_type = net_htons(ARP_HTYPE_ETHERNET);
    arp.protocol_type = net_htons(ARP_PTYPE_IPV4);
    arp.hardware_size = 6;
    arp.protocol_size = 4;
    arp.opcode = net_htons(ARP_OPCODE_REQUEST);
    memcpy(arp.sender_mac, g_config.mac_address, 6);
    arp.sender_ip = net_htonl(g_config.ip_address);
    memset(arp.target_mac, 0, 6);
    arp.target_ip = net_htonl(target_ip);

    return net_stack_send_frame(BROADCAST_MAC, ETHERTYPE_ARP, (const uint8_t*)&arp, sizeof(arp));
}

static void net_stack_handle_arp(const arp_packet_t* arp)
{
    if (net_ntohs(arp->hardware_type) != ARP_HTYPE_ETHERNET ||
        net_ntohs(arp->protocol_type) != ARP_PTYPE_IPV4)
    {
        return;
    }

    const uint16_t opcode = net_ntohs(arp->opcode);
    const uint32_t target_ip = net_ntohl(arp->target_ip);
    if (opcode == ARP_OPCODE_REQUEST)
    {
        g_debug_stats.arp_requests++;
        g_debug_stats.last_arp_sender_ip = net_ntohl(arp->sender_ip);
        g_debug_stats.last_arp_target_ip = target_ip;
    }

    if (opcode == ARP_OPCODE_REQUEST && g_config.ip_address != 0 && target_ip == g_config.ip_address)
    {
        g_debug_stats.arp_requests_for_us++;
        arp_packet_t reply;
        memset(&reply, 0, sizeof(reply));

        reply.hardware_type = net_htons(ARP_HTYPE_ETHERNET);
        reply.protocol_type = net_htons(ARP_PTYPE_IPV4);
        reply.hardware_size = 6;
        reply.protocol_size = 4;
        reply.opcode = net_htons(ARP_OPCODE_REPLY);
        memcpy(reply.sender_mac, g_config.mac_address, 6);
        reply.sender_ip = net_htonl(g_config.ip_address);
        memcpy(reply.target_mac, arp->sender_mac, 6);
        reply.target_ip = arp->sender_ip;

        if (net_stack_send_frame(arp->sender_mac, ETHERTYPE_ARP, (const uint8_t*)&reply, sizeof(reply)))
        {
            g_debug_stats.arp_replies_queued++;
        }
        else
        {
            g_debug_stats.arp_replies_failed++;
        }
    }
}

static void net_stack_handle_icmp(const ip_v4_header_t* ip, const uint8_t* icmp_data, const size_t icmp_length, const uint8_t sender_mac[6])
{
    if (icmp_length < sizeof(icmp_header_t))
    {
        return;
    }

    const icmp_header_t* header = (const icmp_header_t*)icmp_data;

    if (header->type != ICMP_TYPE_ECHO_REQUEST || g_config.ip_address == 0)
    {
        return;
    }

    // Build reply: same ICMP payload, type flipped to echo reply, checksum recomputed.
    uint8_t reply_buf[sizeof(ip_v4_header_t) + 1500];
    if (icmp_length > sizeof(reply_buf) - sizeof(ip_v4_header_t))
    {
        log_warn("ICMP echo request too large to reply to, dropping");
        return;
    }

    ip_v4_header_t* reply_ip = (ip_v4_header_t*)reply_buf;
    icmp_header_t* reply_icmp = (icmp_header_t*)(reply_buf + sizeof(ip_v4_header_t));

    memcpy(reply_icmp, icmp_data, icmp_length);
    reply_icmp->type = ICMP_TYPE_ECHO_REPLY;
    reply_icmp->checksum = 0;
    reply_icmp->checksum = net_checksum(reply_icmp, icmp_length);

    reply_ip->version_ihl = 0x45; // IPv4, 5 * 4 = 20 byte header, no options
    reply_ip->type_of_service = 0;
    reply_ip->total_length = net_htons((uint16_t)(sizeof(ip_v4_header_t) + icmp_length));
    reply_ip->identification = 0;
    reply_ip->flags_fragment_offset = 0;
    reply_ip->time_to_live = 64;
    reply_ip->protocol = IP_PROTO_ICMP;
    reply_ip->header_checksum = 0;
    reply_ip->source_ip = net_htonl(g_config.ip_address);
    reply_ip->dest_ip = ip->source_ip; // Already network order
    reply_ip->header_checksum = net_checksum(reply_ip, sizeof(ip_v4_header_t));

    net_stack_send_frame(sender_mac, ETHERTYPE_IPV4, reply_buf, sizeof(ip_v4_header_t) + icmp_length);
}

static void net_stack_handle_ipv4(const ip_v4_header_t* ip, const size_t frame_remaining, const uint8_t sender_mac[6])
{
    const uint8_t ihl_words = ip->version_ihl & 0x0F;
    const size_t header_length = (size_t)ihl_words * 4;

    if (ihl_words < 5 || header_length > frame_remaining)
    {
        log_warn("Dropping malformed IPv4 packet (bad IHL)");
        return;
    }

    const size_t total_length = net_ntohs(ip->total_length);
    if (total_length < header_length || total_length > frame_remaining)
    {
        log_warn("Dropping malformed IPv4 packet (bad total length)");
        return;
    }

    const uint8_t* payload = (const uint8_t*)ip + header_length;
    const size_t payload_length = total_length - header_length;

    switch (ip->protocol)
    {
        case IP_PROTO_ICMP:
            net_stack_handle_icmp(ip, payload, payload_length, sender_mac);
            break;
        default:
        {
            if (g_stack.handler)
            {
                const struct net_packet packet = { .data = (uint8_t*)ip, .length = total_length };
                g_stack.handler(&packet);
            }
            break;
        }
    }
}

void net_stack_handle_frame(const uint8_t* data, const size_t length)
{
    if (!data || length < 14)
    {
        return;
    }

    g_debug_stats.frames_received++;
    const ethernet_frame_t* eth = (const ethernet_frame_t*)data;
    const uint16_t ethertype = net_ntohs(eth->ethertype);
    const size_t payload_length = length - 14;

    switch (ethertype)
    {
        case ETHERTYPE_ARP:
        {
            g_debug_stats.arp_frames++;
            if (payload_length >= sizeof(arp_packet_t))
            {
                net_stack_handle_arp((const arp_packet_t*)eth->payload);
            }
            break;
        }
        case ETHERTYPE_IPV4:
        {
            if (payload_length >= sizeof(ip_v4_header_t))
            {
                net_stack_handle_ipv4((const ip_v4_header_t*)eth->payload, payload_length, eth->source_mac);
            }
            break;
        }
        default:
        {
            // Unknown ethertype: pass the raw frame up if someone registered a catch-all handler.
            if (g_stack.handler)
            {
                const struct net_packet packet = { .data = (uint8_t*)data, .length = length };
                g_stack.handler(&packet);
            }
            break;
        }
    }
}
```


-------------------------------

Updated on 2026-12-06 at 13:40:46 +0000
