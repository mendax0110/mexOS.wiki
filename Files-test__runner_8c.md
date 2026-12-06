---
title: user/lib/tests/test_runner.c

---

# user/lib/tests/test_runner.c



## Functions

|                | Name           |
| -------------- | -------------- |
| struct test_suite * | **[test_user_helpers_get_suite](Files/test__runner_8c#function-test-user-helpers-get-suite)**(void ) |
| struct test_suite * | **[test_get_suite_by_name](Files/test__runner_8c#function-test-get-suite-by-name)**(const char * name)<br>Retrieves a test suite by its name.  |
| const [test_registry_entry](Classes/structtest__registry__entry) * | **[test_get_registry](Files/test__runner_8c#function-test-get-registry)**(size_t * count)<br>Retrieves the test registry and its count.  |
| int | **[test_run_single](Files/test__runner_8c#function-test-run-single)**(const char * suite_name, const char * test_name)<br>Runs a specific test case by suite name and test case name.  |
| void | **[run_all_tests](Files/test__runner_8c#function-run-all-tests)**(void )<br>Runs all registered test suites and their test cases.  |
| void | **[run_all_tests_console](Files/test__runner_8c#function-run-all-tests-console)**(void )<br>Runs all registered test suites and their test cases with console output.  |
| void | **[run_suite_console](Files/test__runner_8c#function-run-suite-console)**(const char * name)<br>Runs a specific test suite by name with console output.  |
| void | **[run_single_test_console](Files/test__runner_8c#function-run-single-test-console)**(const char * suite_name, const char * test_name)<br>Runs a specific test case by suite name and test case name with console output.  |
| uint32_t | **[test_case_count](Files/test__runner_8c#function-test-case-count)**(const struct test_case * cases)<br>Counts the number of test cases in a given test suite.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| const [test_registry_entry](Classes/structtest__registry__entry)[] | **[test_registry](Files/test__runner_8c#variable-test-registry)**  |
| const size_t | **[TEST_SUITE_COUNT](Files/test__runner_8c#variable-test-suite-count)**  |


## Functions Documentation

### function test_user_helpers_get_suite

```cpp
struct test_suite * test_user_helpers_get_suite(
    void 
)
```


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


## Attributes Documentation

### variable test_registry

```cpp
static const test_registry_entry[] test_registry =
{
    { .name = "helpers", .description = "Userspace helper tests", .get_suite = test_user_helpers_get_suite },
};
```


### variable TEST_SUITE_COUNT

```cpp
static const size_t TEST_SUITE_COUNT = sizeof(test_registry) / sizeof(test_registry[0]);
```



## Source code

```cpp
#include "test_runner.h"

struct test_suite* test_user_helpers_get_suite(void);

static const test_registry_entry test_registry[] =
{
    { .name = "helpers", .description = "Userspace helper tests", .get_suite = test_user_helpers_get_suite },
};

static const size_t TEST_SUITE_COUNT = sizeof(test_registry) / sizeof(test_registry[0]);

struct test_suite* test_get_suite_by_name(const char* name)
{
    for (size_t i = 0; i < TEST_SUITE_COUNT; i++)
    {
        if (user_strcmp(name, test_registry[i].name) == 0)
        {
            return test_registry[i].get_suite();
        }
    }

    return NULL;
}

const test_registry_entry* test_get_registry(size_t* count)
{
    *count = TEST_SUITE_COUNT;
    return test_registry;
}

int test_run_single(const char* suite_name, const char* test_name)
{
    struct test_suite* suite = test_get_suite_by_name(suite_name);
    if (!suite)
    {
        return -1;
    }

    for (uint32_t i = 0; i < suite->count; i++)
    {
        if (suite->cases[i].name && user_strcmp(suite->cases[i].name, test_name) == 0)
        {
            return test_run_case(suite->cases[i].name, suite->cases[i].func);
        }
    }

    return -1;
}

void run_all_tests(void)
{
    test_init();
    for (size_t i = 0; i < TEST_SUITE_COUNT; i++)
    {
        test_run_suite(test_registry[i].get_suite());
    }
    test_summary();
}

void run_all_tests_console(void)
{
    run_all_tests();
}

void run_suite_console(const char* name)
{
    test_init_console();
    struct test_suite* suite = test_get_suite_by_name(name);
    if (suite)
    {
        test_run_suite(suite);
        test_summary();
    }
}

void run_single_test_console(const char* suite_name, const char* test_name)
{
    test_init_console();
    test_run_single(suite_name, test_name);
    test_summary();
}

uint32_t test_case_count(const struct test_case* cases)
{
    uint32_t count = 0;
    while (cases[count].name != NULL)
    {
        count++;
    }
    return count;
}
```


-------------------------------

Updated on 2026-12-06 at 13:03:54 +0000
