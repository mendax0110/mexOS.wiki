---
title: editor_state_t

---

# editor_state_t






`#include <editor.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| char[128] | **[filename](Classes/structeditor__state__t#variable-filename)**  |
| char[EDITOR_MAX_FILE_SIZE] | **[buffer](Classes/structeditor__state__t#variable-buffer)**  |
| char[EDITOR_LINE_SIZE] | **[line_buffer](Classes/structeditor__state__t#variable-line-buffer)**  |
| uint32_t | **[buffer_size](Classes/structeditor__state__t#variable-buffer-size)**  |
| uint8_t | **[mode](Classes/structeditor__state__t#variable-mode)**  |
| uint8_t | **[modified](Classes/structeditor__state__t#variable-modified)**  |
| uint8_t | **[running](Classes/structeditor__state__t#variable-running)**  |

## Public Attributes Documentation

### variable filename

```cpp
char[128] filename;
```


### variable buffer

```cpp
char[EDITOR_MAX_FILE_SIZE] buffer;
```


### variable line_buffer

```cpp
char[EDITOR_LINE_SIZE] line_buffer;
```


### variable buffer_size

```cpp
uint32_t buffer_size;
```


### variable mode

```cpp
uint8_t mode;
```


### variable modified

```cpp
uint8_t modified;
```


### variable running

```cpp
uint8_t running;
```


-------------------------------

Updated on 2026-10-26 at 13:31:59 +0000