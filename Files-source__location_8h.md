---
title: kernel/include/source_location.h

---

# kernel/include/source_location.h



## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[__FILENAME__](Files/source__location_8h#define---filename--)** <br>Macro to get a representation of the current source file name (without the path).  |




## Macros Documentation

### define __FILENAME__

```cpp
#define __FILENAME__     (__builtin_strchr(__FILE__, '/') ?  \
    __builtin_strrchr(__FILE__, '/') + 1 : __FILE__)
```

Macro to get a representation of the current source file name (without the path). 

## Source code

```cpp
#ifndef KERNEL_SOURCE_LOCATION_H
#define KERNEL_SOURCE_LOCATION_H

#define __FILENAME__ (__builtin_strchr(__FILE__, '/') ?  \
    __builtin_strrchr(__FILE__, '/') + 1 : __FILE__)

#endif // KERNEL_SOURCE_LOCATION_H
```


-------------------------------

Updated on 2026-10-29 at 06:11:06 +0000
