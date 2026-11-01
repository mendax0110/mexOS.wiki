---
title: kernel/include/config.h

---

# kernel/include/config.h



## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[KERNEL_STACK_SIZE](Files/config_8h#define-kernel-stack-size)** <br>Kernel configuration constants.  |
|  | **[USER_STACK_SIZE](Files/config_8h#define-user-stack-size)**  |
|  | **[USER_HEAP_BASE](Files/config_8h#define-user-heap-base)**  |
|  | **[USER_HEAP_LIMIT](Files/config_8h#define-user-heap-limit)**  |
|  | **[MAX_PROCESSES](Files/config_8h#define-max-processes)**  |
|  | **[MAX_THREADS](Files/config_8h#define-max-threads)**  |
|  | **[MAX_PORTS](Files/config_8h#define-max-ports)**  |
|  | **[MAX_MSG_SIZE](Files/config_8h#define-max-msg-size)**  |
|  | **[TICK_FREQUENCY_HZ](Files/config_8h#define-tick-frequency-hz)**  |
|  | **[KERNEL_CS](Files/config_8h#define-kernel-cs)**  |
|  | **[KERNEL_DS](Files/config_8h#define-kernel-ds)**  |
|  | **[TSS_SEL](Files/config_8h#define-tss-sel)**  |
|  | **[USER_CS](Files/config_8h#define-user-cs)**  |
|  | **[USER_DS](Files/config_8h#define-user-ds)**  |
|  | **[TSS_SEG](Files/config_8h#define-tss-seg)**  |
|  | **[KERNEL_HEAP_START](Files/config_8h#define-kernel-heap-start)**  |
|  | **[KERNEL_HEAP_SIZE](Files/config_8h#define-kernel-heap-size)**  |
|  | **[DEADCODE_MAGIC](Files/config_8h#define-deadcode-magic)**  |
|  | **[FXSAVE_AREA_SIZE](Files/config_8h#define-fxsave-area-size)**  |
|  | **[FXSAVE_AREA_ALIGNMENT](Files/config_8h#define-fxsave-area-alignment)**  |
|  | **[FCW_DEFAULT](Files/config_8h#define-fcw-default)**  |
|  | **[MXCSR_DEFAULT](Files/config_8h#define-mxcsr-default)**  |




## Macros Documentation

### define KERNEL_STACK_SIZE

```cpp
#define KERNEL_STACK_SIZE CONFIG_KERNEL_STACK_SIZE
```

Kernel configuration constants. 

### define USER_STACK_SIZE

```cpp
#define USER_STACK_SIZE CONFIG_USER_STACK_SIZE
```


### define USER_HEAP_BASE

```cpp
#define USER_HEAP_BASE 0x40000000U
```


### define USER_HEAP_LIMIT

```cpp
#define USER_HEAP_LIMIT 0xB0000000U
```


### define MAX_PROCESSES

```cpp
#define MAX_PROCESSES 64
```


### define MAX_THREADS

```cpp
#define MAX_THREADS 256
```


### define MAX_PORTS

```cpp
#define MAX_PORTS CONFIG_MAX_PORTS
```


### define MAX_MSG_SIZE

```cpp
#define MAX_MSG_SIZE 256
```


### define TICK_FREQUENCY_HZ

```cpp
#define TICK_FREQUENCY_HZ CONFIG_TICK_FREQUENCY_HZ
```


### define KERNEL_CS

```cpp
#define KERNEL_CS 0x08
```


### define KERNEL_DS

```cpp
#define KERNEL_DS 0x10
```


### define TSS_SEL

```cpp
#define TSS_SEL 0x2B
```


### define USER_CS

```cpp
#define USER_CS 0x1B
```


### define USER_DS

```cpp
#define USER_DS 0x23
```


### define TSS_SEG

```cpp
#define TSS_SEG 0x28
```


### define KERNEL_HEAP_START

```cpp
#define KERNEL_HEAP_START 0x00400000
```


### define KERNEL_HEAP_SIZE

```cpp
#define KERNEL_HEAP_SIZE CONFIG_KERNEL_HEAP_SIZE
```


### define DEADCODE_MAGIC

```cpp
#define DEADCODE_MAGIC 0xDEADC0DE
```


### define FXSAVE_AREA_SIZE

```cpp
#define FXSAVE_AREA_SIZE 512
```


### define FXSAVE_AREA_ALIGNMENT

```cpp
#define FXSAVE_AREA_ALIGNMENT 16
```


### define FCW_DEFAULT

```cpp
#define FCW_DEFAULT 0x037F
```


### define MXCSR_DEFAULT

```cpp
#define MXCSR_DEFAULT 0x1F80
```


## Source code

```cpp
#ifndef KERNEL_CONFIG_H
#define KERNEL_CONFIG_H

#include "mexos/autoconf.h"

#define KERNEL_STACK_SIZE   CONFIG_KERNEL_STACK_SIZE
#define USER_STACK_SIZE     CONFIG_USER_STACK_SIZE
#define USER_HEAP_BASE      0x40000000U
#define USER_HEAP_LIMIT     0xB0000000U
#define MAX_PROCESSES       64
#define MAX_THREADS         256
#define MAX_PORTS           CONFIG_MAX_PORTS
#define MAX_MSG_SIZE        256
#define TICK_FREQUENCY_HZ   CONFIG_TICK_FREQUENCY_HZ

#define KERNEL_CS           0x08
#define KERNEL_DS           0x10
#define TSS_SEL             0x2B
#define USER_CS             0x1B
#define USER_DS             0x23
#define TSS_SEG             0x28

#define KERNEL_HEAP_START   0x00400000
#define KERNEL_HEAP_SIZE    CONFIG_KERNEL_HEAP_SIZE

#define DEADCODE_MAGIC 0xDEADC0DE

#define FXSAVE_AREA_SIZE 512
#define FXSAVE_AREA_ALIGNMENT 16

#define FCW_DEFAULT 0x037F
#define MXCSR_DEFAULT 0x1F80

#endif
```


-------------------------------

Updated on 2026-11-01 at 09:59:14 +0000
