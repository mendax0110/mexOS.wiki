---
title: kernel/mm/page.h

---

# kernel/mm/page.h



## Types

|                | Name           |
| -------------- | -------------- |
| typedef uint32_t page_directory_t[[PAGE_DIRECTORY_ENTRIES](Files/boot__defines_8h#define-page-directory-entries)](4096) | **[ALIGNED](Files/page_8h#typedef-aligned)**  |

## Types Documentation

### typedef ALIGNED

```cpp
typedef uint32_t page_table_t[PAGE_DIRECTORY_ENTRIES] ALIGNED(4096);
```





## Source code

```cpp
#ifndef KERNEL_PAGE_H
#define KERNEL_PAGE_H

#include "../arch/i686/boot_defines.h"
#include "../../shared/types.h"

typedef uint32_t page_directory_t[PAGE_DIRECTORY_ENTRIES] ALIGNED(4096);
typedef uint32_t page_table_t[PAGE_DIRECTORY_ENTRIES] ALIGNED(4096);

#endif // KERNEL_PAGE_H
```


-------------------------------

Updated on 2026-12-06 at 13:03:54 +0000
