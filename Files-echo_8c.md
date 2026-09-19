---
title: user/bin/echo.c

---

# user/bin/echo.c



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files-echo_8c#function-main)**(const int argc, char ** argv)<br>The main function of the echo application. It prints the command line arguments to the standard output, separated by spaces.  |


## Functions Documentation

### function main

```cpp
int main(
    const int argc,
    char ** argv
)
```

The main function of the echo application. It prints the command line arguments to the standard output, separated by spaces. 

**Parameters**: 

  * **argc** The number of command line arguments 
  * **argv** The array of command line argument strings 


**Return**: Exit status code 



## Source code

```cpp
#include "runtime.h"

int main(const int argc, char** argv)
{
    for (int i = 1; i < argc; i++)
    {
        user_print(argv[i]);
        if (i + 1 < argc)
        {
            user_putc(' ');
        }
    }

    user_putc('\n');
    return 0;
}
```


-------------------------------

Updated on 2026-09-19 at 13:49:23 +0000
