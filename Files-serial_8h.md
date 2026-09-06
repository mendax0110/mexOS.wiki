---
title: kernel/drivers/char/serial.h

---

# kernel/drivers/char/serial.h



## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[serial_init](Files-serial_8h#function-serial-init)**(void )<br>Initialize the serial port COM1 (0x3F8). Configures baud rate, data bits, stop bits, parity, and FIFOs. Must be called before any write operations.  |
| void | **[serial_write](Files-serial_8h#function-serial-write)**(char c)<br>Write a single character to the serial port.  |
| void | **[serial_write_str](Files-serial_8h#function-serial-write-str)**(const char * str)<br>Write a null-terminated string to the serial port.  |
| void | **[serial_flush](Files-serial_8h#function-serial-flush)**(void )<br>Flush the serial output buffer, ensuring all data is sent.  |
| bool | **[serial_has_data](Files-serial_8h#function-serial-has-data)**(void )<br>Check whether a byte is available on COM1 RX.  |
| unsigned char | **[serial_read_char](Files-serial_8h#function-serial-read-char)**(void )<br>Read one character from COM1 (blocks until one arrives).  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[SERIAL_PORT](Files-serial_8h#define-serial-port)**  |
|  | **[SERIAL_BUFFER_SIZE](Files-serial_8h#define-serial-buffer-size)**  |
|  | **[SERIAL_REG_DATA](Files-serial_8h#define-serial-reg-data)**  |
|  | **[SERIAL_REG_IER](Files-serial_8h#define-serial-reg-ier)**  |
|  | **[SERIAL_REG_FCR](Files-serial_8h#define-serial-reg-fcr)**  |
|  | **[SERIAL_REG_LCR](Files-serial_8h#define-serial-reg-lcr)**  |
|  | **[SERIAL_REG_MCR](Files-serial_8h#define-serial-reg-mcr)**  |
|  | **[SERIAL_REG_LSR](Files-serial_8h#define-serial-reg-lsr)**  |
|  | **[LCR_DLAB](Files-serial_8h#define-lcr-dlab)**  |
|  | **[LCR_8N1](Files-serial_8h#define-lcr-8n1)**  |
|  | **[FCR_ENABLE](Files-serial_8h#define-fcr-enable)**  |
|  | **[FCR_CLEAR_RX](Files-serial_8h#define-fcr-clear-rx)**  |
|  | **[FCR_CLEAR_TX](Files-serial_8h#define-fcr-clear-tx)**  |
|  | **[FCR_TRIGGER_14](Files-serial_8h#define-fcr-trigger-14)**  |
|  | **[FCR_INIT](Files-serial_8h#define-fcr-init)**  |
|  | **[MCR_DTR](Files-serial_8h#define-mcr-dtr)**  |
|  | **[MCR_RTS](Files-serial_8h#define-mcr-rts)**  |
|  | **[MCR_OUT2](Files-serial_8h#define-mcr-out2)**  |
|  | **[MCR_INIT](Files-serial_8h#define-mcr-init)**  |
|  | **[LSR_DATA_READY](Files-serial_8h#define-lsr-data-ready)**  |
|  | **[LSR_TX_EMPTY](Files-serial_8h#define-lsr-tx-empty)**  |
|  | **[SERIAL_BAUD_DIVISOR_LO](Files-serial_8h#define-serial-baud-divisor-lo)**  |
|  | **[SERIAL_BAUD_DIVISOR_HI](Files-serial_8h#define-serial-baud-divisor-hi)**  |
|  | **[MCR_LOOPBACK](Files-serial_8h#define-mcr-loopback)**  |
|  | **[SERIAL_TEST_BYTE](Files-serial_8h#define-serial-test-byte)**  |


## Functions Documentation

### function serial_init

```cpp
bool serial_init(
    void 
)
```

Initialize the serial port COM1 (0x3F8). Configures baud rate, data bits, stop bits, parity, and FIFOs. Must be called before any write operations. 

**Return**: true if initialization succeeded, false otherwise (e.g., if the loopback test fails). 

### function serial_write

```cpp
void serial_write(
    char c
)
```

Write a single character to the serial port. 

**Parameters**: 

  * **c** The character to send. 


### function serial_write_str

```cpp
void serial_write_str(
    const char * str
)
```

Write a null-terminated string to the serial port. 

**Parameters**: 

  * **str** The string to send. 


### function serial_flush

```cpp
void serial_flush(
    void 
)
```

Flush the serial output buffer, ensuring all data is sent. 

### function serial_has_data

```cpp
bool serial_has_data(
    void 
)
```

Check whether a byte is available on COM1 RX. 

**Return**: true if data is available, false otherwise. 

### function serial_read_char

```cpp
unsigned char serial_read_char(
    void 
)
```

Read one character from COM1 (blocks until one arrives). 

**Return**: The received byte. 



## Macros Documentation

### define SERIAL_PORT

```cpp
#define SERIAL_PORT 0x3F8
```


### define SERIAL_BUFFER_SIZE

```cpp
#define SERIAL_BUFFER_SIZE 256
```


### define SERIAL_REG_DATA

```cpp
#define SERIAL_REG_DATA 0
```


### define SERIAL_REG_IER

```cpp
#define SERIAL_REG_IER 1
```


### define SERIAL_REG_FCR

```cpp
#define SERIAL_REG_FCR 2
```


### define SERIAL_REG_LCR

```cpp
#define SERIAL_REG_LCR 3
```


### define SERIAL_REG_MCR

```cpp
#define SERIAL_REG_MCR 4
```


### define SERIAL_REG_LSR

```cpp
#define SERIAL_REG_LSR 5
```


### define LCR_DLAB

```cpp
#define LCR_DLAB 0x80
```


### define LCR_8N1

```cpp
#define LCR_8N1 0x03
```


### define FCR_ENABLE

```cpp
#define FCR_ENABLE 0x01
```


### define FCR_CLEAR_RX

```cpp
#define FCR_CLEAR_RX 0x02
```


### define FCR_CLEAR_TX

```cpp
#define FCR_CLEAR_TX 0x04
```


### define FCR_TRIGGER_14

```cpp
#define FCR_TRIGGER_14 0xC0
```


### define FCR_INIT

```cpp
#define FCR_INIT (FCR_ENABLE | FCR_CLEAR_RX | FCR_CLEAR_TX | FCR_TRIGGER_14)
```


### define MCR_DTR

```cpp
#define MCR_DTR 0x01
```


### define MCR_RTS

```cpp
#define MCR_RTS 0x02
```


### define MCR_OUT2

```cpp
#define MCR_OUT2 0x08
```


### define MCR_INIT

```cpp
#define MCR_INIT (MCR_DTR | MCR_RTS | MCR_OUT2)
```


### define LSR_DATA_READY

```cpp
#define LSR_DATA_READY 0x01
```


### define LSR_TX_EMPTY

```cpp
#define LSR_TX_EMPTY 0x20
```


### define SERIAL_BAUD_DIVISOR_LO

```cpp
#define SERIAL_BAUD_DIVISOR_LO 0x03
```


### define SERIAL_BAUD_DIVISOR_HI

```cpp
#define SERIAL_BAUD_DIVISOR_HI 0x00
```


### define MCR_LOOPBACK

```cpp
#define MCR_LOOPBACK 0x10
```


### define SERIAL_TEST_BYTE

```cpp
#define SERIAL_TEST_BYTE 0xAE
```


## Source code

```cpp
#ifndef KERNEL_SERIAL_H
#define KERNEL_SERIAL_H

#include "../../../shared/types.h"

#define SERIAL_PORT 0x3F8
#define SERIAL_BUFFER_SIZE 256

#define SERIAL_REG_DATA 0 // Data Register (DLAB=0)
#define SERIAL_REG_IER 1 // Interrupt enable
#define SERIAL_REG_FCR 2 // FIFO control (write) , ISR (read)
#define SERIAL_REG_LCR 3 // Line control
#define SERIAL_REG_MCR 4 // Modem control
#define SERIAL_REG_LSR 5 // Line status

#define LCR_DLAB 0x80 // Divisor Latch Access Bit
#define LCR_8N1 0x03 // 8 bits, no parity, 1 stop bit

#define FCR_ENABLE 0x01 // Enable FIFO
#define FCR_CLEAR_RX 0x02 // Clear RX FIFO
#define FCR_CLEAR_TX 0x04 // Clear TX FIFO
#define FCR_TRIGGER_14 0xC0 // Trigger level 14 bytes
#define FCR_INIT (FCR_ENABLE | FCR_CLEAR_RX | FCR_CLEAR_TX | FCR_TRIGGER_14)

#define MCR_DTR 0x01 // Data Terminal Ready
#define MCR_RTS 0x02 // Request to Send
#define MCR_OUT2 0x08 // Out2 (used to enable interrupts)
#define MCR_INIT (MCR_DTR | MCR_RTS | MCR_OUT2)

#define LSR_DATA_READY 0x01 // Data Ready
#define LSR_TX_EMPTY 0x20 // Transmitter Holding Register Empty

#define SERIAL_BAUD_DIVISOR_LO 0x03 // Divisor low byte for 38400 baud
#define SERIAL_BAUD_DIVISOR_HI 0x00 // Divisor high byte for 38400 baud

#define MCR_LOOPBACK 0x10 // Loopback mode
#define SERIAL_TEST_BYTE 0xAE // Test byte for loopback test

bool serial_init(void);

void serial_write(char c);

void serial_write_str(const char* str);

void serial_flush(void);

bool serial_has_data(void);

unsigned char serial_read_char(void);

#endif //KERNEL_SERIAL_H
```


-------------------------------

Updated on 2026-09-06 at 19:03:46 +0000
