---
title: kernel/arch/i686/idt.h

---

# kernel/arch/i686/idt.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[idt_entry](Classes/structidt__entry)** <br>IDT entry structure.  |
| struct | **[idt_ptr](Classes/structidt__ptr)** <br>IDT pointer structure.  |
| struct | **[registers](Classes/structregisters)** <br>CPU registers structure pushed onto the stack on interrupt.  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef void(*)(struct registers *) | **[isr_handler_t](Files/idt_8h#typedef-isr-handler-t)** <br>ISR handler function pointer type.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[idt_init](Files/idt_8h#function-idt-init)**(void )<br>Initialize the IDT.  |
| void | **[idt_set_gate](Files/idt_8h#function-idt-set-gate)**(uint8_t num, uint32_t base, uint16_t sel, uint8_t flags)<br>Set an entry in the IDT.  |
| void | **[register_interrupt_handler](Files/idt_8h#function-register-interrupt-handler)**(uint8_t n, [isr_handler_t](Files/idt_8h#typedef-isr-handler-t) handler)<br>Register an interrupt handler.  |
| void | **[isr0](Files/idt_8h#function-isr0)**(void )<br>ISR handler called from assembly.  |
| void | **[isr1](Files/idt_8h#function-isr1)**(void ) |
| void | **[isr2](Files/idt_8h#function-isr2)**(void ) |
| void | **[isr3](Files/idt_8h#function-isr3)**(void ) |
| void | **[isr4](Files/idt_8h#function-isr4)**(void ) |
| void | **[isr5](Files/idt_8h#function-isr5)**(void ) |
| void | **[isr6](Files/idt_8h#function-isr6)**(void ) |
| void | **[isr7](Files/idt_8h#function-isr7)**(void ) |
| void | **[isr8](Files/idt_8h#function-isr8)**(void ) |
| void | **[isr9](Files/idt_8h#function-isr9)**(void ) |
| void | **[isr10](Files/idt_8h#function-isr10)**(void ) |
| void | **[isr11](Files/idt_8h#function-isr11)**(void ) |
| void | **[isr12](Files/idt_8h#function-isr12)**(void ) |
| void | **[isr13](Files/idt_8h#function-isr13)**(void ) |
| void | **[isr14](Files/idt_8h#function-isr14)**(void ) |
| void | **[isr15](Files/idt_8h#function-isr15)**(void ) |
| void | **[isr16](Files/idt_8h#function-isr16)**(void ) |
| void | **[isr17](Files/idt_8h#function-isr17)**(void ) |
| void | **[isr18](Files/idt_8h#function-isr18)**(void ) |
| void | **[isr19](Files/idt_8h#function-isr19)**(void ) |
| void | **[isr20](Files/idt_8h#function-isr20)**(void ) |
| void | **[isr21](Files/idt_8h#function-isr21)**(void ) |
| void | **[isr22](Files/idt_8h#function-isr22)**(void ) |
| void | **[isr23](Files/idt_8h#function-isr23)**(void ) |
| void | **[isr24](Files/idt_8h#function-isr24)**(void ) |
| void | **[isr25](Files/idt_8h#function-isr25)**(void ) |
| void | **[isr26](Files/idt_8h#function-isr26)**(void ) |
| void | **[isr27](Files/idt_8h#function-isr27)**(void ) |
| void | **[isr28](Files/idt_8h#function-isr28)**(void ) |
| void | **[isr29](Files/idt_8h#function-isr29)**(void ) |
| void | **[isr30](Files/idt_8h#function-isr30)**(void ) |
| void | **[isr31](Files/idt_8h#function-isr31)**(void ) |
| void | **[irq0](Files/idt_8h#function-irq0)**(void )<br>IRQ handler called from assembly.  |
| void | **[irq1](Files/idt_8h#function-irq1)**(void ) |
| void | **[irq2](Files/idt_8h#function-irq2)**(void ) |
| void | **[irq3](Files/idt_8h#function-irq3)**(void ) |
| void | **[irq4](Files/idt_8h#function-irq4)**(void ) |
| void | **[irq5](Files/idt_8h#function-irq5)**(void ) |
| void | **[irq6](Files/idt_8h#function-irq6)**(void ) |
| void | **[irq7](Files/idt_8h#function-irq7)**(void ) |
| void | **[irq8](Files/idt_8h#function-irq8)**(void ) |
| void | **[irq9](Files/idt_8h#function-irq9)**(void ) |
| void | **[irq10](Files/idt_8h#function-irq10)**(void ) |
| void | **[irq11](Files/idt_8h#function-irq11)**(void ) |
| void | **[irq12](Files/idt_8h#function-irq12)**(void ) |
| void | **[irq13](Files/idt_8h#function-irq13)**(void ) |
| void | **[irq14](Files/idt_8h#function-irq14)**(void ) |
| void | **[irq15](Files/idt_8h#function-irq15)**(void ) |
| void | **[isr128](Files/idt_8h#function-isr128)**(void )<br>Syscall ISR handler called from assembly.  |
| void | **[idt_flush](Files/idt_8h#function-idt-flush)**(uint32_t )<br>Load the IDT [idt_ptr](Classes/structidt__ptr) The pointer to the IDT.  |
| void | **[isr_fork_resume](Files/idt_8h#function-isr-fork-resume)**(void )<br>Resume isr fork.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [idt_entry](Classes/structidt__entry) | **[PACKED](Files/idt_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PIC1_CMD](Files/idt_8h#define-pic1-cmd)** <br>8259A port addresses  |
|  | **[PIC1_DATA](Files/idt_8h#define-pic1-data)**  |
|  | **[PIC2_CMD](Files/idt_8h#define-pic2-cmd)**  |
|  | **[PIC2_DATA](Files/idt_8h#define-pic2-data)**  |
|  | **[PIC_ICW1_INIT](Files/idt_8h#define-pic-icw1-init)** <br>Initialization Control Words (ICW's).  |
|  | **[PIC_ICW1_ICW4](Files/idt_8h#define-pic-icw1-icw4)**  |
|  | **[PIC_ICW1](Files/idt_8h#define-pic-icw1)**  |
|  | **[PIC_ICW4_8086](Files/idt_8h#define-pic-icw4-8086)** <br>8086/88 (MCS-80/85) mode  |
|  | **[PIC1_VECTOR_OFFSET](Files/idt_8h#define-pic1-vector-offset)** <br>IRQ base vectors remappings.  |
|  | **[PIC2_VECTOR_OFFSET](Files/idt_8h#define-pic2-vector-offset)**  |
|  | **[PIC1_CASCADE_IR2](Files/idt_8h#define-pic1-cascade-ir2)** <br>Cascade Wirings.  |
|  | **[PIC2_CASCADE_ID](Files/idt_8h#define-pic2-cascade-id)**  |
|  | **[PIC_MASK_NONE](Files/idt_8h#define-pic-mask-none)** <br>Unmasks all IRQs.  |

## Types Documentation

### typedef isr_handler_t

```cpp
typedef void(* isr_handler_t) (struct registers *);
```

ISR handler function pointer type. 


## Functions Documentation

### function idt_init

```cpp
void idt_init(
    void 
)
```

Initialize the IDT. 

### function idt_set_gate

```cpp
void idt_set_gate(
    uint8_t num,
    uint32_t base,
    uint16_t sel,
    uint8_t flags
)
```

Set an entry in the IDT. 

**Parameters**: 

  * **num** The interrupt number 
  * **base** The base address of the ISR 
  * **sel** The code segment selector 
  * **flags** The flags for the IDT entry 


### function register_interrupt_handler

```cpp
void register_interrupt_handler(
    uint8_t n,
    isr_handler_t handler
)
```

Register an interrupt handler. 

**Parameters**: 

  * **n** The interrupt number 
  * **handler** The handler function 


### function isr0

```cpp
void isr0(
    void 
)
```

ISR handler called from assembly. 

### function isr1

```cpp
void isr1(
    void 
)
```


### function isr2

```cpp
void isr2(
    void 
)
```


### function isr3

```cpp
void isr3(
    void 
)
```


### function isr4

```cpp
void isr4(
    void 
)
```


### function isr5

```cpp
void isr5(
    void 
)
```


### function isr6

```cpp
void isr6(
    void 
)
```


### function isr7

```cpp
void isr7(
    void 
)
```


### function isr8

```cpp
void isr8(
    void 
)
```


### function isr9

```cpp
void isr9(
    void 
)
```


### function isr10

```cpp
void isr10(
    void 
)
```


### function isr11

```cpp
void isr11(
    void 
)
```


### function isr12

```cpp
void isr12(
    void 
)
```


### function isr13

```cpp
void isr13(
    void 
)
```


### function isr14

```cpp
void isr14(
    void 
)
```


### function isr15

```cpp
void isr15(
    void 
)
```


### function isr16

```cpp
void isr16(
    void 
)
```


### function isr17

```cpp
void isr17(
    void 
)
```


### function isr18

```cpp
void isr18(
    void 
)
```


### function isr19

```cpp
void isr19(
    void 
)
```


### function isr20

```cpp
void isr20(
    void 
)
```


### function isr21

```cpp
void isr21(
    void 
)
```


### function isr22

```cpp
void isr22(
    void 
)
```


### function isr23

```cpp
void isr23(
    void 
)
```


### function isr24

```cpp
void isr24(
    void 
)
```


### function isr25

```cpp
void isr25(
    void 
)
```


### function isr26

```cpp
void isr26(
    void 
)
```


### function isr27

```cpp
void isr27(
    void 
)
```


### function isr28

```cpp
void isr28(
    void 
)
```


### function isr29

```cpp
void isr29(
    void 
)
```


### function isr30

```cpp
void isr30(
    void 
)
```


### function isr31

```cpp
void isr31(
    void 
)
```


### function irq0

```cpp
void irq0(
    void 
)
```

IRQ handler called from assembly. 

### function irq1

```cpp
void irq1(
    void 
)
```


### function irq2

```cpp
void irq2(
    void 
)
```


### function irq3

```cpp
void irq3(
    void 
)
```


### function irq4

```cpp
void irq4(
    void 
)
```


### function irq5

```cpp
void irq5(
    void 
)
```


### function irq6

```cpp
void irq6(
    void 
)
```


### function irq7

```cpp
void irq7(
    void 
)
```


### function irq8

```cpp
void irq8(
    void 
)
```


### function irq9

```cpp
void irq9(
    void 
)
```


### function irq10

```cpp
void irq10(
    void 
)
```


### function irq11

```cpp
void irq11(
    void 
)
```


### function irq12

```cpp
void irq12(
    void 
)
```


### function irq13

```cpp
void irq13(
    void 
)
```


### function irq14

```cpp
void irq14(
    void 
)
```


### function irq15

```cpp
void irq15(
    void 
)
```


### function isr128

```cpp
void isr128(
    void 
)
```

Syscall ISR handler called from assembly. 

### function idt_flush

```cpp
void idt_flush(
    uint32_t 
)
```

Load the IDT [idt_ptr](Classes/structidt__ptr) The pointer to the IDT. 

### function isr_fork_resume

```cpp
void isr_fork_resume(
    void 
)
```

Resume isr fork. 


## Attributes Documentation

### variable PACKED

```cpp
struct idt_entry PACKED;
```



## Macros Documentation

### define PIC1_CMD

```cpp
#define PIC1_CMD 0x20
```

8259A port addresses 

### define PIC1_DATA

```cpp
#define PIC1_DATA 0x21
```


### define PIC2_CMD

```cpp
#define PIC2_CMD 0xA0
```


### define PIC2_DATA

```cpp
#define PIC2_DATA 0xA1
```


### define PIC_ICW1_INIT

```cpp
#define PIC_ICW1_INIT 0x10
```

Initialization Control Words (ICW's). 

### define PIC_ICW1_ICW4

```cpp
#define PIC_ICW1_ICW4 0x01
```


### define PIC_ICW1

```cpp
#define PIC_ICW1 (PIC_ICW1_INIT | PIC_ICW1_ICW4)
```


### define PIC_ICW4_8086

```cpp
#define PIC_ICW4_8086 0x01
```

8086/88 (MCS-80/85) mode 

### define PIC1_VECTOR_OFFSET

```cpp
#define PIC1_VECTOR_OFFSET 0x20
```

IRQ base vectors remappings. 

### define PIC2_VECTOR_OFFSET

```cpp
#define PIC2_VECTOR_OFFSET 0x28
```


### define PIC1_CASCADE_IR2

```cpp
#define PIC1_CASCADE_IR2 0x04
```

Cascade Wirings. 

### define PIC2_CASCADE_ID

```cpp
#define PIC2_CASCADE_ID 0x02
```


### define PIC_MASK_NONE

```cpp
#define PIC_MASK_NONE 0x00
```

Unmasks all IRQs. 

## Source code

```cpp
#ifndef KERNEL_IDT_H
#define KERNEL_IDT_H

#include "../../../shared/types.h"

#define PIC1_CMD 0x20
#define PIC1_DATA 0x21
#define PIC2_CMD 0xA0
#define PIC2_DATA 0xA1

#define PIC_ICW1_INIT 0x10
#define PIC_ICW1_ICW4 0x01
#define PIC_ICW1 (PIC_ICW1_INIT | PIC_ICW1_ICW4)

#define PIC_ICW4_8086 0x01

#define PIC1_VECTOR_OFFSET 0x20
#define PIC2_VECTOR_OFFSET 0x28

#define PIC1_CASCADE_IR2 0x04
#define PIC2_CASCADE_ID 0x02

#define PIC_MASK_NONE 0x00

struct idt_entry
{
    uint16_t base_lo;
    uint16_t sel;
    uint8_t  always0;
    uint8_t  flags;
    uint16_t base_hi;
} PACKED;

struct idt_ptr
{
    uint16_t limit;
    uint32_t base;
} PACKED;

struct registers
{
    uint32_t ds;
    uint32_t edi, esi, ebp, esp, ebx, edx, ecx, eax;
    uint32_t int_no, err_code;
    uint32_t eip, cs, eflags, useresp, ss;
} PACKED;

typedef void (*isr_handler_t)(struct registers*);

void idt_init(void);

void idt_set_gate(uint8_t num, uint32_t base, uint16_t sel, uint8_t flags);

void register_interrupt_handler(uint8_t n, isr_handler_t handler);

extern void isr0(void);
extern void isr1(void);
extern void isr2(void);
extern void isr3(void);
extern void isr4(void);
extern void isr5(void);
extern void isr6(void);
extern void isr7(void);
extern void isr8(void);
extern void isr9(void);
extern void isr10(void);
extern void isr11(void);
extern void isr12(void);
extern void isr13(void);
extern void isr14(void);
extern void isr15(void);
extern void isr16(void);
extern void isr17(void);
extern void isr18(void);
extern void isr19(void);
extern void isr20(void);
extern void isr21(void);
extern void isr22(void);
extern void isr23(void);
extern void isr24(void);
extern void isr25(void);
extern void isr26(void);
extern void isr27(void);
extern void isr28(void);
extern void isr29(void);
extern void isr30(void);
extern void isr31(void);

extern void irq0(void);
extern void irq1(void);
extern void irq2(void);
extern void irq3(void);
extern void irq4(void);
extern void irq5(void);
extern void irq6(void);
extern void irq7(void);
extern void irq8(void);
extern void irq9(void);
extern void irq10(void);
extern void irq11(void);
extern void irq12(void);
extern void irq13(void);
extern void irq14(void);
extern void irq15(void);

extern void isr128(void);

extern void idt_flush(uint32_t);

extern void isr_fork_resume(void);

#endif
```


-------------------------------

Updated on 2026-10-26 at 13:31:59 +0000
