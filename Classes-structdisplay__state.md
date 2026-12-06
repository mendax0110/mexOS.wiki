---
title: display_state
summary: Structure representing the state of the display server. 

---

# display_state



Structure representing the state of the display server. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct vesa_mode_info | **[mode](Classes/structdisplay__state#variable-mode)**  |
| uint8_t * | **[framebuffer](Classes/structdisplay__state#variable-framebuffer)**  |
| uint8_t * | **[backbuffer](Classes/structdisplay__state#variable-backbuffer)**  |
| struct [display_window](Classes/structdisplay__window)[DISPLAY_MAX_WINDOWS] | **[windows](Classes/structdisplay__state#variable-windows)**  |
| uint32_t | **[next_id](Classes/structdisplay__state#variable-next-id)**  |
| uint32_t | **[next_z](Classes/structdisplay__state#variable-next-z)**  |
| int | **[desktop_port](Classes/structdisplay__state#variable-desktop-port)**  |
| int | **[focused](Classes/structdisplay__state#variable-focused)**  |
| bool | **[start_open](Classes/structdisplay__state#variable-start-open)**  |
| int | **[confirm_action](Classes/structdisplay__state#variable-confirm-action)**  |
| bool | **[dragging](Classes/structdisplay__state#variable-dragging)**  |
| bool | **[resizing](Classes/structdisplay__state#variable-resizing)**  |
| int | **[drag_window](Classes/structdisplay__state#variable-drag-window)**  |
| int | **[drag_dx](Classes/structdisplay__state#variable-drag-dx)**  |
| int | **[drag_dy](Classes/structdisplay__state#variable-drag-dy)**  |
| bool | **[mouse_down](Classes/structdisplay__state#variable-mouse-down)**  |
| struct mouse_state | **[mouse](Classes/structdisplay__state#variable-mouse)**  |
| bool | **[pointer_available](Classes/structdisplay__state#variable-pointer-available)**  |
| struct [rtc_time](Classes/structrtc__time) | **[clock](Classes/structdisplay__state#variable-clock)**  |
| bool | **[clock_valid](Classes/structdisplay__state#variable-clock-valid)**  |
| bool | **[heartbeat](Classes/structdisplay__state#variable-heartbeat)**  |
| uint64_t | **[last_frame_ticks](Classes/structdisplay__state#variable-last-frame-ticks)**  |
| const uint64_t | **[frame_interval_ticks](Classes/structdisplay__state#variable-frame-interval-ticks)**  |
| bool | **[mouse_position_only](Classes/structdisplay__state#variable-mouse-position-only)**  |

## Public Attributes Documentation

### variable mode

```cpp
struct vesa_mode_info mode;
```


### variable framebuffer

```cpp
uint8_t * framebuffer;
```


### variable backbuffer

```cpp
uint8_t * backbuffer;
```


### variable windows

```cpp
struct display_window[DISPLAY_MAX_WINDOWS] windows;
```


### variable next_id

```cpp
uint32_t next_id;
```


### variable next_z

```cpp
uint32_t next_z;
```


### variable desktop_port

```cpp
int desktop_port;
```


### variable focused

```cpp
int focused;
```


### variable start_open

```cpp
bool start_open;
```


### variable confirm_action

```cpp
int confirm_action;
```


### variable dragging

```cpp
bool dragging;
```


### variable resizing

```cpp
bool resizing;
```


### variable drag_window

```cpp
int drag_window;
```


### variable drag_dx

```cpp
int drag_dx;
```


### variable drag_dy

```cpp
int drag_dy;
```


### variable mouse_down

```cpp
bool mouse_down;
```


### variable mouse

```cpp
struct mouse_state mouse;
```


### variable pointer_available

```cpp
bool pointer_available;
```


### variable clock

```cpp
struct rtc_time clock;
```


### variable clock_valid

```cpp
bool clock_valid;
```


### variable heartbeat

```cpp
bool heartbeat;
```


### variable last_frame_ticks

```cpp
uint64_t last_frame_ticks;
```


### variable frame_interval_ticks

```cpp
const uint64_t frame_interval_ticks;
```


### variable mouse_position_only

```cpp
bool mouse_position_only;
```


-------------------------------

Updated on 2026-12-06 at 13:32:59 +0000