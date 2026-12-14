---
title: kernel/drivers/char/serial.c

---

# kernel/drivers/char/serial.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[serial_out](Files/kernel_2drivers_2char_2serial_8c#function-serial-out)**(uint16_t port, uint8_t value)<br>Inline asm helper for serial input.  |
| uint8_t | **[serial_in](Files/kernel_2drivers_2char_2serial_8c#function-serial-in)**(uint16_t port)<br>Inline asm helper for serial input.  |
| bool | **[serial_init](Files/kernel_2drivers_2char_2serial_8c#function-serial-init)**(void )<br>Initialize the serial port COM1 (0x3F8). Configures baud rate, data bits, stop bits, parity, and FIFOs. Must be called before any write operations.  |
| void | **[serial_flush_buffer](Files/kernel_2drivers_2char_2serial_8c#function-serial-flush-buffer)**(void )<br>Helper to flush the serial buffer.  |
| void | **[serial_write](Files/kernel_2drivers_2char_2serial_8c#function-serial-write)**(char c)<br>Write a single character to the serial port.  |
| void | **[serial_write_str](Files/kernel_2drivers_2char_2serial_8c#function-serial-write-str)**(const char * str)<br>Write a null-terminated string to the serial port.  |
| void | **[serial_flush](Files/kernel_2drivers_2char_2serial_8c#function-serial-flush)**(void )<br>Flush the serial output buffer, ensuring all data is sent.  |
| bool | **[serial_has_data](Files/kernel_2drivers_2char_2serial_8c#function-serial-has-data)**(void )<br>Check whether a byte is available on COM1 RX.  |
| unsigned char | **[serial_read_char](Files/kernel_2drivers_2char_2serial_8c#function-serial-read-char)**(void )<br>Read one character from COM1 (blocks until one arrives).  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| char[SERIAL_BUFFER_SIZE] | **[serial_buffer](Files/kernel_2drivers_2char_2serial_8c#variable-serial-buffer)**  |
| uint32_t | **[serial_buf_pos](Files/kernel_2drivers_2char_2serial_8c#variable-serial-buf-pos)**  |
| bool | **[serial_available](Files/kernel_2drivers_2char_2serial_8c#variable-serial-available)**  |


## Functions Documentation

### function serial_out

```cpp
static void serial_out(
    uint16_t port,
    uint8_t value
)
```

Inline asm helper for serial input. 

**Parameters**: 

  * **port** The port for the output 
  * **value** The value to print 


### function serial_in

```cpp
static uint8_t serial_in(
    uint16_t port
)
```

Inline asm helper for serial input. 

**Parameters**: 

  * **port** The port for the input 


### function serial_init

```cpp
bool serial_init(
    void 
)
```

Initialize the serial port COM1 (0x3F8). Configures baud rate, data bits, stop bits, parity, and FIFOs. Must be called before any write operations. 

**Return**: true if initialization succeeded, false otherwise (e.g., if the loopback test fails). 

### function serial_flush_buffer

```cpp
static void serial_flush_buffer(
    void 
)
```

Helper to flush the serial buffer. 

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


## Attributes Documentation

### variable serial_buffer

```cpp
static char[SERIAL_BUFFER_SIZE] serial_buffer;
```


### variable serial_buf_pos

```cpp
static uint32_t serial_buf_pos = 0;
```


### variable serial_available

```cpp
static bool serial_available = false;
```



## Source code

```cpp
#include "serial.h"
#include "../../../shared/asm.h"
#include "../../../shared/types.h"


static char serial_buffer[SERIAL_BUFFER_SIZE];
static uint32_t serial_buf_pos = 0;
static bool serial_available = false;

static void serial_out(uint16_t port, uint8_t value)
{
    ASM_V("outb %0, %1" : : "a"(value), "Nd"(port));
}

static uint8_t serial_in(uint16_t port)
{
    uint8_t ret;
    ASM_V("inb %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

bool serial_init(void)
{
    serial_available = false;
    serial_buf_pos = 0;

    serial_out(SERIAL_PORT + SERIAL_REG_IER, 0x00); // Disable all interrupts
    serial_out(SERIAL_PORT + SERIAL_REG_LCR, LCR_DLAB); // Enable DLAB
    serial_out(SERIAL_PORT + SERIAL_REG_DATA, SERIAL_BAUD_DIVISOR_LO); // Baud rate divisor low byte (38400)
    serial_out(SERIAL_PORT + SERIAL_REG_IER, SERIAL_BAUD_DIVISOR_HI); // Baud rate divisor high byte
    serial_out(SERIAL_PORT + SERIAL_REG_LCR, LCR_8N1); // 8 bits, no parity, one stop bit
    serial_out(SERIAL_PORT + SERIAL_REG_FCR, FCR_INIT); // FIFO, clear, 14-byte threshold
    serial_out(SERIAL_PORT + SERIAL_REG_MCR, MCR_INIT); // IRQs, RTS/DSR set

    serial_out(SERIAL_PORT + SERIAL_REG_MCR, MCR_LOOPBACK);
    serial_out(SERIAL_PORT + SERIAL_REG_DATA, SERIAL_TEST_BYTE);

    if (serial_in(SERIAL_PORT + SERIAL_REG_DATA) != SERIAL_TEST_BYTE)
    {
        return false;
    }

    serial_out(SERIAL_PORT + SERIAL_REG_MCR, MCR_INIT);
    serial_available = true;
    return true;
}

static void serial_flush_buffer(void)
{
    if (!serial_available)
    {
        serial_buf_pos = 0;
        return;
    }

    for (uint32_t i = 0; i < serial_buf_pos; i++)
    {
        while (!(serial_in(SERIAL_PORT + SERIAL_REG_LSR) & LSR_TX_EMPTY)) {}
        serial_out(SERIAL_PORT + SERIAL_REG_DATA, (uint8_t)serial_buffer[i]);
    }
    serial_buf_pos = 0;
}

void serial_write(const char c)
{
    if (!serial_available)
    {
        return;
    }

    if (serial_buf_pos >= SERIAL_BUFFER_SIZE)
    {
        serial_flush_buffer();
    }
    serial_buffer[serial_buf_pos++] = c;

    if (c == '\n')
    {
        serial_flush_buffer();
    }
}

void serial_write_str(const char* str)
{
    while (*str != '\0')
    {
        serial_write(*str++);
    }
}

void serial_flush(void)
{
    if (serial_buf_pos > 0)
    {
        serial_flush_buffer();
    }
}

bool serial_has_data(void)
{
    if (!serial_available)
    {
        return false;
    }
    return (serial_in(SERIAL_PORT + SERIAL_REG_LSR) & LSR_DATA_READY) != 0;
}

unsigned char serial_read_char(void)
{
    if (!serial_available)
    {
        return 0;
    }
    while (!serial_has_data()) {}
    return serial_in(SERIAL_PORT + SERIAL_REG_DATA);
}
```


-------------------------------

Updated on 2026-12-14 at 19:32:30 +0000
