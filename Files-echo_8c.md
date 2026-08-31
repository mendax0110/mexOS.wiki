---
title: user/bin/echo.c

---

# user/bin/echo.c



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files-echo_8c#function-main)**(int argc, char ** argv)<br>Main entry point for the init process.  |


## Functions Documentation

### function main

```cpp
int main(
    int argc,
    char ** argv
)
```

Main entry point for the init process. 

**Parameters**: 

  * **argc** The number of command-line arguments 
  * **argv** The array of command-line arguments 


**Return**: Exit code 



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

Updated on 2026-08-31 at 17:57:29 +0000
