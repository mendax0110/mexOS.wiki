---
title: kernel/apps/disk_installer.h

---

# kernel/apps/disk_installer.h



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[disk_installer_dialog](Files/disk__installer_8h#function-disk-installer-dialog)**(void )<br>Show interactive installer dialog for disk selection.  |
| int | **[disk_installer_install_dialog](Files/disk__installer_8h#function-disk-installer-install-dialog)**(void )<br>Show interactive installer dialog for disk installation.  |


## Functions Documentation

### function disk_installer_dialog

```cpp
int disk_installer_dialog(
    void 
)
```

Show interactive installer dialog for disk selection. 

**Return**: Selected drive number (0-3), or -1 if user cancels/no disks 

### function disk_installer_install_dialog

```cpp
int disk_installer_install_dialog(
    void 
)
```

Show interactive installer dialog for disk installation. 

**Return**: Selected drive number (0-3), or -1 if user cancels/no disks 



## Source code

```cpp
#ifndef KERNEL_DISK_INSTALLER_H
#define KERNEL_DISK_INSTALLER_H

#include "../../shared/types.h"

int disk_installer_dialog(void);

int disk_installer_install_dialog(void);

#endif // KERNEL_DISK_INSTALLER_H
```


-------------------------------

Updated on 2026-12-06 at 13:26:10 +0000
