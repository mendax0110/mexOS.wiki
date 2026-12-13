---
title: pci_device
summary: PCI device structure. 

---

# pci_device



PCI device structure. 


`#include <pci.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[bus](Classes/structpci__device#variable-bus)**  |
| uint8_t | **[device](Classes/structpci__device#variable-device)**  |
| uint8_t | **[function](Classes/structpci__device#variable-function)**  |
| uint16_t | **[vendor_id](Classes/structpci__device#variable-vendor-id)**  |
| uint16_t | **[device_id](Classes/structpci__device#variable-device-id)**  |
| uint8_t | **[class_code](Classes/structpci__device#variable-class-code)**  |
| uint8_t | **[subclass](Classes/structpci__device#variable-subclass)**  |
| uint8_t | **[prog_if](Classes/structpci__device#variable-prog-if)**  |
| uint8_t | **[revision](Classes/structpci__device#variable-revision)**  |
| uint8_t | **[interrupt_line](Classes/structpci__device#variable-interrupt-line)**  |
| uint8_t | **[interrupt_pin](Classes/structpci__device#variable-interrupt-pin)**  |
| uint32_t[6] | **[bar](Classes/structpci__device#variable-bar)**  |
| struct [pci_device](Classes/structpci__device) * | **[next](Classes/structpci__device#variable-next)**  |

## Public Attributes Documentation

### variable bus

```cpp
uint8_t bus;
```


### variable device

```cpp
uint8_t device;
```


### variable function

```cpp
uint8_t function;
```


### variable vendor_id

```cpp
uint16_t vendor_id;
```


### variable device_id

```cpp
uint16_t device_id;
```


### variable class_code

```cpp
uint8_t class_code;
```


### variable subclass

```cpp
uint8_t subclass;
```


### variable prog_if

```cpp
uint8_t prog_if;
```


### variable revision

```cpp
uint8_t revision;
```


### variable interrupt_line

```cpp
uint8_t interrupt_line;
```


### variable interrupt_pin

```cpp
uint8_t interrupt_pin;
```


### variable bar

```cpp
uint32_t[6] bar;
```


### variable next

```cpp
struct pci_device * next;
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000