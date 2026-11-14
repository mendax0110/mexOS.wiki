---
title: kernel/sysmon/sysmon.h

---

# kernel/sysmon/sysmon.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[memory_stats_t](Classes/structmemory__stats__t)** <br>Memory statistics structure.  |
| struct | **[cpu_stats_t](Classes/structcpu__stats__t)** <br>CPU statistics structure.  |
| struct | **[process_stats_t](Classes/structprocess__stats__t)** <br>Process statistics structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[sysmon_init](Files/sysmon_8h#function-sysmon-init)**(void )<br>Initialize system monitoring subsystem.  |
| void | **[sysmon_get_memory_stats](Files/sysmon_8h#function-sysmon-get-memory-stats)**([memory_stats_t](Classes/structmemory__stats__t) * stats)<br>Get current memory statistics.  |
| void | **[sysmon_get_cpu_stats](Files/sysmon_8h#function-sysmon-get-cpu-stats)**([cpu_stats_t](Classes/structcpu__stats__t) * stats)<br>Get current CPU statistics.  |
| void | **[sysmon_get_process_stats](Files/sysmon_8h#function-sysmon-get-process-stats)**([process_stats_t](Classes/structprocess__stats__t) * stats)<br>Get current process statistics.  |
| void | **[sysmon_print_summary](Files/sysmon_8h#function-sysmon-print-summary)**(void )<br>Print system summary to console.  |
| void | **[sysmon_update](Files/sysmon_8h#function-sysmon-update)**(void )<br>Update monitoring statistics (called periodically).  |


## Functions Documentation

### function sysmon_init

```cpp
void sysmon_init(
    void 
)
```

Initialize system monitoring subsystem. 

### function sysmon_get_memory_stats

```cpp
void sysmon_get_memory_stats(
    memory_stats_t * stats
)
```

Get current memory statistics. 

**Parameters**: 

  * **stats** Pointer to [memory_stats_t](Classes/structmemory__stats__t) structure to fill 


### function sysmon_get_cpu_stats

```cpp
void sysmon_get_cpu_stats(
    cpu_stats_t * stats
)
```

Get current CPU statistics. 

**Parameters**: 

  * **stats** Pointer to [cpu_stats_t](Classes/structcpu__stats__t) structure to fill 


### function sysmon_get_process_stats

```cpp
void sysmon_get_process_stats(
    process_stats_t * stats
)
```

Get current process statistics. 

**Parameters**: 

  * **stats** Pointer to [process_stats_t](Classes/structprocess__stats__t) structure to fill 


### function sysmon_print_summary

```cpp
void sysmon_print_summary(
    void 
)
```

Print system summary to console. 

### function sysmon_update

```cpp
void sysmon_update(
    void 
)
```

Update monitoring statistics (called periodically). 



## Source code

```cpp
#ifndef KERNEL_SYSMON_H
#define KERNEL_SYSMON_H

#include "../../shared/types.h"

typedef struct memory_stats
{
    uint32_t total_memory;
    uint32_t used_memory;
    uint32_t free_memory;
    uint32_t kernel_memory;
} memory_stats_t;

typedef struct cpu_stats
{
    uint32_t uptime_ticks;
    uint32_t idle_ticks;
    uint32_t kernel_ticks;
    uint32_t usage_percent;
} cpu_stats_t;

typedef struct process_stats
{
    uint32_t total_processes;
    uint32_t running_processes;
    uint32_t blocked_processes;
    uint32_t zombie_processes;
} process_stats_t;

void sysmon_init(void);

void sysmon_get_memory_stats(memory_stats_t* stats);

void sysmon_get_cpu_stats(cpu_stats_t* stats);

void sysmon_get_process_stats(process_stats_t* stats);

void sysmon_print_summary(void);

void sysmon_update(void);

#endif
```


-------------------------------

Updated on 2026-11-14 at 13:01:26 +0000
