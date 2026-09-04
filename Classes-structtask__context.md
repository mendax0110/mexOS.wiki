---
title: task_context
summary: Task context structure for context switching. 

---

# task_context



Task context structure for context switching.  [More...](#detailed-description)


`#include <sched.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[edi](Classes-structtask__context#variable-edi)**  |
| uint32_t | **[esi](Classes-structtask__context#variable-esi)**  |
| uint32_t | **[ebp](Classes-structtask__context#variable-ebp)**  |
| uint32_t | **[esp](Classes-structtask__context#variable-esp)**  |
| uint32_t | **[ebx](Classes-structtask__context#variable-ebx)**  |
| uint32_t | **[edx](Classes-structtask__context#variable-edx)**  |
| uint32_t | **[ecx](Classes-structtask__context#variable-ecx)**  |
| uint32_t | **[eax](Classes-structtask__context#variable-eax)**  |
| uint32_t | **[eip](Classes-structtask__context#variable-eip)**  |
| uint32_t | **[eflags](Classes-structtask__context#variable-eflags)**  |
| uint32_t | **[cr3](Classes-structtask__context#variable-cr3)**  |
| uint32_t | **[fxsave_area](Classes-structtask__context#variable-fxsave-area)**  |

## Detailed Description

```cpp
struct task_context;
```

Task context structure for context switching. 

Layout matches the stack frame pushed by switch_context 

## Public Attributes Documentation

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


### variable eip

```cpp
uint32_t eip;
```


### variable eflags

```cpp
uint32_t eflags;
```


### variable cr3

```cpp
uint32_t cr3;
```


### variable fxsave_area

```cpp
uint32_t fxsave_area;
```


-------------------------------

Updated on 2026-09-04 at 19:21:45 +0000