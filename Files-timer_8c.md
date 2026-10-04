---
title: kernel/sched/timer.c

---

# kernel/sched/timer.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[timer_callback](Files-timer_8c#function-timer-callback)**(struct [registers](Classes-structregisters) * regs) |
| void | **[timer_init](Files-timer_8c#function-timer-init)**(uint32_t frequency)<br>Initialize the system timer.  |
| uint32_t | **[timer_get_ticks](Files-timer_8c#function-timer-get-ticks)**(void )<br>Get the number of timer ticks since boot.  |
| void | **[timer_wait](Files-timer_8c#function-timer-wait)**(uint32_t ticks)<br>Wait for a specified number of timer ticks.  |
| uint32_t | **[timer_get_seconds](Files-timer_8c#function-timer-get-seconds)**(void )<br>Get the number of seconds since boot.  |
| uint32_t | **[timer_get_minutes](Files-timer_8c#function-timer-get-minutes)**(void )<br>Get the number of minutes since boot.  |
| uint32_t | **[timer_get_hours](Files-timer_8c#function-timer-get-hours)**(void )<br>Get the number of hours since boot.  |
| void | **[timer_disable](Files-timer_8c#function-timer-disable)**(void )<br>Disable the system timer.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| volatile uint32_t | **[tick_count](Files-timer_8c#variable-tick-count)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[PIT_FREQ](Files-timer_8c#define-pit-freq)**  |
|  | **[PIT_CHANNEL0_DATA](Files-timer_8c#define-pit-channel0-data)**  |
|  | **[PIT_COMMAND](Files-timer_8c#define-pit-command)**  |
|  | **[PIT_MODE](Files-timer_8c#define-pit-mode)**  |
|  | **[PIT_DISABLE](Files-timer_8c#define-pit-disable)**  |


## Functions Documentation

### function timer_callback

```cpp
static void timer_callback(
    struct registers * regs
)
```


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

### function timer_wait

```cpp
void timer_wait(
    uint32_t ticks
)
```

Wait for a specified number of timer ticks. 

**Parameters**: 

  * **ticks** The number of ticks to wait 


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

### function timer_disable

```cpp
void timer_disable(
    void 
)
```

Disable the system timer. 


## Attributes Documentation

### variable tick_count

```cpp
static volatile uint32_t tick_count = 0;
```



## Macros Documentation

### define PIT_FREQ

```cpp
#define PIT_FREQ 1193180
```


### define PIT_CHANNEL0_DATA

```cpp
#define PIT_CHANNEL0_DATA 0x40
```


### define PIT_COMMAND

```cpp
#define PIT_COMMAND 0x43
```


### define PIT_MODE

```cpp
#define PIT_MODE 0x36
```


### define PIT_DISABLE

```cpp
#define PIT_DISABLE 0x30
```


## Source code

```cpp
#include "timer.h"
#include "arch/i686/arch.h"
#include "arch/i686/idt.h"
#include "sched/sched.h"

#define PIT_FREQ 1193180
#define PIT_CHANNEL0_DATA 0x40
#define PIT_COMMAND 0x43
#define PIT_MODE 0x36
#define PIT_DISABLE 0x30

static volatile uint32_t tick_count = 0;

static void timer_callback(struct registers* regs)
{
    UNUSED(regs, "handle regsisters properly in callback");
    tick_count++;
    sched_tick();
}

void timer_init(const uint32_t frequency)
{
    register_interrupt_handler(32, timer_callback);

    const uint32_t divisor = PIT_FREQ / frequency;
    outb(PIT_COMMAND, PIT_MODE);
    outb(PIT_CHANNEL0_DATA, (uint8_t)(divisor & 0xFF));
    outb(PIT_CHANNEL0_DATA, (uint8_t)((divisor >> 8) & 0xFF));
}

uint32_t timer_get_ticks(void)
{
    return tick_count;
}

void timer_wait(const uint32_t ticks)
{
    const uint32_t end = tick_count + ticks;
    while (tick_count < end)
    {
        hlt();
    }
}

uint32_t timer_get_seconds(void)
{
    return tick_count / 100;
}

uint32_t timer_get_minutes(void)
{
    return timer_get_seconds() / 60;
}

uint32_t timer_get_hours(void)
{
    return timer_get_minutes() / 60;
}

void timer_disable(void)
{
    outb(PIT_COMMAND, PIT_DISABLE);
}
```


-------------------------------

Updated on 2026-10-04 at 09:05:04 +0000
