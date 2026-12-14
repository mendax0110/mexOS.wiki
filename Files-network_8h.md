---
title: kernel/drivers/network/network.h

---

# kernel/drivers/network/network.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[e1000_rx_desc_t](Classes/structe1000__rx__desc__t)** <br>E1000 hardware receive descriptor layout.  |
| struct | **[e1000_tx_desc_t](Classes/structe1000__tx__desc__t)** <br>E1000 hardware transmit descriptor layout.  |
| struct | **[e1000_device_t](Classes/structe1000__device__t)** <br>Driver-level state for a detected e1000 NIC.  |
| struct | **[network_debug_status_t](Classes/structnetwork__debug__status__t)**  |
| struct | **[network_traffic_internal_t](Classes/structnetwork__traffic__internal__t)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[network_init](Files/network_8h#function-network-init)**(void )<br>Detect an e1000-family NIC on the PCI bus and bring it online. Maps its MMIO BAR, resets the chip, sets up RX/TX descriptor rings backed by physically-contiguous pages, unmasks interrupts, and registers the IRQ handler.  |
| bool | **[network_get_mac_address](Files/network_8h#function-network-get-mac-address)**(uint8_t * out_mac)<br>Get the MAC address of the initialized NIC.  |
| bool | **[network_send](Files/network_8h#function-network-send)**(const uint8_t * data, size_t length)<br>Transmit a raw ethernet frame.  |
| void | **[network_poll](Files/network_8h#function-network-poll)**(void )<br>Poll NICs that do not currently use an interrupt-driven receive path.  |
| bool | **[network_is_present](Files/network_8h#function-network-is-present)**(void )<br>Check if a NIC is present and initialized.  |
| bool | **[network_get_debug_status](Files/network_8h#function-network-get-debug-status)**([network_debug_status_t](Classes/structnetwork__debug__status__t) * out_status)<br>Retrieve Yukon-II polling and ring counters for network diagnostics.  |
| void | **[network_get_traffic_stats](Files/network_8h#function-network-get-traffic-stats)**([network_traffic_internal_t](Classes/structnetwork__traffic__internal__t) * out_traffic)<br>Retrieve network traffic statistics.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[E1000_VENDOR_INTEL](Files/network_8h#define-e1000-vendor-intel)** <br>Known Intel e1000-family PCI vendor/device IDs. Covers QEMU's default `-net nic,model=e1000` (82540EM, 0x100E) and the common 8254x/8257x desktop and server NICs. If your hardware isn't in this list, add its device ID here (`lspci -nn | grep Eth` on the target machine).  |
|  | **[E1000_KNOWN_DEVICE_IDS](Files/network_8h#define-e1000-known-device-ids)**  |
|  | **[E1000_REG_CTRL](Files/network_8h#define-e1000-reg-ctrl)** <br>E1000 register offsets (byte offsets from the MMIO base).  |
|  | **[E1000_REG_STATUS](Files/network_8h#define-e1000-reg-status)**  |
|  | **[E1000_REG_EECD](Files/network_8h#define-e1000-reg-eecd)**  |
|  | **[E1000_REG_EERD](Files/network_8h#define-e1000-reg-eerd)**  |
|  | **[E1000_REG_ICR](Files/network_8h#define-e1000-reg-icr)**  |
|  | **[E1000_REG_ITR](Files/network_8h#define-e1000-reg-itr)**  |
|  | **[E1000_REG_ICS](Files/network_8h#define-e1000-reg-ics)**  |
|  | **[E1000_REG_IMS](Files/network_8h#define-e1000-reg-ims)**  |
|  | **[E1000_REG_IMC](Files/network_8h#define-e1000-reg-imc)**  |
|  | **[E1000_REG_RCTL](Files/network_8h#define-e1000-reg-rctl)**  |
|  | **[E1000_REG_TCTL](Files/network_8h#define-e1000-reg-tctl)**  |
|  | **[E1000_REG_TIPG](Files/network_8h#define-e1000-reg-tipg)**  |
|  | **[E1000_REG_RDBAL](Files/network_8h#define-e1000-reg-rdbal)**  |
|  | **[E1000_REG_RDBAH](Files/network_8h#define-e1000-reg-rdbah)**  |
|  | **[E1000_REG_RDLEN](Files/network_8h#define-e1000-reg-rdlen)**  |
|  | **[E1000_REG_RDH](Files/network_8h#define-e1000-reg-rdh)**  |
|  | **[E1000_REG_RDT](Files/network_8h#define-e1000-reg-rdt)**  |
|  | **[E1000_REG_TDBAL](Files/network_8h#define-e1000-reg-tdbal)**  |
|  | **[E1000_REG_TDBAH](Files/network_8h#define-e1000-reg-tdbah)**  |
|  | **[E1000_REG_TDLEN](Files/network_8h#define-e1000-reg-tdlen)**  |
|  | **[E1000_REG_TDH](Files/network_8h#define-e1000-reg-tdh)**  |
|  | **[E1000_REG_TDT](Files/network_8h#define-e1000-reg-tdt)**  |
|  | **[E1000_REG_RAL0](Files/network_8h#define-e1000-reg-ral0)**  |
|  | **[E1000_REG_RAH0](Files/network_8h#define-e1000-reg-rah0)**  |
|  | **[E1000_REG_MTA](Files/network_8h#define-e1000-reg-mta)**  |
|  | **[E1000_REG_GPRC](Files/network_8h#define-e1000-reg-gprc)**  |
|  | **[E1000_REG_GPTC](Files/network_8h#define-e1000-reg-gptc)**  |
|  | **[E1000_CTRL_SLU](Files/network_8h#define-e1000-ctrl-slu)** <br>CTRL register bits.  |
|  | **[E1000_CTRL_ASDE](Files/network_8h#define-e1000-ctrl-asde)**  |
|  | **[E1000_CTRL_RST](Files/network_8h#define-e1000-ctrl-rst)**  |
|  | **[E1000_EECD_PRES](Files/network_8h#define-e1000-eecd-pres)** <br>EECD register bits.  |
|  | **[E1000_EERD_START](Files/network_8h#define-e1000-eerd-start)** <br>EERD register layout.  |
|  | **[E1000_EERD_DONE](Files/network_8h#define-e1000-eerd-done)**  |
|  | **[E1000_EERD_ADDR_SHIFT](Files/network_8h#define-e1000-eerd-addr-shift)**  |
|  | **[E1000_EERD_DATA_SHIFT](Files/network_8h#define-e1000-eerd-data-shift)**  |
|  | **[E1000_RCTL_EN](Files/network_8h#define-e1000-rctl-en)** <br>RCTL register bits.  |
|  | **[E1000_RCTL_SBP](Files/network_8h#define-e1000-rctl-sbp)**  |
|  | **[E1000_RCTL_UPE](Files/network_8h#define-e1000-rctl-upe)**  |
|  | **[E1000_RCTL_MPE](Files/network_8h#define-e1000-rctl-mpe)**  |
|  | **[E1000_RCTL_BAM](Files/network_8h#define-e1000-rctl-bam)**  |
|  | **[E1000_RCTL_BSIZE_2048](Files/network_8h#define-e1000-rctl-bsize-2048)**  |
|  | **[E1000_RCTL_SECRC](Files/network_8h#define-e1000-rctl-secrc)**  |
|  | **[E1000_RCTL_DEFAULT](Files/network_8h#define-e1000-rctl-default)**  |
|  | **[E1000_TCTL_EN](Files/network_8h#define-e1000-tctl-en)** <br>TCTL register bits.  |
|  | **[E1000_TCTL_PSP](Files/network_8h#define-e1000-tctl-psp)**  |
|  | **[E1000_TCTL_CT_SHIFT](Files/network_8h#define-e1000-tctl-ct-shift)**  |
|  | **[E1000_TCTL_COLD_SHIFT](Files/network_8h#define-e1000-tctl-cold-shift)**  |
|  | **[E1000_TCTL_DEFAULT](Files/network_8h#define-e1000-tctl-default)**  |
|  | **[E1000_TIPG_DEFAULT](Files/network_8h#define-e1000-tipg-default)** <br>Standard full-duplex inter-packet gap timings.  |
|  | **[E1000_INT_TXDW](Files/network_8h#define-e1000-int-txdw)** <br>Interrupt cause/mask bits we care about.  |
|  | **[E1000_INT_LSC](Files/network_8h#define-e1000-int-lsc)**  |
|  | **[E1000_INT_RXO](Files/network_8h#define-e1000-int-rxo)**  |
|  | **[E1000_INT_RXT0](Files/network_8h#define-e1000-int-rxt0)**  |
|  | **[E1000_IMS_ENABLE](Files/network_8h#define-e1000-ims-enable)**  |
|  | **[E1000_RXD_STATUS_DD](Files/network_8h#define-e1000-rxd-status-dd)** <br>RX descriptor status byte bits.  |
|  | **[E1000_RXD_STATUS_EOP](Files/network_8h#define-e1000-rxd-status-eop)**  |
|  | **[E1000_TXD_CMD_EOP](Files/network_8h#define-e1000-txd-cmd-eop)** <br>TX descriptor command byte bits.  |
|  | **[E1000_TXD_CMD_IFCS](Files/network_8h#define-e1000-txd-cmd-ifcs)**  |
|  | **[E1000_TXD_CMD_RS](Files/network_8h#define-e1000-txd-cmd-rs)**  |
|  | **[E1000_TXD_STATUS_DD](Files/network_8h#define-e1000-txd-status-dd)** <br>TX descriptor status byte bits.  |
|  | **[E1000_RX_DESC_COUNT](Files/network_8h#define-e1000-rx-desc-count)** <br>Ring sizes 32 * 16 bytes = 512 bytes per ring.  |
|  | **[E1000_TX_DESC_COUNT](Files/network_8h#define-e1000-tx-desc-count)**  |
|  | **[E1000_BUFFER_SIZE](Files/network_8h#define-e1000-buffer-size)**  |


## Functions Documentation

### function network_init

```cpp
bool network_init(
    void 
)
```

Detect an e1000-family NIC on the PCI bus and bring it online. Maps its MMIO BAR, resets the chip, sets up RX/TX descriptor rings backed by physically-contiguous pages, unmasks interrupts, and registers the IRQ handler. 

**Return**: true if a device was found and initialized, false otherwise 

### function network_get_mac_address

```cpp
bool network_get_mac_address(
    uint8_t * out_mac
)
```

Get the MAC address of the initialized NIC. 

**Parameters**: 

  * **out_mac** Buffer of at least 6 bytes to receive the MAC address 


**Return**: true if a NIC is present and the address was written 

### function network_send

```cpp
bool network_send(
    const uint8_t * data,
    size_t length
)
```

Transmit a raw ethernet frame. 

**Parameters**: 

  * **data** Pointer to frame data (dest MAC .. payload), no trailing CRC (hardware appends it) 
  * **length** Frame length in bytes (must be <= E1000_BUFFER_SIZE) 


**Return**: true if the frame was handed off to a TX descriptor 

### function network_poll

```cpp
void network_poll(
    void 
)
```

Poll NICs that do not currently use an interrupt-driven receive path. 

### function network_is_present

```cpp
bool network_is_present(
    void 
)
```

Check if a NIC is present and initialized. 

**Return**: true if a NIC is present, false otherwise 

### function network_get_debug_status

```cpp
bool network_get_debug_status(
    network_debug_status_t * out_status
)
```

Retrieve Yukon-II polling and ring counters for network diagnostics. 

**Parameters**: 

  * **out_status** Pointer to a [network_debug_status_t](Classes/structnetwork__debug__status__t) struct to receive the counters 


**Return**: true if a Yukon-II NIC is present and the status was written, false otherwise 

### function network_get_traffic_stats

```cpp
void network_get_traffic_stats(
    network_traffic_internal_t * out_traffic
)
```

Retrieve network traffic statistics. 

**Parameters**: 

  * **out_traffic** Pointer to a [network_traffic_internal_t](Classes/structnetwork__traffic__internal__t) struct to receive the statistics 




## Macros Documentation

### define E1000_VENDOR_INTEL

```cpp
#define E1000_VENDOR_INTEL 0x8086
```

Known Intel e1000-family PCI vendor/device IDs. Covers QEMU's default `-net nic,model=e1000` (82540EM, 0x100E) and the common 8254x/8257x desktop and server NICs. If your hardware isn't in this list, add its device ID here (`lspci -nn | grep Eth` on the target machine). 

### define E1000_KNOWN_DEVICE_IDS

```cpp
#define E1000_KNOWN_DEVICE_IDS     0x1000, 0x1001, 0x1004, 0x1008, 0x1009, 0x100C, 0x100D, 0x100E, 0x100F, 0x1010,             \
    0x1011, 0x1012, 0x1013, 0x1015, 0x1016, 0x1017, 0x1018, 0x1019, 0x101A, 0x101D,             \
    0x101E, 0x1026, 0x1027, 0x1028, 0x105E, 0x105F, 0x1060, 0x1075, 0x1076, 0x1077,             \
    0x1078, 0x1079, 0x107A, 0x107B, 0x107C, 0x107D, 0x107E, 0x107F, 0x1096, 0x1098,             \
    0x1099, 0x109A, 0x10B5, 0x10B9, 0x10D3, 0x10F5, 0x2E6E
```


### define E1000_REG_CTRL

```cpp
#define E1000_REG_CTRL 0x0000
```

E1000 register offsets (byte offsets from the MMIO base). 

### define E1000_REG_STATUS

```cpp
#define E1000_REG_STATUS 0x0008
```


### define E1000_REG_EECD

```cpp
#define E1000_REG_EECD 0x0010
```


### define E1000_REG_EERD

```cpp
#define E1000_REG_EERD 0x0014
```


### define E1000_REG_ICR

```cpp
#define E1000_REG_ICR 0x00C0
```


### define E1000_REG_ITR

```cpp
#define E1000_REG_ITR 0x00C4
```


### define E1000_REG_ICS

```cpp
#define E1000_REG_ICS 0x00C8
```


### define E1000_REG_IMS

```cpp
#define E1000_REG_IMS 0x00D0
```


### define E1000_REG_IMC

```cpp
#define E1000_REG_IMC 0x00D8
```


### define E1000_REG_RCTL

```cpp
#define E1000_REG_RCTL 0x0100
```


### define E1000_REG_TCTL

```cpp
#define E1000_REG_TCTL 0x0400
```


### define E1000_REG_TIPG

```cpp
#define E1000_REG_TIPG 0x0410
```


### define E1000_REG_RDBAL

```cpp
#define E1000_REG_RDBAL 0x2800
```


### define E1000_REG_RDBAH

```cpp
#define E1000_REG_RDBAH 0x2804
```


### define E1000_REG_RDLEN

```cpp
#define E1000_REG_RDLEN 0x2808
```


### define E1000_REG_RDH

```cpp
#define E1000_REG_RDH 0x2810
```


### define E1000_REG_RDT

```cpp
#define E1000_REG_RDT 0x2818
```


### define E1000_REG_TDBAL

```cpp
#define E1000_REG_TDBAL 0x3800
```


### define E1000_REG_TDBAH

```cpp
#define E1000_REG_TDBAH 0x3804
```


### define E1000_REG_TDLEN

```cpp
#define E1000_REG_TDLEN 0x3808
```


### define E1000_REG_TDH

```cpp
#define E1000_REG_TDH 0x3810
```


### define E1000_REG_TDT

```cpp
#define E1000_REG_TDT 0x3818
```


### define E1000_REG_RAL0

```cpp
#define E1000_REG_RAL0 0x5400
```


### define E1000_REG_RAH0

```cpp
#define E1000_REG_RAH0 0x5404
```


### define E1000_REG_MTA

```cpp
#define E1000_REG_MTA 0x5200
```


### define E1000_REG_GPRC

```cpp
#define E1000_REG_GPRC 0x04074
```


### define E1000_REG_GPTC

```cpp
#define E1000_REG_GPTC 0x04080
```


### define E1000_CTRL_SLU

```cpp
#define E1000_CTRL_SLU (1u << 6)
```

CTRL register bits. 

### define E1000_CTRL_ASDE

```cpp
#define E1000_CTRL_ASDE (1u << 5)
```


### define E1000_CTRL_RST

```cpp
#define E1000_CTRL_RST (1u << 26)
```


### define E1000_EECD_PRES

```cpp
#define E1000_EECD_PRES (1u << 8)
```

EECD register bits. 

### define E1000_EERD_START

```cpp
#define E1000_EERD_START (1u << 0)
```

EERD register layout. 

### define E1000_EERD_DONE

```cpp
#define E1000_EERD_DONE (1u << 4)
```


### define E1000_EERD_ADDR_SHIFT

```cpp
#define E1000_EERD_ADDR_SHIFT 8
```


### define E1000_EERD_DATA_SHIFT

```cpp
#define E1000_EERD_DATA_SHIFT 16
```


### define E1000_RCTL_EN

```cpp
#define E1000_RCTL_EN (1u << 1)
```

RCTL register bits. 

### define E1000_RCTL_SBP

```cpp
#define E1000_RCTL_SBP (1u << 2)
```


### define E1000_RCTL_UPE

```cpp
#define E1000_RCTL_UPE (1u << 3)
```


### define E1000_RCTL_MPE

```cpp
#define E1000_RCTL_MPE (1u << 4)
```


### define E1000_RCTL_BAM

```cpp
#define E1000_RCTL_BAM (1u << 15)
```


### define E1000_RCTL_BSIZE_2048

```cpp
#define E1000_RCTL_BSIZE_2048 (0u << 16)
```


### define E1000_RCTL_SECRC

```cpp
#define E1000_RCTL_SECRC (1u << 26)
```


### define E1000_RCTL_DEFAULT

```cpp
#define E1000_RCTL_DEFAULT (E1000_RCTL_EN | E1000_RCTL_SBP | E1000_RCTL_BAM | E1000_RCTL_BSIZE_2048 | E1000_RCTL_SECRC)
```


### define E1000_TCTL_EN

```cpp
#define E1000_TCTL_EN (1u << 1)
```

TCTL register bits. 

### define E1000_TCTL_PSP

```cpp
#define E1000_TCTL_PSP (1u << 3)
```


### define E1000_TCTL_CT_SHIFT

```cpp
#define E1000_TCTL_CT_SHIFT 4
```


### define E1000_TCTL_COLD_SHIFT

```cpp
#define E1000_TCTL_COLD_SHIFT 12
```


### define E1000_TCTL_DEFAULT

```cpp
#define E1000_TCTL_DEFAULT (E1000_TCTL_EN | E1000_TCTL_PSP | (0x0F << E1000_TCTL_CT_SHIFT) | (0x40 << E1000_TCTL_COLD_SHIFT))
```


### define E1000_TIPG_DEFAULT

```cpp
#define E1000_TIPG_DEFAULT 0x0060200A
```

Standard full-duplex inter-packet gap timings. 

### define E1000_INT_TXDW

```cpp
#define E1000_INT_TXDW (1u << 0)
```

Interrupt cause/mask bits we care about. 

### define E1000_INT_LSC

```cpp
#define E1000_INT_LSC (1u << 2)
```


### define E1000_INT_RXO

```cpp
#define E1000_INT_RXO (1u << 6)
```


### define E1000_INT_RXT0

```cpp
#define E1000_INT_RXT0 (1u << 7)
```


### define E1000_IMS_ENABLE

```cpp
#define E1000_IMS_ENABLE (E1000_INT_TXDW | E1000_INT_LSC | E1000_INT_RXO | E1000_INT_RXT0)
```


### define E1000_RXD_STATUS_DD

```cpp
#define E1000_RXD_STATUS_DD (1u << 0)
```

RX descriptor status byte bits. 

### define E1000_RXD_STATUS_EOP

```cpp
#define E1000_RXD_STATUS_EOP (1u << 1)
```


### define E1000_TXD_CMD_EOP

```cpp
#define E1000_TXD_CMD_EOP (1u << 0)
```

TX descriptor command byte bits. 

### define E1000_TXD_CMD_IFCS

```cpp
#define E1000_TXD_CMD_IFCS (1u << 1)
```


### define E1000_TXD_CMD_RS

```cpp
#define E1000_TXD_CMD_RS (1u << 3)
```


### define E1000_TXD_STATUS_DD

```cpp
#define E1000_TXD_STATUS_DD (1u << 0)
```

TX descriptor status byte bits. 

### define E1000_RX_DESC_COUNT

```cpp
#define E1000_RX_DESC_COUNT 32
```

Ring sizes 32 * 16 bytes = 512 bytes per ring. 

### define E1000_TX_DESC_COUNT

```cpp
#define E1000_TX_DESC_COUNT 8
```


### define E1000_BUFFER_SIZE

```cpp
#define E1000_BUFFER_SIZE 2048
```


## Source code

```cpp
#ifndef KERNEL_NETWORK_H
#define KERNEL_NETWORK_H

#include "../../../shared/types.h"
#include "net_stack.h"

#define E1000_VENDOR_INTEL 0x8086

#define E1000_KNOWN_DEVICE_IDS                                                                  \
    0x1000, 0x1001, 0x1004, 0x1008, 0x1009, 0x100C, 0x100D, 0x100E, 0x100F, 0x1010,             \
    0x1011, 0x1012, 0x1013, 0x1015, 0x1016, 0x1017, 0x1018, 0x1019, 0x101A, 0x101D,             \
    0x101E, 0x1026, 0x1027, 0x1028, 0x105E, 0x105F, 0x1060, 0x1075, 0x1076, 0x1077,             \
    0x1078, 0x1079, 0x107A, 0x107B, 0x107C, 0x107D, 0x107E, 0x107F, 0x1096, 0x1098,             \
    0x1099, 0x109A, 0x10B5, 0x10B9, 0x10D3, 0x10F5, 0x2E6E

#define E1000_REG_CTRL 0x0000
#define E1000_REG_STATUS 0x0008
#define E1000_REG_EECD 0x0010
#define E1000_REG_EERD 0x0014
#define E1000_REG_ICR 0x00C0
#define E1000_REG_ITR 0x00C4
#define E1000_REG_ICS 0x00C8
#define E1000_REG_IMS 0x00D0
#define E1000_REG_IMC 0x00D8
#define E1000_REG_RCTL 0x0100
#define E1000_REG_TCTL 0x0400
#define E1000_REG_TIPG 0x0410
#define E1000_REG_RDBAL 0x2800
#define E1000_REG_RDBAH 0x2804
#define E1000_REG_RDLEN 0x2808
#define E1000_REG_RDH 0x2810
#define E1000_REG_RDT 0x2818
#define E1000_REG_TDBAL 0x3800
#define E1000_REG_TDBAH 0x3804
#define E1000_REG_TDLEN 0x3808
#define E1000_REG_TDH 0x3810
#define E1000_REG_TDT 0x3818
#define E1000_REG_RAL0 0x5400
#define E1000_REG_RAH0 0x5404
#define E1000_REG_MTA  0x5200
#define E1000_REG_GPRC 0x04074
#define E1000_REG_GPTC 0x04080

#define E1000_CTRL_SLU (1u << 6)
#define E1000_CTRL_ASDE (1u << 5)
#define E1000_CTRL_RST (1u << 26)

#define E1000_EECD_PRES (1u << 8)

#define E1000_EERD_START (1u << 0)
#define E1000_EERD_DONE (1u << 4)
#define E1000_EERD_ADDR_SHIFT 8
#define E1000_EERD_DATA_SHIFT 16

#define E1000_RCTL_EN (1u << 1)
#define E1000_RCTL_SBP (1u << 2)
#define E1000_RCTL_UPE (1u << 3)
#define E1000_RCTL_MPE (1u << 4)
#define E1000_RCTL_BAM (1u << 15)
#define E1000_RCTL_BSIZE_2048 (0u << 16)
#define E1000_RCTL_SECRC (1u << 26)
#define E1000_RCTL_DEFAULT (E1000_RCTL_EN | E1000_RCTL_SBP | E1000_RCTL_BAM | E1000_RCTL_BSIZE_2048 | E1000_RCTL_SECRC)

#define E1000_TCTL_EN (1u << 1)
#define E1000_TCTL_PSP (1u << 3)
#define E1000_TCTL_CT_SHIFT 4
#define E1000_TCTL_COLD_SHIFT 12
#define E1000_TCTL_DEFAULT (E1000_TCTL_EN | E1000_TCTL_PSP | (0x0F << E1000_TCTL_CT_SHIFT) | (0x40 << E1000_TCTL_COLD_SHIFT))

#define E1000_TIPG_DEFAULT 0x0060200A

#define E1000_INT_TXDW (1u << 0)
#define E1000_INT_LSC (1u << 2)
#define E1000_INT_RXO (1u << 6)
#define E1000_INT_RXT0 (1u << 7)
#define E1000_IMS_ENABLE (E1000_INT_TXDW | E1000_INT_LSC | E1000_INT_RXO | E1000_INT_RXT0)

#define E1000_RXD_STATUS_DD (1u << 0)
#define E1000_RXD_STATUS_EOP (1u << 1)

#define E1000_TXD_CMD_EOP (1u << 0)
#define E1000_TXD_CMD_IFCS (1u << 1)
#define E1000_TXD_CMD_RS  (1u << 3)

#define E1000_TXD_STATUS_DD (1u << 0)

#define E1000_RX_DESC_COUNT 32
#define E1000_TX_DESC_COUNT 8
#define E1000_BUFFER_SIZE 2048

typedef struct e1000_rx_desc
{
    uint64_t addr;
    uint16_t length;
    uint16_t checksum;
    uint8_t status;
    uint8_t errors;
    uint16_t special;
} PACKED e1000_rx_desc_t;

typedef struct e1000_tx_desc
{
    uint64_t addr;
    uint16_t length;
    uint8_t cso;
    uint8_t cmd;
    uint8_t status;
    uint8_t css;
    uint16_t special;
} PACKED e1000_tx_desc_t;

typedef struct e1000_device
{
    volatile uint8_t* mmio_base;
    uint32_t mmio_phys;
    uint32_t mmio_size;
    uint8_t irq_line;
    uint8_t mac_address[6];

    e1000_rx_desc_t* rx_ring;
    uint32_t rx_ring_phys;
    uint8_t* rx_buffer_virt[E1000_RX_DESC_COUNT];
    uint32_t rx_buffer_phys[E1000_RX_DESC_COUNT];
    uint32_t rx_cur;

    e1000_tx_desc_t* tx_ring;
    uint32_t tx_ring_phys;
    uint8_t* tx_buffer_virt[E1000_TX_DESC_COUNT];
    uint32_t tx_buffer_phys[E1000_TX_DESC_COUNT];
    uint32_t tx_tail;

    bool present;
} e1000_device_t;

typedef struct network_debug_status
{
    uint32_t poll_count;
    uint32_t status_count;
    uint32_t rx_status_count;
    uint32_t rx_valid_count;
    uint32_t rx_bad_length_count;
    uint32_t tx_submit_count;
    uint32_t tx_complete_count;
    uint32_t last_status;
    uint32_t mac_rx_unicast_count;
    uint32_t mac_rx_broadcast_count;
    uint32_t mac_rx_fifo_overflow_count;
    uint32_t rx_queue_csr;
    uint16_t phy_status;
    uint16_t phy_smi_control;
    uint16_t status_put_index;
    uint16_t status_pending_opcode;
    uint16_t rx_get_index;
    uint16_t rx_put_index;
    uint16_t last_status_length;
    uint16_t last_status_opcode;
    uint16_t status_consumer;
    uint16_t rx_producer;
    uint16_t gmac_control;
} network_debug_status_t;

typedef struct network_traffic_internal
{
    uint64_t rx_bytes;
    uint64_t tx_bytes;
    uint64_t rx_packets;
    uint64_t tx_packets;
} network_traffic_internal_t;

bool network_init(void);

bool network_get_mac_address(uint8_t* out_mac);

bool network_send(const uint8_t* data, size_t length);

void network_poll(void);

bool network_is_present(void);

bool network_get_debug_status(network_debug_status_t* out_status);

void network_get_traffic_stats(network_traffic_internal_t* out_traffic);

#endif // KERNEL_NETWORK_H
```


-------------------------------

Updated on 2026-12-14 at 19:32:30 +0000
