---
title: e1000_device_t
summary: Driver-level state for a detected e1000 NIC. 

---

# e1000_device_t



Driver-level state for a detected e1000 NIC. 


`#include <network.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| volatile uint8_t * | **[mmio_base](Classes/structe1000__device__t#variable-mmio-base)**  |
| uint32_t | **[mmio_phys](Classes/structe1000__device__t#variable-mmio-phys)**  |
| uint32_t | **[mmio_size](Classes/structe1000__device__t#variable-mmio-size)**  |
| uint8_t | **[irq_line](Classes/structe1000__device__t#variable-irq-line)**  |
| uint8_t[6] | **[mac_address](Classes/structe1000__device__t#variable-mac-address)**  |
| [e1000_rx_desc_t](Classes/structe1000__rx__desc__t) * | **[rx_ring](Classes/structe1000__device__t#variable-rx-ring)**  |
| uint32_t | **[rx_ring_phys](Classes/structe1000__device__t#variable-rx-ring-phys)**  |
| uint8_t *[E1000_RX_DESC_COUNT] | **[rx_buffer_virt](Classes/structe1000__device__t#variable-rx-buffer-virt)**  |
| uint32_t[E1000_RX_DESC_COUNT] | **[rx_buffer_phys](Classes/structe1000__device__t#variable-rx-buffer-phys)**  |
| uint32_t | **[rx_cur](Classes/structe1000__device__t#variable-rx-cur)**  |
| [e1000_tx_desc_t](Classes/structe1000__tx__desc__t) * | **[tx_ring](Classes/structe1000__device__t#variable-tx-ring)**  |
| uint32_t | **[tx_ring_phys](Classes/structe1000__device__t#variable-tx-ring-phys)**  |
| uint8_t *[E1000_TX_DESC_COUNT] | **[tx_buffer_virt](Classes/structe1000__device__t#variable-tx-buffer-virt)**  |
| uint32_t[E1000_TX_DESC_COUNT] | **[tx_buffer_phys](Classes/structe1000__device__t#variable-tx-buffer-phys)**  |
| uint32_t | **[tx_tail](Classes/structe1000__device__t#variable-tx-tail)**  |
| bool | **[present](Classes/structe1000__device__t#variable-present)**  |

## Public Attributes Documentation

### variable mmio_base

```cpp
volatile uint8_t * mmio_base;
```


### variable mmio_phys

```cpp
uint32_t mmio_phys;
```


### variable mmio_size

```cpp
uint32_t mmio_size;
```


### variable irq_line

```cpp
uint8_t irq_line;
```


### variable mac_address

```cpp
uint8_t[6] mac_address;
```


### variable rx_ring

```cpp
e1000_rx_desc_t * rx_ring;
```


### variable rx_ring_phys

```cpp
uint32_t rx_ring_phys;
```


### variable rx_buffer_virt

```cpp
uint8_t *[E1000_RX_DESC_COUNT] rx_buffer_virt;
```


### variable rx_buffer_phys

```cpp
uint32_t[E1000_RX_DESC_COUNT] rx_buffer_phys;
```


### variable rx_cur

```cpp
uint32_t rx_cur;
```


### variable tx_ring

```cpp
e1000_tx_desc_t * tx_ring;
```


### variable tx_ring_phys

```cpp
uint32_t tx_ring_phys;
```


### variable tx_buffer_virt

```cpp
uint8_t *[E1000_TX_DESC_COUNT] tx_buffer_virt;
```


### variable tx_buffer_phys

```cpp
uint32_t[E1000_TX_DESC_COUNT] tx_buffer_phys;
```


### variable tx_tail

```cpp
uint32_t tx_tail;
```


### variable present

```cpp
bool present;
```


-------------------------------

Updated on 2026-12-06 at 13:40:46 +0000