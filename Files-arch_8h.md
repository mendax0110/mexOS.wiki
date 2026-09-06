---
title: kernel/arch/i686/arch.h

---

# kernel/arch/i686/arch.h



## Functions

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[irq_save](Files-arch_8h#function-irq-save)**(void )<br>Save and disable interrupts, restore on scope exit. Usage: CRITICAL_SECTION { ... }.  |
| void | **[irq_restore](Files-arch_8h#function-irq-restore)**(uint32_t flags)<br>Restore interrupts to previous state.  |
| void | **[irq_restore_ptr](Files-arch_8h#function-irq-restore-ptr)**(const uint32_t * flags)<br>Restore interrupts using a pointer to saved flags.  |
| void | **[outb](Files-arch_8h#function-outb)**(uint16_t port, uint8_t val)<br>Write a byte to the specified port.  |
| uint8_t | **[inb](Files-arch_8h#function-inb)**(uint16_t port)<br>Read a byte from the specified port.  |
| void | **[outw](Files-arch_8h#function-outw)**(uint16_t port, uint16_t val)<br>Write a word to the specified port.  |
| uint16_t | **[inw](Files-arch_8h#function-inw)**(uint16_t port)<br>Read a word from the specified port.  |
| void | **[outl](Files-arch_8h#function-outl)**(uint16_t port, uint32_t val)<br>Write a double word to the specified port.  |
| uint32_t | **[inl](Files-arch_8h#function-inl)**(uint16_t port)<br>Read a double word from the specified port.  |
| void | **[io_wait](Files-arch_8h#function-io-wait)**(void )<br>I/O wait by writing to an unused port.  |
| void | **[cli](Files-arch_8h#function-cli)**(void )<br>Clear interrupts.  |
| void | **[sti](Files-arch_8h#function-sti)**(void )<br>Set interrupts.  |
| void | **[hlt](Files-arch_8h#function-hlt)**(void )<br>Halt CPU until next interrupt.  |
| uint32_t | **[read_eflags](Files-arch_8h#function-read-eflags)**(void )<br>Read and write EFLAGS and control registers.  |
| void | **[write_eflags](Files-arch_8h#function-write-eflags)**(uint32_t eflags)<br>Write to EFLAGS register.  |
| uint32_t | **[read_cr0](Files-arch_8h#function-read-cr0)**(void )<br>Read and write control registers CR0, CR2, and CR3.  |
| void | **[write_cr0](Files-arch_8h#function-write-cr0)**(uint32_t val)<br>Write to control register CR0.  |
| uint32_t | **[read_cr2](Files-arch_8h#function-read-cr2)**(void )<br>Read control register CR2.  |
| uint32_t | **[read_cr3](Files-arch_8h#function-read-cr3)**(void )<br>Read and write control register CR3.  |
| void | **[write_cr3](Files-arch_8h#function-write-cr3)**(uint32_t val)<br>Write to control register CR3.  |
| void | **[invlpg](Files-arch_8h#function-invlpg)**(uint32_t addr)<br>Invalidate a page in the TLB.  |
| void | **[arch_get_registers](Files-arch_8h#function-arch-get-registers)**(uint32_t * eax, uint32_t * ebx, uint32_t * ecx, uint32_t * edx, uint32_t * esi, uint32_t * edi, uint32_t * ebp, uint32_t * esp, uint32_t * eip)<br>Get the current values of CPU registers.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CRITICAL_SECTION](Files-arch_8h#define-critical-section)** <br>Save and disable interrupts, restore on scope exit. Usage: CRITICAL_SECTION { ... }.  |


## Functions Documentation

### function irq_save

```cpp
static inline uint32_t irq_save(
    void 
)
```

Save and disable interrupts, restore on scope exit. Usage: CRITICAL_SECTION { ... }. 

**Return**: The saved EFLAGS value before disabling interrupts 

### function irq_restore

```cpp
static void irq_restore(
    uint32_t flags
)
```

Restore interrupts to previous state. 

**Parameters**: 

  * **flags** The saved EFLAGS value to restore 


### function irq_restore_ptr

```cpp
static inline void irq_restore_ptr(
    const uint32_t * flags
)
```

Restore interrupts using a pointer to saved flags. 

**Parameters**: 

  * **flags** Pointer to the saved EFLAGS value to restore 


### function outb

```cpp
static inline void outb(
    uint16_t port,
    uint8_t val
)
```

Write a byte to the specified port. 

**Parameters**: 

  * **port** The port to write to 
  * **val** The byte value to write 


### function inb

```cpp
static inline uint8_t inb(
    uint16_t port
)
```

Read a byte from the specified port. 

**Parameters**: 

  * **port** The port to read from 


**Return**: The byte value read from the port 

### function outw

```cpp
static inline void outw(
    uint16_t port,
    uint16_t val
)
```

Write a word to the specified port. 

**Parameters**: 

  * **port** The port to write to 
  * **val** The word value to write 


### function inw

```cpp
static inline uint16_t inw(
    uint16_t port
)
```

Read a word from the specified port. 

**Parameters**: 

  * **port** The port to read from 


**Return**: The word value read from the port 

### function outl

```cpp
static inline void outl(
    uint16_t port,
    uint32_t val
)
```

Write a double word to the specified port. 

**Parameters**: 

  * **port** The port to write to 
  * **val** The double word value to write 


### function inl

```cpp
static inline uint32_t inl(
    uint16_t port
)
```

Read a double word from the specified port. 

**Parameters**: 

  * **port** The port to read from 


**Return**: The double word value read from the port 

### function io_wait

```cpp
static inline void io_wait(
    void 
)
```

I/O wait by writing to an unused port. 

### function cli

```cpp
static inline void cli(
    void 
)
```

Clear interrupts. 

### function sti

```cpp
static inline void sti(
    void 
)
```

Set interrupts. 

### function hlt

```cpp
static inline void hlt(
    void 
)
```

Halt CPU until next interrupt. 

### function read_eflags

```cpp
static inline uint32_t read_eflags(
    void 
)
```

Read and write EFLAGS and control registers. 

### function write_eflags

```cpp
static inline void write_eflags(
    uint32_t eflags
)
```

Write to EFLAGS register. 

**Parameters**: 

  * **eflags** The value to write to EFLAGS 


### function read_cr0

```cpp
static inline uint32_t read_cr0(
    void 
)
```

Read and write control registers CR0, CR2, and CR3. 

**Return**: The cr0 value 

### function write_cr0

```cpp
static inline void write_cr0(
    uint32_t val
)
```

Write to control register CR0. 

**Parameters**: 

  * **val** The value to write to CR0 


### function read_cr2

```cpp
static inline uint32_t read_cr2(
    void 
)
```

Read control register CR2. 

**Return**: The value of CR2 

### function read_cr3

```cpp
static inline uint32_t read_cr3(
    void 
)
```

Read and write control register CR3. 

**Return**: The value of CR3 

### function write_cr3

```cpp
static inline void write_cr3(
    uint32_t val
)
```

Write to control register CR3. 

**Parameters**: 

  * **val** The value to write to CR3 


### function invlpg

```cpp
static inline void invlpg(
    uint32_t addr
)
```

Invalidate a page in the TLB. 

**Parameters**: 

  * **addr** The address of the page to invalidate 


### function arch_get_registers

```cpp
static inline void arch_get_registers(
    uint32_t * eax,
    uint32_t * ebx,
    uint32_t * ecx,
    uint32_t * edx,
    uint32_t * esi,
    uint32_t * edi,
    uint32_t * ebp,
    uint32_t * esp,
    uint32_t * eip
)
```

Get the current values of CPU registers. 

**Parameters**: 

  * **eax** Pointer to store EAX value 
  * **ebx** Pointer to store EBX value 
  * **ecx** Pointer to store ECX value 
  * **edx** Pointer to store EDX value 
  * **esi** Pointer to store ESI value 
  * **edi** Pointer to store EDI value 
  * **ebp** Pointer to store EBP value 
  * **esp** Pointer to store ESP value 
  * **eip** Pointer to store EIP value 




## Macros Documentation

### define CRITICAL_SECTION

```cpp
#define CRITICAL_SECTION     for (uint32_t _irq_flags_ = irq_save(), _irq_once_ = 1; \
         _irq_once_;                                        \
         irq_restore(_irq_flags_), _irq_once_ = 0)          \
        for (; _irq_once_; _irq_once_ = 0)
```

Save and disable interrupts, restore on scope exit. Usage: CRITICAL_SECTION { ... }. 

Implemented as two nested for-loops so that a `break` inside the body exits the inner loop while the outer loop's post-expression still runs [irq_restore()](Files-arch_8h#function-irq-restore). A single-loop version would skip the post-expression on `break`, leaving interrupts permanently disabled.

Note: `return`/`goto` out of the block still bypasses the restore — use `break` to leave a CRITICAL_SECTION early. 


## Source code

```cpp
#ifndef ARCH_I686_H
#define ARCH_I686_H

#include "../../../shared/types.h"
#include "../../../shared/asm.h"

static inline uint32_t irq_save(void)
{
    uint32_t flags;
    ASM_V("pushfl; popl %0; cli" : "=r"(flags));
    return flags;
}

static void irq_restore(uint32_t flags)
{
    ASM_V("pushl %0; popfl" : : "r"(flags) : "memory", "cc");
}

static inline void irq_restore_ptr(const uint32_t* flags)
{
    irq_restore(*flags);
}

#define CRITICAL_SECTION                                    \
    for (uint32_t _irq_flags_ = irq_save(), _irq_once_ = 1; \
         _irq_once_;                                        \
         irq_restore(_irq_flags_), _irq_once_ = 0)          \
        for (; _irq_once_; _irq_once_ = 0)

static inline void outb(uint16_t port, uint8_t val)
{
    ASM_V("outb %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint8_t inb(uint16_t port)
{
    uint8_t ret;
    ASM_V("inb %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

static inline void outw(uint16_t port, uint16_t val)
{
    ASM_V("outw %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint16_t inw(uint16_t port)
{
    uint16_t ret;
    ASM_V("inw %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

static inline void outl(uint16_t port, uint32_t val)
{
    ASM_V("outl %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint32_t inl(uint16_t port)
{
    uint32_t ret;
    ASM_V("inl %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

static inline void io_wait(void)
{
    outb(0x80, 0);
}

static inline void cli(void) { ASM_V("cli"); }

static inline void sti(void) { ASM_V("sti"); }

static inline void hlt(void) { ASM_V("hlt"); }

static inline uint32_t read_eflags(void)
{
    uint32_t eflags;
    ASM_V("pushfl; popl %0" : "=r"(eflags));
    return eflags;
}

static inline void write_eflags(uint32_t eflags)
{
    ASM_V("pushl %0; popfl" : : "r"(eflags));
}

static inline uint32_t read_cr0(void)
{
    uint32_t val;
    ASM_V("mov %%cr0, %0" : "=r"(val));
    return val;
}

static inline void write_cr0(uint32_t val)
{
    ASM_V("mov %0, %%cr0" : : "r"(val));
}

static inline uint32_t read_cr2(void)
{
    uint32_t val;
    ASM_V("mov %%cr2, %0" : "=r"(val));
    return val;
}

static inline uint32_t read_cr3(void)
{
    uint32_t val;
    ASM_V("mov %%cr3, %0" : "=r"(val));
    return val;
}

static inline void write_cr3(uint32_t val)
{
    ASM_V("mov %0, %%cr3" : : "r"(val));
}

static inline void invlpg(uint32_t addr)
{
    ASM_V("invlpg (%0)" : : "r"(addr) : "memory");
}

static inline void arch_get_registers(uint32_t* eax, uint32_t* ebx, uint32_t* ecx,
                                      uint32_t* edx, uint32_t* esi, uint32_t* edi,
                                      uint32_t* ebp, uint32_t* esp, uint32_t* eip)
{
    //save reg to prevent clobbing
    ASM_V("movl %%eax, %0" : "=m"(*eax));
    ASM_V("movl %%ebx, %0" : "=m"(*ebx));
    ASM_V("movl %%ecx, %0" : "=m"(*ecx));
    ASM_V("movl %%edx, %0" : "=m"(*edx));
    ASM_V("movl %%esi, %0" : "=m"(*esi));
    ASM_V("movl %%edi, %0" : "=m"(*edi));
    ASM_V("movl %%ebp, %0" : "=m"(*ebp));
    ASM_V("movl %%esp, %0" : "=m"(*esp));

    //intr ptr
    ASM_V(
        "call 1f\n"
        "1: popl %%eax\n"
        "movl %%eax, %0"
        : "=m"(*eip)
        :
        : "eax"
    );
}

#endif
```


-------------------------------

Updated on 2026-09-06 at 11:14:28 +0000
