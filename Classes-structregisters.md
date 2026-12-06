---
title: registers
summary: CPU registers structure pushed onto the stack on interrupt. 

---

# registers



CPU registers structure pushed onto the stack on interrupt. 


`#include <idt.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[ds](Classes/structregisters#variable-ds)**  |
| uint32_t | **[edi](Classes/structregisters#variable-edi)**  |
| uint32_t | **[esi](Classes/structregisters#variable-esi)**  |
| uint32_t | **[ebp](Classes/structregisters#variable-ebp)**  |
| uint32_t | **[esp](Classes/structregisters#variable-esp)**  |
| uint32_t | **[ebx](Classes/structregisters#variable-ebx)**  |
| uint32_t | **[edx](Classes/structregisters#variable-edx)**  |
| uint32_t | **[ecx](Classes/structregisters#variable-ecx)**  |
| uint32_t | **[eax](Classes/structregisters#variable-eax)**  |
| uint32_t | **[int_no](Classes/structregisters#variable-int-no)**  |
| uint32_t | **[err_code](Classes/structregisters#variable-err-code)**  |
| uint32_t | **[eip](Classes/structregisters#variable-eip)**  |
| uint32_t | **[cs](Classes/structregisters#variable-cs)**  |
| uint32_t | **[eflags](Classes/structregisters#variable-eflags)**  |
| uint32_t | **[useresp](Classes/structregisters#variable-useresp)**  |
| uint32_t | **[ss](Classes/structregisters#variable-ss)**  |

## Public Attributes Documentation

### variable ds

```cpp
uint32_t ds;
```


### variable edi

```cpp
uint32_t edi;
```


### variable esi

```cpp
uint32_t esi;
```


### variable ebp

```cpp
uint32_t ebp;
```


### variable esp

```cpp
uint32_t esp;
```


### variable ebx

```cpp
uint32_t ebx;
```


### variable edx

```cpp
uint32_t edx;
```


### variable ecx

```cpp
uint32_t ecx;
```


### variable eax

```cpp
uint32_t eax;
```


### variable int_no

```cpp
uint32_t int_no;
```


### variable err_code

```cpp
uint32_t err_code;
```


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


### variable useresp

```cpp
uint32_t useresp;
```


### variable ss

```cpp
uint32_t ss;
```


-------------------------------

Updated on 2026-12-06 at 13:32:59 +0000