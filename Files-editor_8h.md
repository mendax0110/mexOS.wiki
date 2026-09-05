---
title: kernel/apps/editor.h

---

# kernel/apps/editor.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[editor_state_t](Classes-structeditor__state__t)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[editor_init](Files-editor_8h#function-editor-init)**(void )<br>Initialize the editor subsystem.  |
| int | **[editor_open](Files-editor_8h#function-editor-open)**(const char * filename, uint8_t mode)<br>Open a file in the editor.  |
| void | **[editor_run](Files-editor_8h#function-editor-run)**(void )<br>Run the editor main loop.  |
| [editor_state_t](Classes-structeditor__state__t) * | **[editor_get_state](Files-editor_8h#function-editor-get-state)**(void )<br>Get current editor state.  |
| void | **[editor_run_basic](Files-editor_8h#function-editor-run-basic)**(void )<br>Execute BASIC interpreter in current buffer.  |
| void | **[editor_list_basic](Files-editor_8h#function-editor-list-basic)**(void )<br>List BASIC program from buffer.  |
| int | **[editor_save](Files-editor_8h#function-editor-save)**(void )<br>Save current buffer to file.  |
| void | **[editor_show_help](Files-editor_8h#function-editor-show-help)**(void )<br>Display editor help.  |
| void | **[editor_set_mode](Files-editor_8h#function-editor-set-mode)**(uint8_t mode)<br>Switch editor mode.  |
| void | **[tui_show_editor](Files-editor_8h#function-tui-show-editor)**(void )<br>Display text editor interface.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[EDITOR_MODE_TEXT](Files-editor_8h#define-editor-mode-text)**  |
|  | **[EDITOR_MODE_BASIC](Files-editor_8h#define-editor-mode-basic)**  |
|  | **[EDITOR_MODE_HEX](Files-editor_8h#define-editor-mode-hex)**  |
|  | **[EDITOR_MAX_FILE_SIZE](Files-editor_8h#define-editor-max-file-size)**  |
|  | **[EDITOR_LINE_SIZE](Files-editor_8h#define-editor-line-size)**  |
|  | **[EDITOR_MAX_LINES](Files-editor_8h#define-editor-max-lines)**  |
|  | **[EDITOR_CMD_QUIT](Files-editor_8h#define-editor-cmd-quit)**  |
|  | **[EDITOR_CMD_SAVE](Files-editor_8h#define-editor-cmd-save)**  |
|  | **[EDITOR_CMD_SAVE_QUIT](Files-editor_8h#define-editor-cmd-save-quit)**  |
|  | **[EDITOR_CMD_DELETE_LINE](Files-editor_8h#define-editor-cmd-delete-line)**  |
|  | **[EDITOR_CMD_PRINT](Files-editor_8h#define-editor-cmd-print)**  |
|  | **[EDITOR_CMD_HELP](Files-editor_8h#define-editor-cmd-help)**  |
|  | **[EDITOR_CMD_MODE_TEXT](Files-editor_8h#define-editor-cmd-mode-text)**  |
|  | **[EDITOR_CMD_MODE_BASIC](Files-editor_8h#define-editor-cmd-mode-basic)**  |
|  | **[EDITOR_CMD_MODE_HEX](Files-editor_8h#define-editor-cmd-mode-hex)**  |


## Functions Documentation

### function editor_init

```cpp
void editor_init(
    void 
)
```

Initialize the editor subsystem. 

### function editor_open

```cpp
int editor_open(
    const char * filename,
    uint8_t mode
)
```

Open a file in the editor. 

**Parameters**: 

  * **filename** Name of file to open 
  * **mode** Editor mode (EDITOR_MODE_TEXT, EDITOR_MODE_BASIC, EDITOR_MODE_HEX) 


**Return**: 0 on success, negative on error 

### function editor_run

```cpp
void editor_run(
    void 
)
```

Run the editor main loop. 

### function editor_get_state

```cpp
editor_state_t * editor_get_state(
    void 
)
```

Get current editor state. 

**Return**: Pointer to current editor state 

### function editor_run_basic

```cpp
void editor_run_basic(
    void 
)
```

Execute BASIC interpreter in current buffer. 

### function editor_list_basic

```cpp
void editor_list_basic(
    void 
)
```

List BASIC program from buffer. 

### function editor_save

```cpp
int editor_save(
    void 
)
```

Save current buffer to file. 

**Return**: 0 on success, negative on error 

### function editor_show_help

```cpp
void editor_show_help(
    void 
)
```

Display editor help. 

### function editor_set_mode

```cpp
void editor_set_mode(
    uint8_t mode
)
```

Switch editor mode. 

**Parameters**: 

  * **mode** New mode to switch to 


### function tui_show_editor

```cpp
void tui_show_editor(
    void 
)
```

Display text editor interface. 



## Macros Documentation

### define EDITOR_MODE_TEXT

```cpp
#define EDITOR_MODE_TEXT 0
```


### define EDITOR_MODE_BASIC

```cpp
#define EDITOR_MODE_BASIC 1
```


### define EDITOR_MODE_HEX

```cpp
#define EDITOR_MODE_HEX 2
```


### define EDITOR_MAX_FILE_SIZE

```cpp
#define EDITOR_MAX_FILE_SIZE 4096
```


### define EDITOR_LINE_SIZE

```cpp
#define EDITOR_LINE_SIZE 256
```


### define EDITOR_MAX_LINES

```cpp
#define EDITOR_MAX_LINES 64
```


### define EDITOR_CMD_QUIT

```cpp
#define EDITOR_CMD_QUIT 0
```


### define EDITOR_CMD_SAVE

```cpp
#define EDITOR_CMD_SAVE 1
```


### define EDITOR_CMD_SAVE_QUIT

```cpp
#define EDITOR_CMD_SAVE_QUIT 2
```


### define EDITOR_CMD_DELETE_LINE

```cpp
#define EDITOR_CMD_DELETE_LINE 3
```


### define EDITOR_CMD_PRINT

```cpp
#define EDITOR_CMD_PRINT 4
```


### define EDITOR_CMD_HELP

```cpp
#define EDITOR_CMD_HELP 5
```


### define EDITOR_CMD_MODE_TEXT

```cpp
#define EDITOR_CMD_MODE_TEXT 6
```


### define EDITOR_CMD_MODE_BASIC

```cpp
#define EDITOR_CMD_MODE_BASIC 7
```


### define EDITOR_CMD_MODE_HEX

```cpp
#define EDITOR_CMD_MODE_HEX 8
```


## Source code

```cpp
#ifndef KERNEL_EDITOR_H
#define KERNEL_EDITOR_H

#include "../../shared/types.h"

// Editor modes
#define EDITOR_MODE_TEXT    0
#define EDITOR_MODE_BASIC   1
#define EDITOR_MODE_HEX     2

// Editor buffer sizes
#define EDITOR_MAX_FILE_SIZE    4096
#define EDITOR_LINE_SIZE        256
#define EDITOR_MAX_LINES        64

// Editor commands
#define EDITOR_CMD_QUIT         0
#define EDITOR_CMD_SAVE         1
#define EDITOR_CMD_SAVE_QUIT    2
#define EDITOR_CMD_DELETE_LINE  3
#define EDITOR_CMD_PRINT        4
#define EDITOR_CMD_HELP         5
#define EDITOR_CMD_MODE_TEXT    6
#define EDITOR_CMD_MODE_BASIC   7
#define EDITOR_CMD_MODE_HEX     8

typedef struct editor_state
{
    char filename[128];
    char buffer[EDITOR_MAX_FILE_SIZE];
    char line_buffer[EDITOR_LINE_SIZE];
    uint32_t buffer_size;
    uint8_t mode;
    uint8_t modified;
    uint8_t running;
} editor_state_t;

void editor_init(void);

int editor_open(const char* filename, uint8_t mode);

void editor_run(void);

editor_state_t* editor_get_state(void);

void editor_run_basic(void);

void editor_list_basic(void);

int editor_save(void);

void editor_show_help(void);

void editor_set_mode(uint8_t mode);

void tui_show_editor(void);

#endif
```


-------------------------------

Updated on 2026-09-05 at 08:44:47 +0000
