---
title: kernel/drivers/bus/acpi.h

---

# kernel/drivers/bus/acpi.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[acpi_rsdp](Classes/structacpi__rsdp)** <br>RSDP struct (root sys despr ptr).  |
| struct | **[acpi_sdt_header](Classes/structacpi__sdt__header)** <br>ACPI SDT header.  |
| struct | **[acpi_rsdt](Classes/structacpi__rsdt)** <br>RSDT struct.  |
| struct | **[acpi_madt](Classes/structacpi__madt)** <br>MADT header (Multiple APIC Description Table).  |
| struct | **[acpi_madt_entry](Classes/structacpi__madt__entry)** <br>MADT entry header.  |
| struct | **[acpi_madt_local_apic](Classes/structacpi__madt__local__apic)** <br>MADT Local APIC entry.  |
| struct | **[acpi_madt_io_apic](Classes/structacpi__madt__io__apic)** <br>MADT I/O APIC entry.  |
| struct | **[acpi_gas](Classes/structacpi__gas)** <br>Generic Address Structure (GAS).  |
| struct | **[acpi_fadt](Classes/structacpi__fadt)** <br>FADT structure (Fixed ACPI Description Table).  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[acpi_init](Files/acpi_8h#function-acpi-init)**(void )<br>Initialize ACPI subsystem and parse tables.  |
| bool | **[acpi_is_available](Files/acpi_8h#function-acpi-is-available)**(void )<br>Check if ACPI is available.  |
| struct [acpi_sdt_header](Classes/structacpi__sdt__header) * | **[acpi_find_table](Files/acpi_8h#function-acpi-find-table)**(uint32_t signature)<br>Find ACPI table by signature.  |
| uint32_t | **[acpi_get_cpu_count](Files/acpi_8h#function-acpi-get-cpu-count)**(void )<br>Get number of detected CPUs from MADT.  |
| uint32_t | **[acpi_get_local_apic_address](Files/acpi_8h#function-acpi-get-local-apic-address)**(void )<br>Get Local APIC base address from MADT.  |
| uint32_t | **[acpi_get_io_apic_address](Files/acpi_8h#function-acpi-get-io-apic-address)**(void )<br>Get I/O APIC base address from MADT.  |
| void | **[acpi_list_tables](Files/acpi_8h#function-acpi-list-tables)**(void )<br>Print all detected ACPI tables.  |
| const struct [acpi_fadt](Classes/structacpi__fadt) * | **[acpi_get_fadt](Files/acpi_8h#function-acpi-get-fadt)**(void )<br>Get the cached FADT pointer (parsed once at init).  |
| bool | **[acpi_reset](Files/acpi_8h#function-acpi-reset)**(void )<br>Attempt a real acpi reset via reset register.  |
| bool | **[acpi_shutdown](Files/acpi_8h#function-acpi-shutdown)**(void )<br>Attempt a real ACPI S5 shutdown.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [acpi_rsdp](Classes/structacpi__rsdp) | **[PACKED](Files/acpi_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[ACPI_RSDP_SIGNATURE](Files/acpi_8h#define-acpi-rsdp-signature)**  |
|  | **[ACPI_RSDP_ALIGN](Files/acpi_8h#define-acpi-rsdp-align)**  |
|  | **[ACPI_SIG_RSDT](Files/acpi_8h#define-acpi-sig-rsdt)**  |
|  | **[ACPI_SIG_XSDT](Files/acpi_8h#define-acpi-sig-xsdt)**  |
|  | **[ACPI_SIG_MADT](Files/acpi_8h#define-acpi-sig-madt)**  |
|  | **[ACPI_SIG_FADT](Files/acpi_8h#define-acpi-sig-fadt)**  |
|  | **[ACPI_SIG_HPET](Files/acpi_8h#define-acpi-sig-hpet)**  |
|  | **[ACPI_SIG_MCFG](Files/acpi_8h#define-acpi-sig-mcfg)**  |
|  | **[ACPI_SIG_DSDT](Files/acpi_8h#define-acpi-sig-dsdt)**  |
|  | **[ACPI_MADT_TYPE_LOCAL_APIC](Files/acpi_8h#define-acpi-madt-type-local-apic)**  |
|  | **[ACPI_MADT_TYPE_IO_APIC](Files/acpi_8h#define-acpi-madt-type-io-apic)**  |
|  | **[ACPI_MADT_TYPE_INT_OVERRIDE](Files/acpi_8h#define-acpi-madt-type-int-override)**  |
|  | **[ACPI_MADT_TYPE_NMI](Files/acpi_8h#define-acpi-madt-type-nmi)**  |
|  | **[ACPI_MADT_TYPE_LOCAL_APIC_NMI](Files/acpi_8h#define-acpi-madt-type-local-apic-nmi)**  |
|  | **[ACPI_QEMU_SHUTDOWN_PORT](Files/acpi_8h#define-acpi-qemu-shutdown-port)**  |
|  | **[ACPI_QEMU_SHUTDOWN_CMD](Files/acpi_8h#define-acpi-qemu-shutdown-cmd)**  |
|  | **[ACPI_BOCHS_SHUTDOWN_PORT](Files/acpi_8h#define-acpi-bochs-shutdown-port)**  |
|  | **[ACPI_BOCHS_SHUTDOWN_CMD](Files/acpi_8h#define-acpi-bochs-shutdown-cmd)**  |
|  | **[ACPI_VBOX_SHUTDOWN_PORT](Files/acpi_8h#define-acpi-vbox-shutdown-port)**  |
|  | **[ACPI_VBOX_SHUTDOWN_CMD](Files/acpi_8h#define-acpi-vbox-shutdown-cmd)**  |
|  | **[ACPI_ADDR_SPACE_SYSTEM_IO](Files/acpi_8h#define-acpi-addr-space-system-io)**  |


## Functions Documentation

### function acpi_init

```cpp
void acpi_init(
    void 
)
```

Initialize ACPI subsystem and parse tables. 

### function acpi_is_available

```cpp
bool acpi_is_available(
    void 
)
```

Check if ACPI is available. 

**Return**: bool true if ACPI tables found, false otherwise 

### function acpi_find_table

```cpp
struct acpi_sdt_header * acpi_find_table(
    uint32_t signature
)
```

Find ACPI table by signature. 

**Parameters**: 

  * **signature** 4-byte table signature (e.g., ACPI_SIG_MADT) 


**Return**: struct acpi_sdt_header* Pointer to table header, NULL if not found 

### function acpi_get_cpu_count

```cpp
uint32_t acpi_get_cpu_count(
    void 
)
```

Get number of detected CPUs from MADT. 

**Return**: uint32_t Number of CPUs 

### function acpi_get_local_apic_address

```cpp
uint32_t acpi_get_local_apic_address(
    void 
)
```

Get Local APIC base address from MADT. 

**Return**: uint32_t Physical address of Local APIC 

### function acpi_get_io_apic_address

```cpp
uint32_t acpi_get_io_apic_address(
    void 
)
```

Get I/O APIC base address from MADT. 

**Return**: uint32_t Physical address of I/O APIC, 0 if not found 

### function acpi_list_tables

```cpp
void acpi_list_tables(
    void 
)
```

Print all detected ACPI tables. 

### function acpi_get_fadt

```cpp
const struct acpi_fadt * acpi_get_fadt(
    void 
)
```

Get the cached FADT pointer (parsed once at init). 

**Return**: const struct acpi_fadt* Pointer to the cached FADT structure 

### function acpi_reset

```cpp
bool acpi_reset(
    void 
)
```

Attempt a real acpi reset via reset register. 

**Return**: true if register locked valid and write was issued, false otherwises 

### function acpi_shutdown

```cpp
bool acpi_shutdown(
    void 
)
```

Attempt a real ACPI S5 shutdown. 

**Return**: true if PM1 control block + S5 values were found and written, false otherwise 


## Attributes Documentation

### variable PACKED

```cpp
struct acpi_rsdp PACKED;
```



## Macros Documentation

### define ACPI_RSDP_SIGNATURE

```cpp
#define ACPI_RSDP_SIGNATURE "RSD PTR "
```


### define ACPI_RSDP_ALIGN

```cpp
#define ACPI_RSDP_ALIGN 16
```


### define ACPI_SIG_RSDT

```cpp
#define ACPI_SIG_RSDT 0x54445352
```


### define ACPI_SIG_XSDT

```cpp
#define ACPI_SIG_XSDT 0x54445358
```


### define ACPI_SIG_MADT

```cpp
#define ACPI_SIG_MADT 0x43495041
```


### define ACPI_SIG_FADT

```cpp
#define ACPI_SIG_FADT 0x50434146
```


### define ACPI_SIG_HPET

```cpp
#define ACPI_SIG_HPET 0x54455048
```


### define ACPI_SIG_MCFG

```cpp
#define ACPI_SIG_MCFG 0x4746434D
```


### define ACPI_SIG_DSDT

```cpp
#define ACPI_SIG_DSDT 0x54445344
```


### define ACPI_MADT_TYPE_LOCAL_APIC

```cpp
#define ACPI_MADT_TYPE_LOCAL_APIC 0
```


### define ACPI_MADT_TYPE_IO_APIC

```cpp
#define ACPI_MADT_TYPE_IO_APIC 1
```


### define ACPI_MADT_TYPE_INT_OVERRIDE

```cpp
#define ACPI_MADT_TYPE_INT_OVERRIDE 2
```


### define ACPI_MADT_TYPE_NMI

```cpp
#define ACPI_MADT_TYPE_NMI 3
```


### define ACPI_MADT_TYPE_LOCAL_APIC_NMI

```cpp
#define ACPI_MADT_TYPE_LOCAL_APIC_NMI 4
```


### define ACPI_QEMU_SHUTDOWN_PORT

```cpp
#define ACPI_QEMU_SHUTDOWN_PORT 0x604
```


### define ACPI_QEMU_SHUTDOWN_CMD

```cpp
#define ACPI_QEMU_SHUTDOWN_CMD 0x2000
```


### define ACPI_BOCHS_SHUTDOWN_PORT

```cpp
#define ACPI_BOCHS_SHUTDOWN_PORT 0xB004
```


### define ACPI_BOCHS_SHUTDOWN_CMD

```cpp
#define ACPI_BOCHS_SHUTDOWN_CMD 0x2000
```


### define ACPI_VBOX_SHUTDOWN_PORT

```cpp
#define ACPI_VBOX_SHUTDOWN_PORT 0x4004
```


### define ACPI_VBOX_SHUTDOWN_CMD

```cpp
#define ACPI_VBOX_SHUTDOWN_CMD 0x3400
```


### define ACPI_ADDR_SPACE_SYSTEM_IO

```cpp
#define ACPI_ADDR_SPACE_SYSTEM_IO 1
```


## Source code

```cpp
#ifndef KERNEL_ACPI_H
#define KERNEL_ACPI_H

#include "../../../shared/types.h"

#define ACPI_RSDP_SIGNATURE "RSD PTR "
#define ACPI_RSDP_ALIGN 16

#define ACPI_SIG_RSDT   0x54445352
#define ACPI_SIG_XSDT   0x54445358
#define ACPI_SIG_MADT   0x43495041
#define ACPI_SIG_FADT   0x50434146
#define ACPI_SIG_HPET   0x54455048
#define ACPI_SIG_MCFG   0x4746434D
#define ACPI_SIG_DSDT   0x54445344

#define ACPI_MADT_TYPE_LOCAL_APIC       0
#define ACPI_MADT_TYPE_IO_APIC          1
#define ACPI_MADT_TYPE_INT_OVERRIDE     2
#define ACPI_MADT_TYPE_NMI              3
#define ACPI_MADT_TYPE_LOCAL_APIC_NMI   4

// 0x604 QEMU ACPI shutdown
#define ACPI_QEMU_SHUTDOWN_PORT 0x604
#define ACPI_QEMU_SHUTDOWN_CMD 0x2000

// Bochs ACPI shutdown
#define ACPI_BOCHS_SHUTDOWN_PORT 0xB004
#define ACPI_BOCHS_SHUTDOWN_CMD 0x2000

// VirtualBox ACPI shutdown
#define ACPI_VBOX_SHUTDOWN_PORT 0x4004
#define ACPI_VBOX_SHUTDOWN_CMD 0x3400

// Real ACPI
#define ACPI_ADDR_SPACE_SYSTEM_IO 1

//struct acpi_rdsp
struct acpi_rsdp
{
    char signature[8];
    uint8_t checksum;
    char oem_id[6];
    uint8_t revision;
    uint32_t rsdt_address;
    // ACPI 2.0+ fields
    uint32_t length;
    uint64_t xsdt_address;
    uint8_t extended_checksum;
    uint8_t reserved[3];
} PACKED;

struct acpi_sdt_header
{
    uint32_t signature;
    uint32_t length;
    uint8_t revision;
    uint8_t checksum;
    char oem_id[6];
    char oem_table_id[8];
    uint32_t oem_revision;
    uint32_t creator_id;
    uint32_t creator_revision;
} PACKED;

struct acpi_rsdt
{
    struct acpi_sdt_header header;
    uint32_t tables[];
} PACKED;

struct acpi_madt
{
    struct acpi_sdt_header header;
    uint32_t local_apic_address;
    uint32_t flags;
    uint8_t entries[];
} PACKED;

struct acpi_madt_entry
{
    uint8_t type;
    uint8_t length;
} PACKED;

struct acpi_madt_local_apic
{
    struct acpi_madt_entry header;
    uint8_t processor_id;
    uint8_t apic_id;
    uint32_t flags;
} PACKED;

struct acpi_madt_io_apic
{
    struct acpi_madt_entry header;
    uint8_t io_apic_id;
    uint8_t reserved;
    uint32_t io_apic_address;
    uint32_t global_system_interrupt_base;
} PACKED;

struct acpi_gas
{
    uint8_t address_space_id;
    uint8_t register_bit_width;
    uint8_t register_bit_offset;
    uint8_t reserved;
    uint64_t address;
} PACKED;

struct acpi_fadt
{
    struct acpi_sdt_header header;
    uint32_t firmware_ctrl;
    uint32_t dsdt;
    uint8_t reserved;
    uint8_t preferred_pm_profile;
    uint16_t sci_interrupt;
    uint32_t smi_command_port;
    uint8_t acpi_enable;
    uint8_t acpi_disable;
    uint8_t s4bios_req;
    uint8_t pstate_control;
    uint32_t pm1a_event_block;
    uint32_t pm1b_event_block;
    uint32_t pm1a_control_block;
    uint32_t pm1b_control_block;
    uint32_t pm2_control_block;
    uint32_t pm_timer_block;
    uint32_t gpe0_block;
    uint32_t gpe1_block;
    uint8_t pm1_event_length;
    uint8_t pm1_control_length;
    uint8_t pm2_control_length;
    uint8_t pm_timer_length;
    uint8_t gpe0_length;
    uint8_t gpe1_length;
    uint8_t gpe1_base;
    uint8_t cstate_control;
    uint16_t worst_c2_latency;
    uint16_t worst_c3_latency;
    uint16_t flush_size;
    uint16_t flush_stride;
    uint8_t duty_offset;
    uint8_t duty_width;
    uint8_t day_alarm;
    uint8_t month_alarm;
    uint8_t century;
    uint16_t boot_arch_flags;
    uint8_t reserved2;
    uint32_t flags;
    struct acpi_gas reset_reg;
    uint8_t reset_value;
    uint8_t reserved3[3];
} PACKED;

void acpi_init(void);

bool acpi_is_available(void);

struct acpi_sdt_header* acpi_find_table(uint32_t signature);

uint32_t acpi_get_cpu_count(void);

uint32_t acpi_get_local_apic_address(void);

uint32_t acpi_get_io_apic_address(void);

void acpi_list_tables(void);

const struct acpi_fadt* acpi_get_fadt(void);

bool acpi_reset(void);

bool acpi_shutdown(void);


#endif // KERNEL_ACPI_H
```


-------------------------------

Updated on 2026-12-06 at 13:26:11 +0000
