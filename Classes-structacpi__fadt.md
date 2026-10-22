---
title: acpi_fadt
summary: FADT structure (Fixed ACPI Description Table). 

---

# acpi_fadt



FADT structure (Fixed ACPI Description Table). 


`#include <acpi.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct [acpi_sdt_header](Classes/structacpi__sdt__header) | **[header](Classes/structacpi__fadt#variable-header)**  |
| uint32_t | **[firmware_ctrl](Classes/structacpi__fadt#variable-firmware-ctrl)**  |
| uint32_t | **[dsdt](Classes/structacpi__fadt#variable-dsdt)**  |
| uint8_t | **[reserved](Classes/structacpi__fadt#variable-reserved)**  |
| uint8_t | **[preferred_pm_profile](Classes/structacpi__fadt#variable-preferred-pm-profile)**  |
| uint16_t | **[sci_interrupt](Classes/structacpi__fadt#variable-sci-interrupt)**  |
| uint32_t | **[smi_command_port](Classes/structacpi__fadt#variable-smi-command-port)**  |
| uint8_t | **[acpi_enable](Classes/structacpi__fadt#variable-acpi-enable)**  |
| uint8_t | **[acpi_disable](Classes/structacpi__fadt#variable-acpi-disable)**  |
| uint8_t | **[s4bios_req](Classes/structacpi__fadt#variable-s4bios-req)**  |
| uint8_t | **[pstate_control](Classes/structacpi__fadt#variable-pstate-control)**  |
| uint32_t | **[pm1a_event_block](Classes/structacpi__fadt#variable-pm1a-event-block)**  |
| uint32_t | **[pm1b_event_block](Classes/structacpi__fadt#variable-pm1b-event-block)**  |
| uint32_t | **[pm1a_control_block](Classes/structacpi__fadt#variable-pm1a-control-block)**  |
| uint32_t | **[pm1b_control_block](Classes/structacpi__fadt#variable-pm1b-control-block)**  |
| uint32_t | **[pm2_control_block](Classes/structacpi__fadt#variable-pm2-control-block)**  |
| uint32_t | **[pm_timer_block](Classes/structacpi__fadt#variable-pm-timer-block)**  |
| uint32_t | **[gpe0_block](Classes/structacpi__fadt#variable-gpe0-block)**  |
| uint32_t | **[gpe1_block](Classes/structacpi__fadt#variable-gpe1-block)**  |
| uint8_t | **[pm1_event_length](Classes/structacpi__fadt#variable-pm1-event-length)**  |
| uint8_t | **[pm1_control_length](Classes/structacpi__fadt#variable-pm1-control-length)**  |
| uint8_t | **[pm2_control_length](Classes/structacpi__fadt#variable-pm2-control-length)**  |
| uint8_t | **[pm_timer_length](Classes/structacpi__fadt#variable-pm-timer-length)**  |
| uint8_t | **[gpe0_length](Classes/structacpi__fadt#variable-gpe0-length)**  |
| uint8_t | **[gpe1_length](Classes/structacpi__fadt#variable-gpe1-length)**  |
| uint8_t | **[gpe1_base](Classes/structacpi__fadt#variable-gpe1-base)**  |
| uint8_t | **[cstate_control](Classes/structacpi__fadt#variable-cstate-control)**  |
| uint16_t | **[worst_c2_latency](Classes/structacpi__fadt#variable-worst-c2-latency)**  |
| uint16_t | **[worst_c3_latency](Classes/structacpi__fadt#variable-worst-c3-latency)**  |
| uint16_t | **[flush_size](Classes/structacpi__fadt#variable-flush-size)**  |
| uint16_t | **[flush_stride](Classes/structacpi__fadt#variable-flush-stride)**  |
| uint8_t | **[duty_offset](Classes/structacpi__fadt#variable-duty-offset)**  |
| uint8_t | **[duty_width](Classes/structacpi__fadt#variable-duty-width)**  |
| uint8_t | **[day_alarm](Classes/structacpi__fadt#variable-day-alarm)**  |
| uint8_t | **[month_alarm](Classes/structacpi__fadt#variable-month-alarm)**  |
| uint8_t | **[century](Classes/structacpi__fadt#variable-century)**  |
| uint16_t | **[boot_arch_flags](Classes/structacpi__fadt#variable-boot-arch-flags)**  |
| uint8_t | **[reserved2](Classes/structacpi__fadt#variable-reserved2)**  |
| uint32_t | **[flags](Classes/structacpi__fadt#variable-flags)**  |
| struct [acpi_gas](Classes/structacpi__gas) | **[reset_reg](Classes/structacpi__fadt#variable-reset-reg)**  |
| uint8_t | **[reset_value](Classes/structacpi__fadt#variable-reset-value)**  |
| uint8_t[3] | **[reserved3](Classes/structacpi__fadt#variable-reserved3)**  |

## Public Attributes Documentation

### variable header

```cpp
struct acpi_sdt_header header;
```


### variable firmware_ctrl

```cpp
uint32_t firmware_ctrl;
```


### variable dsdt

```cpp
uint32_t dsdt;
```


### variable reserved

```cpp
uint8_t reserved;
```


### variable preferred_pm_profile

```cpp
uint8_t preferred_pm_profile;
```


### variable sci_interrupt

```cpp
uint16_t sci_interrupt;
```


### variable smi_command_port

```cpp
uint32_t smi_command_port;
```


### variable acpi_enable

```cpp
uint8_t acpi_enable;
```


### variable acpi_disable

```cpp
uint8_t acpi_disable;
```


### variable s4bios_req

```cpp
uint8_t s4bios_req;
```


### variable pstate_control

```cpp
uint8_t pstate_control;
```


### variable pm1a_event_block

```cpp
uint32_t pm1a_event_block;
```


### variable pm1b_event_block

```cpp
uint32_t pm1b_event_block;
```


### variable pm1a_control_block

```cpp
uint32_t pm1a_control_block;
```


### variable pm1b_control_block

```cpp
uint32_t pm1b_control_block;
```


### variable pm2_control_block

```cpp
uint32_t pm2_control_block;
```


### variable pm_timer_block

```cpp
uint32_t pm_timer_block;
```


### variable gpe0_block

```cpp
uint32_t gpe0_block;
```


### variable gpe1_block

```cpp
uint32_t gpe1_block;
```


### variable pm1_event_length

```cpp
uint8_t pm1_event_length;
```


### variable pm1_control_length

```cpp
uint8_t pm1_control_length;
```


### variable pm2_control_length

```cpp
uint8_t pm2_control_length;
```


### variable pm_timer_length

```cpp
uint8_t pm_timer_length;
```


### variable gpe0_length

```cpp
uint8_t gpe0_length;
```


### variable gpe1_length

```cpp
uint8_t gpe1_length;
```


### variable gpe1_base

```cpp
uint8_t gpe1_base;
```


### variable cstate_control

```cpp
uint8_t cstate_control;
```


### variable worst_c2_latency

```cpp
uint16_t worst_c2_latency;
```


### variable worst_c3_latency

```cpp
uint16_t worst_c3_latency;
```


### variable flush_size

```cpp
uint16_t flush_size;
```


### variable flush_stride

```cpp
uint16_t flush_stride;
```


### variable duty_offset

```cpp
uint8_t duty_offset;
```


### variable duty_width

```cpp
uint8_t duty_width;
```


### variable day_alarm

```cpp
uint8_t day_alarm;
```


### variable month_alarm

```cpp
uint8_t month_alarm;
```


### variable century

```cpp
uint8_t century;
```


### variable boot_arch_flags

```cpp
uint16_t boot_arch_flags;
```


### variable reserved2

```cpp
uint8_t reserved2;
```


### variable flags

```cpp
uint32_t flags;
```


### variable reset_reg

```cpp
struct acpi_gas reset_reg;
```


### variable reset_value

```cpp
uint8_t reset_value;
```


### variable reserved3

```cpp
uint8_t[3] reserved3;
```


-------------------------------

Updated on 2026-10-22 at 18:46:14 +0000