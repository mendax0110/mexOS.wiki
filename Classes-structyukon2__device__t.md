---
title: yukon2_device_t
summary: Yukon-II device structure for tracking state and resources. 

---

# yukon2_device_t



Yukon-II device structure for tracking state and resources. 


`#include <yukon2.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| volatile uint8_t * | **[mmio](Classes/structyukon2__device__t#variable-mmio)**  |
| uint8_t | **[irq_line](Classes/structyukon2__device__t#variable-irq-line)**  |
| uint8_t[6] | **[mac](Classes/structyukon2__device__t#variable-mac)**  |
| [yukon_le_t](Classes/structyukon__le__t) * | **[rx_ring](Classes/structyukon2__device__t#variable-rx-ring)**  |
| uint32_t | **[rx_ring_phys](Classes/structyukon2__device__t#variable-rx-ring-phys)**  |
| uint8_t *[YUKON_RX_COUNT] | **[rx_buffers](Classes/structyukon2__device__t#variable-rx-buffers)**  |
| uint32_t[YUKON_RX_COUNT] | **[rx_buffer_phys](Classes/structyukon2__device__t#variable-rx-buffer-phys)**  |
| [yukon_le_t](Classes/structyukon__le__t) * | **[tx_ring](Classes/structyukon2__device__t#variable-tx-ring)**  |
| uint32_t | **[tx_ring_phys](Classes/structyukon2__device__t#variable-tx-ring-phys)**  |
| uint8_t *[YUKON_TX_COUNT] | **[tx_buffers](Classes/structyukon2__device__t#variable-tx-buffers)**  |
| uint32_t[YUKON_TX_COUNT] | **[tx_buffer_phys](Classes/structyukon2__device__t#variable-tx-buffer-phys)**  |
| [yukon_status_le_t](Classes/structyukon__status__le__t) * | **[status_ring](Classes/structyukon2__device__t#variable-status-ring)**  |
| uint32_t | **[status_ring_phys](Classes/structyukon2__device__t#variable-status-ring-phys)**  |
| uint16_t | **[rx_consumer](Classes/structyukon2__device__t#variable-rx-consumer)**  |
| uint16_t | **[rx_producer](Classes/structyukon2__device__t#variable-rx-producer)**  |
| uint16_t | **[tx_consumer](Classes/structyukon2__device__t#variable-tx-consumer)**  |
| uint16_t | **[tx_producer](Classes/structyukon2__device__t#variable-tx-producer)**  |
| uint16_t | **[status_consumer](Classes/structyukon2__device__t#variable-status-consumer)**  |
| [network_debug_status_t](Classes/structnetwork__debug__status__t) | **[debug](Classes/structyukon2__device__t#variable-debug)**  |
| bool | **[present](Classes/structyukon2__device__t#variable-present)**  |

## Public Attributes Documentation

### variable mmio

```cpp
volatile uint8_t * mmio;
```


### variable irq_line

```cpp
uint8_t irq_line;
```


### variable mac

```cpp
uint8_t[6] mac;
```


### variable rx_ring

```cpp
yukon_le_t * rx_ring;
```


### variable rx_ring_phys

```cpp
uint32_t rx_ring_phys;
```


### variable rx_buffers

```cpp
uint8_t *[YUKON_RX_COUNT] rx_buffers;
```


### variable rx_buffer_phys

```cpp
uint32_t[YUKON_RX_COUNT] rx_buffer_phys;
```


### variable tx_ring

```cpp
yukon_le_t * tx_ring;
```


### variable tx_ring_phys

```cpp
uint32_t tx_ring_phys;
```


### variable tx_buffers

```cpp
uint8_t *[YUKON_TX_COUNT] tx_buffers;
```


### variable tx_buffer_phys

```cpp
uint32_t[YUKON_TX_COUNT] tx_buffer_phys;
```


### variable status_ring

```cpp
yukon_status_le_t * status_ring;
```


### variable status_ring_phys

```cpp
uint32_t status_ring_phys;
```


### variable rx_consumer

```cpp
uint16_t rx_consumer;
```


### variable rx_producer

```cpp
uint16_t rx_producer;
```


### variable tx_consumer

```cpp
uint16_t tx_consumer;
```


### variable tx_producer

```cpp
uint16_t tx_producer;
```


### variable status_consumer

```cpp
uint16_t status_consumer;
```


### variable debug

```cpp
network_debug_status_t debug;
```


### variable present

```cpp
bool present;
```


-------------------------------

Updated on 2026-12-06 at 13:26:10 +0000