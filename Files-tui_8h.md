---
title: kernel/ui/tui.h

---

# kernel/ui/tui.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[tui_panel](Classes/structtui__panel)** <br>Panel structure.  |
| struct | **[tui_progress_bar](Classes/structtui__progress__bar)** <br>Progress bar structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[tui_init](Files/tui_8h#function-tui-init)**(void )<br>Initialize TUI framework.  |
| int | **[tui_create_panel](Files/tui_8h#function-tui-create-panel)**(uint8_t x, uint8_t y, uint8_t width, uint8_t height, const char * title)<br>Create a new panel.  |
| void | **[tui_draw_panel](Files/tui_8h#function-tui-draw-panel)**(int panel_id)<br>Draw a panel.  |
| void | **[tui_clear_panel](Files/tui_8h#function-tui-clear-panel)**(int panel_id)<br>Clear panel contents (preserve border).  |
| void | **[tui_panel_write](Files/tui_8h#function-tui-panel-write)**(int panel_id, uint8_t x, uint8_t y, const char * text)<br>Write text inside a panel.  |
| void | **[tui_set_panel_colors](Files/tui_8h#function-tui-set-panel-colors)**(int panel_id, uint8_t fg, uint8_t bg)<br>Set panel colors.  |
| void | **[tui_draw_hline](Files/tui_8h#function-tui-draw-hline)**(uint8_t x, uint8_t y, uint8_t length, uint8_t style)<br>Draw a horizontal line.  |
| void | **[tui_draw_vline](Files/tui_8h#function-tui-draw-vline)**(uint8_t x, uint8_t y, uint8_t length, uint8_t style)<br>Draw a vertical line.  |
| void | **[tui_draw_progress_bar](Files/tui_8h#function-tui-draw-progress-bar)**(const struct [tui_progress_bar](Classes/structtui__progress__bar) * bar)<br>Draw a progress bar.  |
| void | **[tui_draw_status_bar](Files/tui_8h#function-tui-draw-status-bar)**(const char * text)<br>Draw a status bar at bottom of screen.  |
| void | **[tui_draw_dashboard](Files/tui_8h#function-tui-draw-dashboard)**(void )<br>Draw the system dashboard.  |
| void | **[tui_update_dashboard](Files/tui_8h#function-tui-update-dashboard)**(void )<br>Update dashboard with current system stats.  |
| void | **[tui_show_log_viewer](Files/tui_8h#function-tui-show-log-viewer)**(void )<br>Show log viewer interface.  |
| void | **[tui_show_file_browser](Files/tui_8h#function-tui-show-file-browser)**(const char * path)<br>Show file browser interface.  |
| void | **[tui_show_task_manager](Files/tui_8h#function-tui-show-task-manager)**(void )<br>Show task manager interface.  |
| void | **[tui_show_memory_monitor](Files/tui_8h#function-tui-show-memory-monitor)**(void )<br>Show memory monitor interface.  |
| void | **[tui_run_app](Files/tui_8h#function-tui-run-app)**(void )<br>Run the TUI application loop.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[TUI_MAX_PANELS](Files/tui_8h#define-tui-max-panels)**  |
|  | **[TUI_BORDER_SINGLE](Files/tui_8h#define-tui-border-single)**  |
|  | **[TUI_BORDER_DOUBLE](Files/tui_8h#define-tui-border-double)**  |


## Functions Documentation

### function tui_init

```cpp
void tui_init(
    void 
)
```

Initialize TUI framework. 

### function tui_create_panel

```cpp
int tui_create_panel(
    uint8_t x,
    uint8_t y,
    uint8_t width,
    uint8_t height,
    const char * title
)
```

Create a new panel. 

**Parameters**: 

  * **x** X position (column) 
  * **y** Y position (row) 
  * **width** Width in characters 
  * **height** Height in characters 
  * **title** Panel title 


**Return**: Panel ID, or -1 on failure 

### function tui_draw_panel

```cpp
void tui_draw_panel(
    int panel_id
)
```

Draw a panel. 

**Parameters**: 

  * **panel_id** Panel ID to draw 


### function tui_clear_panel

```cpp
void tui_clear_panel(
    int panel_id
)
```

Clear panel contents (preserve border). 

**Parameters**: 

  * **panel_id** Panel ID to clear 


### function tui_panel_write

```cpp
void tui_panel_write(
    int panel_id,
    uint8_t x,
    uint8_t y,
    const char * text
)
```

Write text inside a panel. 

**Parameters**: 

  * **panel_id** Panel ID 
  * **x** X offset from panel's left border 
  * **y** Y offset from panel's top border 
  * **text** Text to write 


### function tui_set_panel_colors

```cpp
void tui_set_panel_colors(
    int panel_id,
    uint8_t fg,
    uint8_t bg
)
```

Set panel colors. 

**Parameters**: 

  * **panel_id** Panel ID 
  * **fg** Foreground color 
  * **bg** Background color 


### function tui_draw_hline

```cpp
void tui_draw_hline(
    uint8_t x,
    uint8_t y,
    uint8_t length,
    uint8_t style
)
```

Draw a horizontal line. 

**Parameters**: 

  * **x** X position 
  * **y** Y position 
  * **length** Length in characters 
  * **style** Border style 


### function tui_draw_vline

```cpp
void tui_draw_vline(
    uint8_t x,
    uint8_t y,
    uint8_t length,
    uint8_t style
)
```

Draw a vertical line. 

**Parameters**: 

  * **x** X position 
  * **y** Y position 
  * **length** Length in characters 
  * **style** Border style 


### function tui_draw_progress_bar

```cpp
void tui_draw_progress_bar(
    const struct tui_progress_bar * bar
)
```

Draw a progress bar. 

**Parameters**: 

  * **bar** Progress bar structure 


### function tui_draw_status_bar

```cpp
void tui_draw_status_bar(
    const char * text
)
```

Draw a status bar at bottom of screen. 

**Parameters**: 

  * **text** Status text 


### function tui_draw_dashboard

```cpp
void tui_draw_dashboard(
    void 
)
```

Draw the system dashboard. 

### function tui_update_dashboard

```cpp
void tui_update_dashboard(
    void 
)
```

Update dashboard with current system stats. 

### function tui_show_log_viewer

```cpp
void tui_show_log_viewer(
    void 
)
```

Show log viewer interface. 

### function tui_show_file_browser

```cpp
void tui_show_file_browser(
    const char * path
)
```

Show file browser interface. 

**Parameters**: 

  * **path** Initial path to display 


### function tui_show_task_manager

```cpp
void tui_show_task_manager(
    void 
)
```

Show task manager interface. 

### function tui_show_memory_monitor

```cpp
void tui_show_memory_monitor(
    void 
)
```

Show memory monitor interface. 

### function tui_run_app

```cpp
void tui_run_app(
    void 
)
```

Run the TUI application loop. 



## Macros Documentation

### define TUI_MAX_PANELS

```cpp
#define TUI_MAX_PANELS 8
```


### define TUI_BORDER_SINGLE

```cpp
#define TUI_BORDER_SINGLE 0
```


### define TUI_BORDER_DOUBLE

```cpp
#define TUI_BORDER_DOUBLE 1
```


## Source code

```cpp
#ifndef KERNEL_TUI_H
#define KERNEL_TUI_H

#include "../../shared/types.h"

#define TUI_MAX_PANELS 8
#define TUI_BORDER_SINGLE 0
#define TUI_BORDER_DOUBLE 1

struct tui_panel
{
    uint8_t x;
    uint8_t y;
    uint8_t width;
    uint8_t height;
    uint8_t border_style;
    uint8_t fg_color;
    uint8_t bg_color;
    char title[64];
    bool visible;
};

struct tui_progress_bar
{
    uint8_t x;
    uint8_t y;
    uint8_t width;
    uint8_t value;
    uint8_t fg_color;
    uint8_t bg_color;
    char label[32];
};

void tui_init(void);

int tui_create_panel(uint8_t x, uint8_t y, uint8_t width, uint8_t height, const char* title);

void tui_draw_panel(int panel_id);

void tui_clear_panel(int panel_id);

void tui_panel_write(int panel_id, uint8_t x, uint8_t y, const char* text);

void tui_set_panel_colors(int panel_id, uint8_t fg, uint8_t bg);

void tui_draw_hline(uint8_t x, uint8_t y, uint8_t length, uint8_t style);

void tui_draw_vline(uint8_t x, uint8_t y, uint8_t length, uint8_t style);

void tui_draw_progress_bar(const struct tui_progress_bar* bar);

void tui_draw_status_bar(const char* text);

void tui_draw_dashboard(void);

void tui_update_dashboard(void);

void tui_show_log_viewer(void);

void tui_show_file_browser(const char* path);

void tui_show_task_manager(void);

void tui_show_memory_monitor(void);

void tui_run_app(void);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:32:59 +0000
