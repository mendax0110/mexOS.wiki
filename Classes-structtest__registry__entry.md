---
title: test_registry_entry
summary: Struct to represent a test registry entry. 

---

# test_registry_entry



Struct to represent a test registry entry. 


`#include <test_runner.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const char * | **[name](Classes-structtest__registry__entry#variable-name)**  |
| const char * | **[description](Classes-structtest__registry__entry#variable-description)**  |
| struct test_suite *(*)(void) | **[get_suite](Classes-structtest__registry__entry#variable-get-suite)**  |

## Public Attributes Documentation

### variable name

```cpp
const char * name;
```


### variable description

```cpp
const char * description;
```


### variable get_suite

```cpp
struct test_suite *(*)(void) get_suite;
```


-------------------------------

Updated on 2026-09-13 at 15:33:07 +0000