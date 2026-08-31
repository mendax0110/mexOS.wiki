---
title: kernel/sched/timer.h

---

# kernel/sched/timer.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[timer_init](Files/timer_8h#function-timer-init)**(uint32_t frequency)<br>Initialize the system timer.  |
| uint32_t | **[timer_get_ticks](Files/timer_8h#function-timer-get-ticks)**(void )<br>Get the number of timer ticks since boot.  |
| uint32_t | **[timer_get_seconds](Files/timer_8h#function-timer-get-seconds)**(void )<br>Get the number of seconds since boot.  |
| uint32_t | **[timer_get_minutes](Files/timer_8h#function-timer-get-minutes)**(void )<br>Get the number of minutes since boot.  |
| uint32_t | **[timer_get_hours](Files/timer_8h#function-timer-get-hours)**(void )<br>Get the number of hours since boot.  |
| void | **[timer_wait](Files/timer_8h#function-timer-wait)**(uint32_t ticks)<br>Wait for a specified number of timer ticks.  |
| void | **[timer_disable](Files/timer_8h#function-timer-disable)**(void )<br>Disable the system timer.  |


## Functions Documentation

### function timer_init

```cpp
void timer_init(
    uint32_t frequency
)
```

Initialize the system timer. 

**Parameters**: 

  * **frequency** The frequency in Hz 


### function timer_get_ticks

```cpp
uint32_t timer_get_ticks(
    void 
)
```

Get the number of timer ticks since boot. 

**Return**: The number of ticks 

### function timer_get_seconds

```cpp
uint32_t timer_get_seconds(
    void 
)
```

Get the number of seconds since boot. 

**Return**: The number of seconds 

### function timer_get_minutes

```cpp
uint32_t timer_get_minutes(
    void 
)
```

Get the number of minutes since boot. 

**Return**: The number of minutes 

### function timer_get_hours

```cpp
uint32_t timer_get_hours(
    void 
)
```

Get the number of hours since boot. 

**Return**: The number of hours 

### function timer_wait

```cpp
void timer_wait(
    uint32_t ticks
)
```

Wait for a specified number of timer ticks. 

**Parameters**: 

  * **ticks** The number of ticks to wait 


### function timer_disable

```cpp
void timer_disable(
    void 
)
```

Disable the system timer. 



## Source code

```cpp
#ifndef KERNEL_TIMER_H
#define KERNEL_TIMER_H

#include "../../shared/types.h"

void timer_init(uint32_t frequency);

uint32_t timer_get_ticks(void);

uint32_t timer_get_seconds(void);

uint32_t timer_get_minutes(void);

uint32_t timer_get_hours(void);

void timer_wait(uint32_t ticks);

void timer_disable(void);

#endif
```


-------------------------------

Updated on 2026-08-31 at 17:33:48 +0000
