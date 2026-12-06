---
title: user/lib/tests/test_framework.h

---

# user/lib/tests/test_framework.h



## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[TEST_FRAMEWORK_STRCMP](Files/test__framework_8h#define-test-framework-strcmp)**  |
|  | **[TEST_FRAMEWORK_MEMCMP](Files/test__framework_8h#define-test-framework-memcmp)**  |




## Macros Documentation

### define TEST_FRAMEWORK_STRCMP

```cpp
#define TEST_FRAMEWORK_STRCMP user_strcmp
```


### define TEST_FRAMEWORK_MEMCMP

```cpp
#define TEST_FRAMEWORK_MEMCMP user_memcmp
```


## Source code

```cpp
#ifndef USER_TEST_FRAMEWORK_H
#define USER_TEST_FRAMEWORK_H

#include "../runtime.h"

#define TEST_FRAMEWORK_STRCMP user_strcmp
#define TEST_FRAMEWORK_MEMCMP user_memcmp
#include "../shared/test_framework.h"

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:40:46 +0000
