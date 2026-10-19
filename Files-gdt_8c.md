---
title: kernel/arch/i686/gdt.c

---

# kernel/arch/i686/gdt.c



## Functions

|                | Name           |
| -------------- | -------------- |
| uint8_t df_stack[4096] | **[ALIGNED](Files-gdt_8c#function-aligned)**(16 ) |
| void | **[gdt_set_gate](Files-gdt_8c#function-gdt-set-gate)**(int num, uint32_t base, uint32_t limit, uint8_t access, uint8_t gran)<br>Set a GDT entry.  |
| void | **[tss_write](Files-gdt_8c#function-tss-write)**(const int num, const uint32_t ss0, const uint32_t esp0) |
| void | **[gdt_init](Files-gdt_8c#function-gdt-init)**(void )<br>Initialize the GDT.  |
| void | **[tss_set_kernel_stack](Files-gdt_8c#function-tss-set-kernel-stack)**(uint32_t stack)<br>Set the kernel stack for the TSS.  |
| void | **[df_tss_init](Files-gdt_8c#function-df-tss-init)**(void )<br>Initialize the double fault TSS.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [gdt_entry](Classes-structgdt__entry)[GDT_ENTRY_COUNT] | **[gdt_entries](Files-gdt_8c#variable-gdt-entries)**  |
| struct [gdt_ptr](Classes-structgdt__ptr) | **[gdt_pointer](Files-gdt_8c#variable-gdt-pointer)**  |
| struct [tss_entry](Classes-structtss__entry) | **[tss](Files-gdt_8c#variable-tss)**  |
| struct [tss_entry](Classes-structtss__entry) | **[df_tss](Files-gdt_8c#variable-df-tss)**  |


## Functions Documentation

### function ALIGNED

```cpp
static uint8_t df_stack[4096] ALIGNED(
    16 
)
```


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


### function tss_write

```cpp
static void tss_write(
    const int num,
    const uint32_t ss0,
    const uint32_t esp0
)
```


### function gdt_init

```cpp
void gdt_init(
    void 
)
```

Initialize the GDT. 

### function tss_set_kernel_stack

```cpp
void tss_set_kernel_stack(
    uint32_t stack
)
```

Set the kernel stack for the TSS. 

**Parameters**: 

  * **stack** The stack pointer 


### function df_tss_init

```cpp
void df_tss_init(
    void 
)
```

Initialize the double fault TSS. 


## Attributes Documentation

### variable gdt_entries

```cpp
static struct gdt_entry[GDT_ENTRY_COUNT] gdt_entries;
```


### variable gdt_pointer

```cpp
static struct gdt_ptr gdt_pointer;
```


### variable tss

```cpp
static struct tss_entry tss;
```


### variable df_tss

```cpp
struct tss_entry df_tss;
```



## Source code

```cpp
#include "gdt.h"
#include "mm/vmm.h"
#include "lib/string.h"
#include "include/config.h"
#include "include/addr.h"

static struct gdt_entry gdt_entries[GDT_ENTRY_COUNT];
static struct gdt_ptr   gdt_pointer;
static struct tss_entry tss;

struct tss_entry df_tss;
static uint8_t df_stack[4096] ALIGNED(16);

void gdt_set_gate(const int num, const uint32_t base, const uint32_t limit, const uint8_t access, const uint8_t gran)
{
    gdt_entries[num].base_low    = (base & 0xFFFF);
    gdt_entries[num].base_mid    = (base >> 16) & 0xFF;
    gdt_entries[num].base_high   = (base >> 24) & 0xFF;
    gdt_entries[num].limit_low   = (limit & 0xFFFF);
    gdt_entries[num].granularity = (limit >> 16) & 0x0F;
    gdt_entries[num].granularity |= gran & 0xF0;
    gdt_entries[num].access      = access;
}

static void tss_write(const int num, const uint32_t ss0, const uint32_t esp0)
{
    const uint32_t base  = PTR_TO_U32(&tss);
    const uint32_t limit = sizeof(tss) - 1;

    gdt_set_gate(num, base, limit, 0xE9, 0x00);
    memset(&tss, 0, sizeof(tss));
    tss.ss0  = ss0;
    tss.esp0 = esp0;
    tss.cs   = KERNEL_CS;
    tss.ss   = tss.ds = tss.es = tss.fs = tss.gs = KERNEL_DS;
    tss.iomap_base = sizeof(tss);
}

void gdt_init(void)
{
    gdt_pointer.limit = (sizeof(struct gdt_entry) * GDT_ENTRY_COUNT) - 1;
    gdt_pointer.base = PTR_TO_U32(gdt_entries);

    gdt_set_gate(NULL_SEGMENT, NULL_SEGMENT, NULL_SEGMENT, NULL_SEGMENT, NULL_SEGMENT); // Null segment
    gdt_set_gate(KERNEL_CODE_SEGMENT, NULL_SEGMENT, UINT32_INVALID, ACCESS_KERNEL_CODE, GRANULARITY); // Kernel code
    gdt_set_gate(KERNEL_DATA_SEGMENT, NULL_SEGMENT, UINT32_INVALID, ACCESS_KERNEL_DATA, GRANULARITY); // Kernel data
    gdt_set_gate(USER_CODE_SEGMENT, NULL_SEGMENT, UINT32_INVALID, ACCESS_USER_CODE, GRANULARITY); // User code
    gdt_set_gate(USER_DATA_SEGMENT, NULL_SEGMENT, UINT32_INVALID, ACCESS_USER_DATA, GRANULARITY); // User data
    tss_write(TSS_SEGMENT, KERNEL_DS, NULL_SEGMENT);  // TSS

    gdt_flush(PTR_TO_U32(&gdt_pointer));
    tss_flush();
}

void tss_set_kernel_stack(const uint32_t stack)
{
    if (stack == 0)
    {
        log_error("Attempted to set kernel stack to NULL in TSS");
        return;
    }

    tss.esp0 = stack;
}

void df_tss_init(void)
{
    const uint32_t base = PTR_TO_U32(&df_tss);
    const uint32_t limit = sizeof(df_tss) - 1;
    gdt_set_gate(DF_TSS_SEGMENT, base, limit, 0xE9, 0x00);

    memset(&df_tss, 0, sizeof(df_tss));
    df_tss.cr3 = PTR_TO_U32(vmm_get_kernel_directory());
    df_tss.eip = PTR_TO_U32(double_fault_handler);
    df_tss.eflags = 0x2;
    df_tss.esp = PTR_TO_U32(df_stack) + sizeof(df_stack);
    df_tss.cs = KERNEL_CS;
    df_tss.ss = df_tss.ds = df_tss.es = df_tss.fs = df_tss.gs = KERNEL_DS;
    df_tss.iomap_base = sizeof(df_tss);
}
```


-------------------------------

Updated on 2026-10-19 at 18:09:13 +0000
