---
title: iret_frame
summary: Interrupt stack frame pushed by CPU on interrupt/exception. 

---

# iret_frame



Interrupt stack frame pushed by CPU on interrupt/exception.  [More...](#detailed-description)


`#include <sched.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[eip](Classes/structiret__frame#variable-eip)**  |
| uint32_t | **[cs](Classes/structiret__frame#variable-cs)**  |
| uint32_t | **[eflags](Classes/structiret__frame#variable-eflags)**  |
| uint32_t | **[esp](Classes/structiret__frame#variable-esp)**  |
| uint32_t | **[ss](Classes/structiret__frame#variable-ss)**  |

## Detailed Description

```cpp
struct iret_frame;
```

Interrupt stack frame pushed by CPU on interrupt/exception. 

Used for iret to user mode 

## Public Attributes Documentation

### variable eip

```cpp
uint32_t eip;
```


### variable cs

```cpp
uint32_t cs;
```


### variable eflags

```cpp
uint32_t eflags;
```


### variable esp

```cpp
uint32_t esp;
```


### variable ss

```cpp
uint32_t ss;
```


-------------------------------

Updated on 2026-12-06 at 13:28:10 +0000