---
title: user/init/init.h

---

# user/init/init.h



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files-init_8h#function-main)**(int argc, char ** argv)<br>Main entry point for the init process.  |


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
#ifndef USER_INIT_H
#define USER_INIT_H

int main(int argc, char** argv);

#endif
```


-------------------------------

Updated on 2026-08-31 at 17:54:09 +0000
