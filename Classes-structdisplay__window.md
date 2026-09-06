---
title: display_window
summary: Structure representing a window in the display server. 

---

# display_window



Structure representing a window in the display server. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [bool](Classes-structdisplay__window#variable-id) | **[used](Classes-structdisplay__window#variable-used)**  |
| [bool](Classes-structdisplay__window#variable-id) | **[minimized](Classes-structdisplay__window#variable-minimized)**  |
| [bool](Classes-structdisplay__window#variable-id) | **[maximized](Classes-structdisplay__window#variable-maximized)**  |
| uint32_t | **[id](Classes-structdisplay__window#variable-id)**  |
| [int](Classes-structdisplay__window#variable-id) | **[event_port](Classes-structdisplay__window#variable-event-port)**  |
| [int](Classes-structdisplay__window#variable-id) | **[x](Classes-structdisplay__window#variable-x)**  |
| [int](Classes-structdisplay__window#variable-id) | **[y](Classes-structdisplay__window#variable-y)**  |
| [int](Classes-structdisplay__window#variable-id) | **[width](Classes-structdisplay__window#variable-width)**  |
| [int](Classes-structdisplay__window#variable-id) | **[height](Classes-structdisplay__window#variable-height)**  |
| [uint32_t](Classes-structdisplay__window#variable-id) | **[z](Classes-structdisplay__window#variable-z)**  |
| [char](Classes-structdisplay__window#variable-id)[64] | **[title](Classes-structdisplay__window#variable-title)**  |
| [char](Classes-structdisplay__window#variable-id)[DISPLAY_LINES][DISPLAY_COLUMNS] | **[lines](Classes-structdisplay__window#variable-lines)**  |
| [int](Classes-structdisplay__window#variable-id) | **[line](Classes-structdisplay__window#variable-line)**  |
| [int](Classes-structdisplay__window#variable-id) | **[column](Classes-structdisplay__window#variable-column)**  |
| [int](Classes-structdisplay__window#variable-id) | **[restore_x](Classes-structdisplay__window#variable-restore-x)**  |
| [int](Classes-structdisplay__window#variable-id) | **[restore_y](Classes-structdisplay__window#variable-restore-y)**  |
| [int](Classes-structdisplay__window#variable-id) | **[restore_width](Classes-structdisplay__window#variable-restore-width)**  |
| [int](Classes-structdisplay__window#variable-id) | **[restore_height](Classes-structdisplay__window#variable-restore-height)**  |
| [int](Classes-structdisplay__window#variable-id) | **[shm_id](Classes-structdisplay__window#variable-shm-id)**  |
| [uint8_t](Classes-structdisplay__window#variable-id) * | **[surface](Classes-structdisplay__window#variable-surface)**  |

## Public Attributes Documentation

### variable used

```cpp
bool used;
```


### variable minimized

```cpp
bool minimized;
```


### variable maximized

```cpp
bool maximized;
```


### variable id

```cpp
uint32_t id;
```


### variable event_port

```cpp
int event_port;
```


### variable x

```cpp
int x;
```


### variable y

```cpp
int y;
```


### variable width

```cpp
int width;
```


### variable height

```cpp
int height;
```


### variable z

```cpp
uint32_t z;
```


### variable title

```cpp
char[64] title;
```


### variable lines

```cpp
char[DISPLAY_LINES][DISPLAY_COLUMNS] lines;
```


### variable line

```cpp
int line;
```


### variable column

```cpp
int column;
```


### variable restore_x

```cpp
int restore_x;
```


### variable restore_y

```cpp
int restore_y;
```


### variable restore_width

```cpp
int restore_width;
```


### variable restore_height

```cpp
int restore_height;
```


### variable shm_id

```cpp
int shm_id;
```


### variable surface

```cpp
uint8_t * surface;
```


-------------------------------

Updated on 2026-09-06 at 19:03:45 +0000