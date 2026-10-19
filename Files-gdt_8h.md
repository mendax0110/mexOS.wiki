---
title: kernel/arch/i686/gdt.h

---

# kernel/arch/i686/gdt.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[gdt_entry](Classes-structgdt__entry)** <br>GDT entry structure.  |
| struct | **[gdt_ptr](Classes-structgdt__ptr)** <br>GDT pointer structure.  |
| struct | **[tss_entry](Classes-structtss__entry)** <br>TSS entry structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[gdt_init](Files-gdt_8h#function-gdt-init)**(void )<br>Initialize the GDT.  |
| void | **[gdt_set_gate](Files-gdt_8h#function-gdt-set-gate)**(int num, uint32_t base, uint32_t limit, uint8_t access, uint8_t gran)<br>Set a GDT entry.  |
| void | **[tss_set_kernel_stack](Files-gdt_8h#function-tss-set-kernel-stack)**(uint32_t stack)<br>Set the kernel stack for the TSS.  |
| void | **[gdt_flush](Files-gdt_8h#function-gdt-flush)**(uint32_t )<br>Flush the GDT.  |
| void | **[tss_flush](Files-gdt_8h#function-tss-flush)**(void )<br>Flush the TSS.  |
| void | **[double_fault_handler](Files-gdt_8h#function-double-fault-handler)**(void )<br>Double fault handler.  |
| void | **[df_tss_init](Files-gdt_8h#function-df-tss-init)**(void )<br>Initialize the double fault TSS.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [gdt_entry](Classes-structgdt__entry) | **[PACKED](Files-gdt_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[NULL_SEGMENT](Files-gdt_8h#define-null-segment)** <br>GDT and TSS definitions for i686 architecture.  |
|  | **[KERNEL_CODE_SEGMENT](Files-gdt_8h#define-kernel-code-segment)**  |
|  | **[KERNEL_DATA_SEGMENT](Files-gdt_8h#define-kernel-data-segment)**  |
|  | **[USER_CODE_SEGMENT](Files-gdt_8h#define-user-code-segment)**  |
|  | **[USER_DATA_SEGMENT](Files-gdt_8h#define-user-data-segment)**  |
|  | **[TSS_SEGMENT](Files-gdt_8h#define-tss-segment)**  |
|  | **[DF_TSS_SEGMENT](Files-gdt_8h#define-df-tss-segment)**  |
|  | **[GDT_ENTRY_COUNT](Files-gdt_8h#define-gdt-entry-count)**  |
|  | **[ACCESS_KERNEL_CODE](Files-gdt_8h#define-access-kernel-code)** <br>Access flags for GDT entries.  |
|  | **[ACCESS_KERNEL_DATA](Files-gdt_8h#define-access-kernel-data)**  |
|  | **[ACCESS_USER_CODE](Files-gdt_8h#define-access-user-code)**  |
|  | **[ACCESS_USER_DATA](Files-gdt_8h#define-access-user-data)**  |
|  | **[GRANULARITY](Files-gdt_8h#define-granularity)** <br>Granularity flags for GDT entries.  |


## Functions Documentation

### function gdt_init

```cpp
void gdt_init(
    void 
)
```

Initialize the GDT. 

### function gdt_set_gate

```cpp
void gdt_set_gate(
    int num,
    uint32_t base,
    uint32_t limit,
    uint8_t access,
    uint8_t gran
)
```

Set a GDT entry. 

**Parameters**: 

  * **num** The index of the GDT entry 
  * **base** The base address 
  * **limit** The limit 
  * **access** The access flags 
  * **gran** The granularity flags 


### function tss_set_kernel_stack

```cpp
void tss_set_kernel_stack(
    uint32_t stack
)
```

Set the kernel stack for the TSS. 

**Parameters**: 

  * **stack** The stack pointer 


### function gdt_flush

```cpp
void gdt_flush(
    uint32_t 
)
```

Flush the GDT. 

**Parameters**: 

  * **[gdt_ptr](Classes-structgdt__ptr)** The pointer to the GDT 


### function tss_flush

```cpp
void tss_flush(
    void 
)
```

Flush the TSS. 

### function double_fault_handler

```cpp
void double_fault_handler(
    void 
)
```

Double fault handler. 

### function df_tss_init

```cpp
void df_tss_init(
    void 
)
```

Initialize the double fault TSS. 


## Attributes Documentation

### variable PACKED

```cpp
struct gdt_entry PACKED;
```



## Macros Documentation

### define NULL_SEGMENT

```cpp
#define NULL_SEGMENT 0
```

GDT and TSS definitions for i686 architecture. 

### define KERNEL_CODE_SEGMENT

```cpp
#define KERNEL_CODE_SEGMENT 1
```


### define KERNEL_DATA_SEGMENT

```cpp
#define KERNEL_DATA_SEGMENT 2
```


### define USER_CODE_SEGMENT

```cpp
#define USER_CODE_SEGMENT 3
```


### define USER_DATA_SEGMENT

```cpp
#define USER_DATA_SEGMENT 4
```


### define TSS_SEGMENT

```cpp
#define TSS_SEGMENT 5
```


### define DF_TSS_SEGMENT

```cpp
#define DF_TSS_SEGMENT 6
```


### define GDT_ENTRY_COUNT

```cpp
#define GDT_ENTRY_COUNT (TSS_SEGMENT + 1)
```


### define ACCESS_KERNEL_CODE

```cpp
#define ACCESS_KERNEL_CODE 0x9A
```

Access flags for GDT entries. 

### define ACCESS_KERNEL_DATA

```cpp
#define ACCESS_KERNEL_DATA 0x92
```


### define ACCESS_USER_CODE

```cpp
#define ACCESS_USER_CODE 0xFA
```


### define ACCESS_USER_DATA

```cpp
#define ACCESS_USER_DATA 0xF2
```


### define GRANULARITY

```cpp
#define GRANULARITY 0xCF
```

Granularity flags for GDT entries. 

## Source code

```cpp
#ifndef KERNEL_GDT_H
#define KERNEL_GDT_H

#include "../../../shared/types.h"

#define NULL_SEGMENT 0
#define KERNEL_CODE_SEGMENT 1
#define KERNEL_DATA_SEGMENT 2
#define USER_CODE_SEGMENT 3
#define USER_DATA_SEGMENT 4
#define TSS_SEGMENT 5
#define DF_TSS_SEGMENT 6
#define GDT_ENTRY_COUNT (TSS_SEGMENT + 1)

#define ACCESS_KERNEL_CODE 0x9A
#define ACCESS_KERNEL_DATA 0x92
#define ACCESS_USER_CODE 0xFA
#define ACCESS_USER_DATA 0xF2

#define GRANULARITY 0xCF

struct gdt_entry
{
    uint16_t limit_low;
    uint16_t base_low;
    uint8_t  base_mid;
    uint8_t  access;
    uint8_t  granularity;
    uint8_t  base_high;
} PACKED;

struct gdt_ptr
{
    uint16_t limit;
    uint32_t base;
} PACKED;

struct tss_entry
{
    uint32_t prev_tss;
    uint32_t esp0;
    uint32_t ss0;
    uint32_t esp1;
    uint32_t ss1;
    uint32_t esp2;
    uint32_t ss2;
    uint32_t cr3;
    uint32_t eip;
    uint32_t eflags;
    uint32_t eax;
    uint32_t ecx;
    uint32_t edx;
    uint32_t ebx;
    uint32_t esp;
    uint32_t ebp;
    uint32_t esi;
    uint32_t edi;
    uint32_t es;
    uint32_t cs;
    uint32_t ss;
    uint32_t ds;
    uint32_t fs;
    uint32_t gs;
    uint32_t ldt;
    uint16_t trap;
    uint16_t iomap_base;
} PACKED;

void gdt_init(void);

void gdt_set_gate(int num, uint32_t base, uint32_t limit, uint8_t access, uint8_t gran);

void tss_set_kernel_stack(uint32_t stack);

extern void gdt_flush(uint32_t);

extern void tss_flush(void);

extern void double_fault_handler(void);

void df_tss_init(void);

#endif
```


-------------------------------

Updated on 2026-10-19 at 18:12:17 +0000
