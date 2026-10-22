---
title: kernel/drivers/input/keyboard.h

---

# kernel/drivers/input/keyboard.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[keyboard_init](Files/keyboard_8h#function-keyboard-init)**(void )<br>Initialize the keyboard driver.  |
| unsigned char | **[keyboard_getchar](Files/keyboard_8h#function-keyboard-getchar)**(void )<br>Get a character from the keyboard buffer.  |
| int | **[keyboard_try_getchar](Files/keyboard_8h#function-keyboard-try-getchar)**(unsigned char * out)<br>Try to get a character from keyboard or serial input without blocking.  |
| int | **[keyboard_has_data](Files/keyboard_8h#function-keyboard-has-data)**(void )<br>Check if there is data available in the keyboard buffer.  |
| void | **[keyboard_shutdown](Files/keyboard_8h#function-keyboard-shutdown)**(void )<br>Shutdown the keyboard driver.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[KEYBOARD_DATA_PORT](Files/keyboard_8h#define-keyboard-data-port)** <br>Keyboard I/O ports and buffer size.  |
|  | **[KEYBOARD_STATUS_PORT](Files/keyboard_8h#define-keyboard-status-port)**  |
|  | **[KEYBOARD_BUFFER_SIZE](Files/keyboard_8h#define-keyboard-buffer-size)**  |
|  | **[KEY_ARROW_UP](Files/keyboard_8h#define-key-arrow-up)**  |
|  | **[KEY_ARROW_DOWN](Files/keyboard_8h#define-key-arrow-down)**  |
|  | **[KEY_ARROW_LEFT](Files/keyboard_8h#define-key-arrow-left)**  |
|  | **[KEY_ARROW_RIGHT](Files/keyboard_8h#define-key-arrow-right)**  |
|  | **[KEY_HOME](Files/keyboard_8h#define-key-home)**  |
|  | **[KEY_END](Files/keyboard_8h#define-key-end)**  |
|  | **[KEY_LEFT_SHIFT](Files/keyboard_8h#define-key-left-shift)**  |
|  | **[KEY_RIGHT_SHIFT](Files/keyboard_8h#define-key-right-shift)**  |
|  | **[KEY_LEFT_SHIFT_RELEASE](Files/keyboard_8h#define-key-left-shift-release)**  |
|  | **[KEY_RIGHT_SHIFT_RELEASE](Files/keyboard_8h#define-key-right-shift-release)**  |
|  | **[KEY_EXTENDED](Files/keyboard_8h#define-key-extended)**  |
|  | **[KEY_RELEASE_MASK](Files/keyboard_8h#define-key-release-mask)**  |
|  | **[KEYBOARD_DISABLE](Files/keyboard_8h#define-keyboard-disable)**  |


## Functions Documentation

### function keyboard_init

```cpp
void keyboard_init(
    void 
)
```

Initialize the keyboard driver. 

### function keyboard_getchar

```cpp
unsigned char keyboard_getchar(
    void 
)
```

Get a character from the keyboard buffer. 

**Return**: The character, or 0 if no data is available 

### function keyboard_try_getchar

```cpp
int keyboard_try_getchar(
    unsigned char * out
)
```

Try to get a character from keyboard or serial input without blocking. 

**Parameters**: 

  * **out** Destination for the received character 


**Return**: 1 if a character was written, 0 if no input is pending 

### function keyboard_has_data

```cpp
int keyboard_has_data(
    void 
)
```

Check if there is data available in the keyboard buffer. 

**Return**: Non-zero if data is available, zero otherwise 

### function keyboard_shutdown

```cpp
void keyboard_shutdown(
    void 
)
```

Shutdown the keyboard driver. 



## Macros Documentation

### define KEYBOARD_DATA_PORT

```cpp
#define KEYBOARD_DATA_PORT 0x60
```

Keyboard I/O ports and buffer size. 

### define KEYBOARD_STATUS_PORT

```cpp
#define KEYBOARD_STATUS_PORT 0x64
```


### define KEYBOARD_BUFFER_SIZE

```cpp
#define KEYBOARD_BUFFER_SIZE 256
```


### define KEY_ARROW_UP

```cpp
#define KEY_ARROW_UP 0x80
```


### define KEY_ARROW_DOWN

```cpp
#define KEY_ARROW_DOWN 0x81
```


### define KEY_ARROW_LEFT

```cpp
#define KEY_ARROW_LEFT 0x82
```


### define KEY_ARROW_RIGHT

```cpp
#define KEY_ARROW_RIGHT 0x83
```


### define KEY_HOME

```cpp
#define KEY_HOME 0x84
```


### define KEY_END

```cpp
#define KEY_END 0x85
```


### define KEY_LEFT_SHIFT

```cpp
#define KEY_LEFT_SHIFT 0x2A
```


### define KEY_RIGHT_SHIFT

```cpp
#define KEY_RIGHT_SHIFT 0x36
```


### define KEY_LEFT_SHIFT_RELEASE

```cpp
#define KEY_LEFT_SHIFT_RELEASE 0xAA
```


### define KEY_RIGHT_SHIFT_RELEASE

```cpp
#define KEY_RIGHT_SHIFT_RELEASE 0xB6
```


### define KEY_EXTENDED

```cpp
#define KEY_EXTENDED 0xE0
```


### define KEY_RELEASE_MASK

```cpp
#define KEY_RELEASE_MASK 0x80
```


### define KEYBOARD_DISABLE

```cpp
#define KEYBOARD_DISABLE 0xAD
```


## Source code

```cpp
#ifndef KERNEL_KEYBOARD_H
#define KERNEL_KEYBOARD_H

#include "../../../shared/types.h"

#define KEYBOARD_DATA_PORT    0x60
#define KEYBOARD_STATUS_PORT  0x64
#define KEYBOARD_BUFFER_SIZE  256

/*+
 * @brief Special key codes for navigating
 */
#define KEY_ARROW_UP 0x80
#define KEY_ARROW_DOWN 0x81
#define KEY_ARROW_LEFT 0x82
#define KEY_ARROW_RIGHT 0x83
#define KEY_HOME 0x84
#define KEY_END 0x85
#define KEY_LEFT_SHIFT 0x2A
#define KEY_RIGHT_SHIFT 0x36
#define KEY_LEFT_SHIFT_RELEASE 0xAA
#define KEY_RIGHT_SHIFT_RELEASE 0xB6
#define KEY_EXTENDED 0xE0
#define KEY_RELEASE_MASK 0x80
#define KEYBOARD_DISABLE 0xAD

void keyboard_init(void);

unsigned char keyboard_getchar(void);

int keyboard_try_getchar(unsigned char* out);

int keyboard_has_data(void);

void keyboard_shutdown(void);

#endif
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000
