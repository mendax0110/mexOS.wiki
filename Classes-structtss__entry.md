---
title: tss_entry
summary: TSS entry structure. 

---

# tss_entry



TSS entry structure. 


`#include <gdt.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[prev_tss](Classes-structtss__entry#variable-prev-tss)**  |
| uint32_t | **[esp0](Classes-structtss__entry#variable-esp0)**  |
| uint32_t | **[ss0](Classes-structtss__entry#variable-ss0)**  |
| uint32_t | **[esp1](Classes-structtss__entry#variable-esp1)**  |
| uint32_t | **[ss1](Classes-structtss__entry#variable-ss1)**  |
| uint32_t | **[esp2](Classes-structtss__entry#variable-esp2)**  |
| uint32_t | **[ss2](Classes-structtss__entry#variable-ss2)**  |
| uint32_t | **[cr3](Classes-structtss__entry#variable-cr3)**  |
| uint32_t | **[eip](Classes-structtss__entry#variable-eip)**  |
| uint32_t | **[eflags](Classes-structtss__entry#variable-eflags)**  |
| uint32_t | **[eax](Classes-structtss__entry#variable-eax)**  |
| uint32_t | **[ecx](Classes-structtss__entry#variable-ecx)**  |
| uint32_t | **[edx](Classes-structtss__entry#variable-edx)**  |
| uint32_t | **[ebx](Classes-structtss__entry#variable-ebx)**  |
| uint32_t | **[esp](Classes-structtss__entry#variable-esp)**  |
| uint32_t | **[ebp](Classes-structtss__entry#variable-ebp)**  |
| uint32_t | **[esi](Classes-structtss__entry#variable-esi)**  |
| uint32_t | **[edi](Classes-structtss__entry#variable-edi)**  |
| uint32_t | **[es](Classes-structtss__entry#variable-es)**  |
| uint32_t | **[cs](Classes-structtss__entry#variable-cs)**  |
| uint32_t | **[ss](Classes-structtss__entry#variable-ss)**  |
| uint32_t | **[ds](Classes-structtss__entry#variable-ds)**  |
| uint32_t | **[fs](Classes-structtss__entry#variable-fs)**  |
| uint32_t | **[gs](Classes-structtss__entry#variable-gs)**  |
| uint32_t | **[ldt](Classes-structtss__entry#variable-ldt)**  |
| uint16_t | **[trap](Classes-structtss__entry#variable-trap)**  |
| uint16_t | **[iomap_base](Classes-structtss__entry#variable-iomap-base)**  |

## Public Attributes Documentation

### variable prev_tss

```cpp
uint32_t prev_tss;
```


### variable esp0

```cpp
uint32_t esp0;
```


### variable ss0

```cpp
uint32_t ss0;
```


### variable esp1

```cpp
uint32_t esp1;
```


### variable ss1

```cpp
uint32_t ss1;
```


### variable esp2

```cpp
uint32_t esp2;
```


### variable ss2

```cpp
uint32_t ss2;
```


### variable cr3

```cpp
uint32_t cr3;
```


### variable eip

```cpp
uint32_t eip;
```


### variable eflags

```cpp
uint32_t eflags;
```


### variable eax

```cpp
uint32_t eax;
```


### variable ecx

```cpp
uint32_t ecx;
```


### variable edx

```cpp
uint32_t edx;
```


### variable ebx

```cpp
uint32_t ebx;
```


### variable esp

```cpp
uint32_t esp;
```


### variable ebp

```cpp
uint32_t ebp;
```


### variable esi

```cpp
uint32_t esi;
```


### variable edi

```cpp
uint32_t edi;
```


### variable es

```cpp
uint32_t es;
```


### variable cs

```cpp
uint32_t cs;
```


### variable ss

```cpp
uint32_t ss;
```


### variable ds

```cpp
uint32_t ds;
```


### variable fs

```cpp
uint32_t fs;
```


### variable gs

```cpp
uint32_t gs;
```


### variable ldt

```cpp
uint32_t ldt;
```


### variable trap

```cpp
uint16_t trap;
```


### variable iomap_base

```cpp
uint16_t iomap_base;
```


-------------------------------

Updated on 2026-09-25 at 15:14:33 +0000