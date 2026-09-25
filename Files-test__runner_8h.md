---
title: user/lib/tests/test_runner.h

---

# user/lib/tests/test_runner.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[test_registry_entry](Classes-structtest__registry__entry)** <br>Struct to represent a test registry entry.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[run_all_tests](Files-test__runner_8h#function-run-all-tests)**(void )<br>Runs all registered test suites and their test cases.  |
| void | **[run_all_tests_console](Files-test__runner_8h#function-run-all-tests-console)**(void )<br>Runs all registered test suites and their test cases with console output.  |
| void | **[run_suite_console](Files-test__runner_8h#function-run-suite-console)**(const char * name)<br>Runs a specific test suite by name with console output.  |
| void | **[run_single_test_console](Files-test__runner_8h#function-run-single-test-console)**(const char * suite_name, const char * test_name)<br>Runs a specific test case by suite name and test case name with console output.  |
| struct test_suite * | **[test_get_suite_by_name](Files-test__runner_8h#function-test-get-suite-by-name)**(const char * name)<br>Retrieves a test suite by its name.  |
| int | **[test_run_single](Files-test__runner_8h#function-test-run-single)**(const char * suite_name, const char * test_name)<br>Runs a specific test case by suite name and test case name.  |
| const [test_registry_entry](Classes-structtest__registry__entry) * | **[test_get_registry](Files-test__runner_8h#function-test-get-registry)**(size_t * count)<br>Retrieves the test registry and its count.  |
| uint32_t | **[test_case_count](Files-test__runner_8h#function-test-case-count)**(const struct test_case * cases)<br>Counts the number of test cases in a given test suite.  |


## Functions Documentation

### function run_all_tests

```cpp
void run_all_tests(
    void 
)
```

Runs all registered test suites and their test cases. 

### function run_all_tests_console

```cpp
void run_all_tests_console(
    void 
)
```

Runs all registered test suites and their test cases with console output. 

### function run_suite_console

```cpp
void run_suite_console(
    const char * name
)
```

Runs a specific test suite by name with console output. 

**Parameters**: 

  * **name** The name of the test suite to run 


### function run_single_test_console

```cpp
void run_single_test_console(
    const char * suite_name,
    const char * test_name
)
```

Runs a specific test case by suite name and test case name with console output. 

**Parameters**: 

  * **suite_name** The name of the test suite 
  * **test_name** The name of the test case 


### function test_get_suite_by_name

```cpp
struct test_suite * test_get_suite_by_name(
    const char * name
)
```

Retrieves a test suite by its name. 

**Parameters**: 

  * **name** The name of the test suite 


**Return**: Pointer to the test suite, or NULL if not found 

### function test_run_single

```cpp
int test_run_single(
    const char * suite_name,
    const char * test_name
)
```

Runs a specific test case by suite name and test case name. 

**Parameters**: 

  * **suite_name** The name of the test suite 
  * **test_name** The name of the test case 


**Return**: 0 on success, otherwise failure 

### function test_get_registry

```cpp
const test_registry_entry * test_get_registry(
    size_t * count
)
```

Retrieves the test registry and its count. 

**Parameters**: 

  * **count** Pointer to a size_t variable to store the number of test suites 


**Return**: Pointer to the array of test registry entries 

### function test_case_count

```cpp
uint32_t test_case_count(
    const struct test_case * cases
)
```

Counts the number of test cases in a given test suite. 

**Parameters**: 

  * **cases** Pointer to the array of test cases 


**Return**: The number of test cases in the array 



## Source code

```cpp
#ifndef USER_TEST_RUNNER_H
#define USER_TEST_RUNNER_H

#include "test_framework.h"

typedef struct
{
    const char* name;
    const char* description;
    struct test_suite* (*get_suite)(void);
} test_registry_entry;

void run_all_tests(void);

void run_all_tests_console(void);

void run_suite_console(const char* name);

void run_single_test_console(const char* suite_name, const char* test_name);

struct test_suite* test_get_suite_by_name(const char* name);

int test_run_single(const char* suite_name, const char* test_name);

const test_registry_entry* test_get_registry(size_t* count);

uint32_t test_case_count(const struct test_case* cases);

#endif
```


-------------------------------

Updated on 2026-09-25 at 15:14:33 +0000
