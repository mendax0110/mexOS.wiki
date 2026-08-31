---
title: idt_entry
summary: IDT entry structure. 

---

# idt_entry



IDT entry structure. 


`#include <idt.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint16_t | **[base_lo](Classes-structidt__entry#variable-base-lo)**  |
| uint16_t | **[sel](Classes-structidt__entry#variable-sel)**  |
| uint8_t | **[always0](Classes-structidt__entry#variable-always0)**  |
| uint8_t | **[flags](Classes-structidt__entry#variable-flags)**  |
| uint16_t | **[base_hi](Classes-structidt__entry#variable-base-hi)**  |

## Public Attributes Documentation

### variable base_lo

```cpp
uint16_t base_lo;
```


### variable sel

```cpp
uint16_t sel;
```


### variable always0

```cpp
uint8_t always0;
```


### variable flags

```cpp
uint8_t flags;
```


### variable base_hi

```cpp
uint16_t base_hi;
```


-------------------------------

Updated on 2026-08-31 at 17:57:29 +0000