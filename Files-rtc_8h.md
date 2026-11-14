---
title: kernel/drivers/char/rtc.h

---

# kernel/drivers/char/rtc.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[rtc_time](Classes/structrtc__time)** <br>Date and time struct.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[rtc_init](Files/rtc_8h#function-rtc-init)**(void )<br>Init the RTC driiver.  |
| void | **[rtc_read_time](Files/rtc_8h#function-rtc-read-time)**(struct [rtc_time](Classes/structrtc__time) * time)<br>Read the current time from the RTC.  |
| void | **[rtc_write_time](Files/rtc_8h#function-rtc-write-time)**(struct [rtc_time](Classes/structrtc__time) * time)<br>Write the current time to the RTC.  |
| struct [rtc_time](Classes/structrtc__time) | **[rtc_get_timestamp](Files/rtc_8h#function-rtc-get-timestamp)**(void )<br>Get the current timestamp from the RTC.  |
| void | **[rtc_enable_periodic_interrupt](Files/rtc_8h#function-rtc-enable-periodic-interrupt)**(uint8_t rate)<br>Enable periodic interrupts from the RTC.  |
| void | **[rtc_disable_periodic_interrupt](Files/rtc_8h#function-rtc-disable-periodic-interrupt)**(void )<br>Disable periodic interrupts from the RTC.  |
| bool | **[rtc_is_updating](Files/rtc_8h#function-rtc-is-updating)**(void )<br>Check if the RTC is currently updating.  |
| uint32_t | **[rtc_get_ticks](Files/rtc_8h#function-rtc-get-ticks)**(void )<br>Get the number of ticks since the RTC was initialized.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [rtc_time](Classes/structrtc__time) | **[current_time](Files/rtc_8h#variable-current-time)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[RTC_PORT_INDEX](Files/rtc_8h#define-rtc-port-index)**  |
|  | **[RTC_PORT_DATA](Files/rtc_8h#define-rtc-port-data)**  |
|  | **[RTC_REG_SECONDS](Files/rtc_8h#define-rtc-reg-seconds)**  |
|  | **[RTC_REG_MINUTES](Files/rtc_8h#define-rtc-reg-minutes)**  |
|  | **[RTC_REG_HOURS](Files/rtc_8h#define-rtc-reg-hours)**  |
|  | **[RTC_REG_WEEKDAY](Files/rtc_8h#define-rtc-reg-weekday)**  |
|  | **[RTC_REG_DAY](Files/rtc_8h#define-rtc-reg-day)**  |
|  | **[RTC_REG_MONTH](Files/rtc_8h#define-rtc-reg-month)**  |
|  | **[RTC_REG_YEAR](Files/rtc_8h#define-rtc-reg-year)**  |
|  | **[RTC_REG_CENTURY](Files/rtc_8h#define-rtc-reg-century)**  |
|  | **[RTC_REG_STATUS_A](Files/rtc_8h#define-rtc-reg-status-a)**  |
|  | **[RTC_REG_STATUS_B](Files/rtc_8h#define-rtc-reg-status-b)**  |
|  | **[RTC_REG_STATUS_C](Files/rtc_8h#define-rtc-reg-status-c)**  |
|  | **[RTC_STATUS_B_24HOUR](Files/rtc_8h#define-rtc-status-b-24hour)**  |
|  | **[RTC_STATUS_B_BINARY](Files/rtc_8h#define-rtc-status-b-binary)**  |
|  | **[RTC_STATUS_B_PIE](Files/rtc_8h#define-rtc-status-b-pie)**  |
|  | **[RTC_STATUS_B_UIE](Files/rtc_8h#define-rtc-status-b-uie)**  |
|  | **[RTC_NMI_DISABLE](Files/rtc_8h#define-rtc-nmi-disable)**  |
|  | **[IO_DELAY_PORT](Files/rtc_8h#define-io-delay-port)**  |


## Functions Documentation

### function rtc_init

```cpp
void rtc_init(
    void 
)
```

Init the RTC driiver. 

### function rtc_read_time

```cpp
void rtc_read_time(
    struct rtc_time * time
)
```

Read the current time from the RTC. 

**Parameters**: 

  * **time** Pointer to [rtc_time](Classes/structrtc__time) struct to fill 


### function rtc_write_time

```cpp
void rtc_write_time(
    struct rtc_time * time
)
```

Write the current time to the RTC. 

**Parameters**: 

  * **time** Pointer to [rtc_time](Classes/structrtc__time) struct with time to set 


### function rtc_get_timestamp

```cpp
struct rtc_time rtc_get_timestamp(
    void 
)
```

Get the current timestamp from the RTC. 

**Return**: Current timestamp as struct [rtc_time](Classes/structrtc__time)

### function rtc_enable_periodic_interrupt

```cpp
void rtc_enable_periodic_interrupt(
    uint8_t rate
)
```

Enable periodic interrupts from the RTC. 

**Parameters**: 

  * **rate** Interrupt rate (0-15) 


### function rtc_disable_periodic_interrupt

```cpp
void rtc_disable_periodic_interrupt(
    void 
)
```

Disable periodic interrupts from the RTC. 

### function rtc_is_updating

```cpp
bool rtc_is_updating(
    void 
)
```

Check if the RTC is currently updating. 

**Return**: true if updating, false otherwise 

### function rtc_get_ticks

```cpp
uint32_t rtc_get_ticks(
    void 
)
```

Get the number of ticks since the RTC was initialized. 

**Return**: Number of ticks as uint32_t 


## Attributes Documentation

### variable current_time

```cpp
struct rtc_time current_time;
```



## Macros Documentation

### define RTC_PORT_INDEX

```cpp
#define RTC_PORT_INDEX 0x70
```


### define RTC_PORT_DATA

```cpp
#define RTC_PORT_DATA 0x71
```


### define RTC_REG_SECONDS

```cpp
#define RTC_REG_SECONDS 0x00
```


### define RTC_REG_MINUTES

```cpp
#define RTC_REG_MINUTES 0x02
```


### define RTC_REG_HOURS

```cpp
#define RTC_REG_HOURS 0x04
```


### define RTC_REG_WEEKDAY

```cpp
#define RTC_REG_WEEKDAY 0x06
```


### define RTC_REG_DAY

```cpp
#define RTC_REG_DAY 0x07
```


### define RTC_REG_MONTH

```cpp
#define RTC_REG_MONTH 0x08
```


### define RTC_REG_YEAR

```cpp
#define RTC_REG_YEAR 0x09
```


### define RTC_REG_CENTURY

```cpp
#define RTC_REG_CENTURY 0x32
```


### define RTC_REG_STATUS_A

```cpp
#define RTC_REG_STATUS_A 0x0A
```


### define RTC_REG_STATUS_B

```cpp
#define RTC_REG_STATUS_B 0x0B
```


### define RTC_REG_STATUS_C

```cpp
#define RTC_REG_STATUS_C 0x0C
```


### define RTC_STATUS_B_24HOUR

```cpp
#define RTC_STATUS_B_24HOUR 0x02
```


### define RTC_STATUS_B_BINARY

```cpp
#define RTC_STATUS_B_BINARY 0x04
```


### define RTC_STATUS_B_PIE

```cpp
#define RTC_STATUS_B_PIE 0x40
```


### define RTC_STATUS_B_UIE

```cpp
#define RTC_STATUS_B_UIE 0x10
```


### define RTC_NMI_DISABLE

```cpp
#define RTC_NMI_DISABLE 0x80
```


### define IO_DELAY_PORT

```cpp
#define IO_DELAY_PORT 0x80
```


## Source code

```cpp
#ifndef KERNEL_RTC_H
#define KERNEL_RTC_H

#include "../../../shared/types.h"

#define RTC_PORT_INDEX  0x70
#define RTC_PORT_DATA   0x71

#define RTC_REG_SECONDS        0x00
#define RTC_REG_MINUTES        0x02
#define RTC_REG_HOURS          0x04
#define RTC_REG_WEEKDAY        0x06
#define RTC_REG_DAY            0x07
#define RTC_REG_MONTH          0x08
#define RTC_REG_YEAR           0x09
#define RTC_REG_CENTURY        0x32

#define RTC_REG_STATUS_A        0x0A
#define RTC_REG_STATUS_B        0x0B
#define RTC_REG_STATUS_C        0x0C

#define RTC_STATUS_B_24HOUR     0x02
#define RTC_STATUS_B_BINARY     0x04
#define RTC_STATUS_B_PIE        0x40
#define RTC_STATUS_B_UIE        0x10

#define RTC_NMI_DISABLE  0x80
#define IO_DELAY_PORT 0x80


struct rtc_time
{
    uint8_t second;
    uint8_t minute;
    uint8_t hour;
    uint8_t day;
    uint8_t month;
    uint16_t year;
    uint8_t weekday;
};

// 1970-01-01 00:00:00
extern struct rtc_time current_time;

void rtc_init(void);

void rtc_read_time(struct rtc_time* time);

void rtc_write_time(struct rtc_time* time);

struct rtc_time rtc_get_timestamp(void);

void rtc_enable_periodic_interrupt(uint8_t rate);

void rtc_disable_periodic_interrupt(void);

bool rtc_is_updating(void);

uint32_t rtc_get_ticks(void);

#endif // KERNEL_RTC_H
```


-------------------------------

Updated on 2026-11-14 at 13:01:25 +0000
