---
title: kernel/apps/disk_installer.h

---

# kernel/apps/disk_installer.h



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[disk_installer_dialog](Files/disk__installer_8h#function-disk-installer-dialog)**(void )<br>Show interactive installer dialog for disk selection.  |


## Functions Documentation

### function disk_installer_dialog

```cpp
int disk_installer_dialog(
    void 
)
```

Show interactive installer dialog for disk selection. 

**Return**: Selected drive number (0-3), or -1 if user cancels/no disks 



## Source code

```cpp
#ifndef KERNEL_DISK_INSTALLER_H
#define KERNEL_DISK_INSTALLER_H

#include "../../shared/types.h"

int disk_installer_dialog(void);

#endif // KERNEL_DISK_INSTALLER_H
```


-------------------------------

Updated on 2026-11-15 at 14:09:38 +0000
