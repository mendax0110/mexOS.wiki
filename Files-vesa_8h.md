---
title: kernel/drivers/video/vesa.h

---

# kernel/drivers/video/vesa.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vesa_init](Files/vesa_8h#function-vesa-init)**(void * mboot_info)<br>Initialize VESA/VBE framebuffer driver from multiboot info.  |
| bool | **[vesa_is_available](Files/vesa_8h#function-vesa-is-available)**(void )<br>Check if VESA framebuffer is available.  |
| bool | **[vesa_get_mode_info](Files/vesa_8h#function-vesa-get-mode-info)**(struct vesa_mode_info * info)<br>Get current video mode information.  |
| uint32_t | **[vesa_get_framebuffer](Files/vesa_8h#function-vesa-get-framebuffer)**(void )<br>Get framebuffer physical address.  |
| uint32_t | **[vesa_get_framebuffer_size](Files/vesa_8h#function-vesa-get-framebuffer-size)**(void )<br>Get framebuffer size in bytes.  |
| void | **[vesa_plot_pixel](Files/vesa_8h#function-vesa-plot-pixel)**(uint32_t x, uint32_t y, uint32_t color)<br>Plot a pixel at specified coordinates.  |
| void | **[vesa_draw_hline](Files/vesa_8h#function-vesa-draw-hline)**(uint32_t x1, uint32_t x2, uint32_t y, uint32_t color)<br>Draw horizontal line.  |
| void | **[vesa_draw_vline](Files/vesa_8h#function-vesa-draw-vline)**(uint32_t x, uint32_t y1, uint32_t y2, uint32_t color)<br>Draw vertical line.  |
| void | **[vesa_draw_rect](Files/vesa_8h#function-vesa-draw-rect)**(uint32_t x, uint32_t y, uint32_t width, uint32_t height, uint32_t color)<br>Draw filled rectangle.  |
| void | **[vesa_clear_screen](Files/vesa_8h#function-vesa-clear-screen)**(uint32_t color)<br>Clear entire screen with color.  |
| uint32_t | **[vesa_rgb](Files/vesa_8h#function-vesa-rgb)**(uint8_t r, uint8_t g, uint8_t b)<br>Convert RGB to 32-bit color value.  |
| uint32_t | **[vesa_get_width](Files/vesa_8h#function-vesa-get-width)**(void )<br>Get screen width.  |
| uint32_t | **[vesa_get_height](Files/vesa_8h#function-vesa-get-height)**(void )<br>Get screen height.  |
| uint8_t | **[vesa_get_bpp](Files/vesa_8h#function-vesa-get-bpp)**(void )<br>Get bits per pixel.  |
| void | **[vesa_shutdown](Files/vesa_8h#function-vesa-shutdown)**(void )<br>Shutdown VESA framebuffer driver.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[VESA_MAX_MODES](Files/vesa_8h#define-vesa-max-modes)**  |


## Functions Documentation

### function vesa_init

```cpp
void vesa_init(
    void * mboot_info
)
```

Initialize VESA/VBE framebuffer driver from multiboot info. 

**Parameters**: 

  * **mboot_info** Pointer to multiboot information structure 


### function vesa_is_available

```cpp
bool vesa_is_available(
    void 
)
```

Check if VESA framebuffer is available. 

**Return**: bool true if framebuffer available, false otherwise 

### function vesa_get_mode_info

```cpp
bool vesa_get_mode_info(
    struct vesa_mode_info * info
)
```

Get current video mode information. 

**Parameters**: 

  * **info** Pointer to vesa_mode_info structure to fill 


**Return**: bool true if successful, false if no framebuffer 

### function vesa_get_framebuffer

```cpp
uint32_t vesa_get_framebuffer(
    void 
)
```

Get framebuffer physical address. 

**Return**: uint32_t Physical address of framebuffer, 0 if unavailable 

### function vesa_get_framebuffer_size

```cpp
uint32_t vesa_get_framebuffer_size(
    void 
)
```

Get framebuffer size in bytes. 

**Return**: uint32_t Size of framebuffer in bytes 

### function vesa_plot_pixel

```cpp
void vesa_plot_pixel(
    uint32_t x,
    uint32_t y,
    uint32_t color
)
```

Plot a pixel at specified coordinates. 

**Parameters**: 

  * **x** X coordinate 
  * **y** Y coordinate 
  * **color** 32-bit ARGB color value 


### function vesa_draw_hline

```cpp
void vesa_draw_hline(
    uint32_t x1,
    uint32_t x2,
    uint32_t y,
    uint32_t color
)
```

Draw horizontal line. 

**Parameters**: 

  * **x1** Starting X coordinate 
  * **x2** Ending X coordinate 
  * **y** Y coordinate 
  * **color** 32-bit ARGB color value 


### function vesa_draw_vline

```cpp
void vesa_draw_vline(
    uint32_t x,
    uint32_t y1,
    uint32_t y2,
    uint32_t color
)
```

Draw vertical line. 

**Parameters**: 

  * **x** X coordinate 
  * **y1** Starting Y coordinate 
  * **y2** Ending Y coordinate 
  * **color** 32-bit ARGB color value 


### function vesa_draw_rect

```cpp
void vesa_draw_rect(
    uint32_t x,
    uint32_t y,
    uint32_t width,
    uint32_t height,
    uint32_t color
)
```

Draw filled rectangle. 

**Parameters**: 

  * **x** X coordinate 
  * **y** Y coordinate 
  * **width** Rectangle width 
  * **height** Rectangle height 
  * **color** 32-bit ARGB color value 


### function vesa_clear_screen

```cpp
void vesa_clear_screen(
    uint32_t color
)
```

Clear entire screen with color. 

**Parameters**: 

  * **color** 32-bit ARGB color value 


### function vesa_rgb

```cpp
uint32_t vesa_rgb(
    uint8_t r,
    uint8_t g,
    uint8_t b
)
```

Convert RGB to 32-bit color value. 

**Parameters**: 

  * **r** Red component (0-255) 
  * **g** Green component (0-255) 
  * **b** Blue component (0-255) 


**Return**: uint32_t 32-bit color value 

### function vesa_get_width

```cpp
uint32_t vesa_get_width(
    void 
)
```

Get screen width. 

**Return**: uint32_t Width in pixels 

### function vesa_get_height

```cpp
uint32_t vesa_get_height(
    void 
)
```

Get screen height. 

**Return**: uint32_t Height in pixels 

### function vesa_get_bpp

```cpp
uint8_t vesa_get_bpp(
    void 
)
```

Get bits per pixel. 

**Return**: uint8_t Bits per pixel (typically 24 or 32) 

### function vesa_shutdown

```cpp
void vesa_shutdown(
    void 
)
```

Shutdown VESA framebuffer driver. 



## Macros Documentation

### define VESA_MAX_MODES

```cpp
#define VESA_MAX_MODES 64
```


## Source code

```cpp
#ifndef KERNEL_VESA_H
#define KERNEL_VESA_H

#include "../../../shared/types.h"
#include "../../../shared/video_abi.h"

#define VESA_MAX_MODES      64

void vesa_init(void* mboot_info);

bool vesa_is_available(void);

bool vesa_get_mode_info(struct vesa_mode_info* info);

uint32_t vesa_get_framebuffer(void);

uint32_t vesa_get_framebuffer_size(void);

void vesa_plot_pixel(uint32_t x, uint32_t y, uint32_t color);

void vesa_draw_hline(uint32_t x1, uint32_t x2, uint32_t y, uint32_t color);

void vesa_draw_vline(uint32_t x, uint32_t y1, uint32_t y2, uint32_t color);

void vesa_draw_rect(uint32_t x, uint32_t y, uint32_t width, uint32_t height, uint32_t color);

void vesa_clear_screen(uint32_t color);

uint32_t vesa_rgb(uint8_t r, uint8_t g, uint8_t b);

uint32_t vesa_get_width(void);

uint32_t vesa_get_height(void);

uint8_t vesa_get_bpp(void);

void vesa_shutdown(void);

#endif//KERNEL_VESA_H
```


-------------------------------

Updated on 2026-12-06 at 13:41:27 +0000
