---
title: vterm
summary: Virtual terminal structure. 

---

# vterm



Virtual terminal structure. 


`#include <vterm.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| uint16_t[VTERM_BUFFER_SIZE] | **[buffer](Classes/structvterm#variable-buffer)**  |
| uint32_t | **[cursor_row](Classes/structvterm#variable-cursor-row)**  |
| uint32_t | **[cursor_col](Classes/structvterm#variable-cursor-col)**  |
| uint32_t | **[scroll_offset](Classes/structvterm#variable-scroll-offset)**  |
| uint32_t | **[total_lines](Classes/structvterm#variable-total-lines)**  |
| uint8_t | **[color](Classes/structvterm#variable-color)**  |
| pid_t | **[owner_pid](Classes/structvterm#variable-owner-pid)**  |
| bool | **[active](Classes/structvterm#variable-active)**  |
| char[16] | **[name](Classes/structvterm#variable-name)**  |

## Public Attributes Documentation

### variable buffer

```cpp
uint16_t[VTERM_BUFFER_SIZE] buffer;
```


### variable cursor_row

```cpp
uint32_t cursor_row;
```


### variable cursor_col

```cpp
uint32_t cursor_col;
```


### variable scroll_offset

```cpp
uint32_t scroll_offset;
```


### variable total_lines

```cpp
uint32_t total_lines;
```


### variable color

```cpp
uint8_t color;
```


### variable owner_pid

```cpp
pid_t owner_pid;
```


### variable active

```cpp
bool active;
```


### variable name

```cpp
char[16] name;
```


-------------------------------

Updated on 2026-11-01 at 19:06:38 +0000