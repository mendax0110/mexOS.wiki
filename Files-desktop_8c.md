---
title: user/bin/desktop.c

---

# user/bin/desktop.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[applet_map](Classes/structapplet__map)** <br>Structure to map applet names to their corresponding binary paths and desktop actions.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[do_launch_app](Files/desktop_8c#function-do-launch-app)**(const char * path, const char * name)<br>Launch an application by forking a new process and executing the specified binary.  |
| int | **[main](Files/desktop_8c#function-main)**(void )<br>The main entry point of the desktop application.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| const struct applet_map[] | **[applet_map](Files/desktop_8c#variable-applet-map)** <br>Array of applet mappings, associating applet names with their binary paths and desktop actions.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[APPLET_NUM](Files/desktop_8c#define-applet-num)**  |


## Functions Documentation

### function do_launch_app

```cpp
static void do_launch_app(
    const char * path,
    const char * name
)
```

Launch an application by forking a new process and executing the specified binary. 

**Parameters**: 

  * **path** The path to the binary to execute 
  * **name** The name of the application (used as argv[0]) 


### function main

```cpp
int main(
    void 
)
```

The main entry point of the desktop application. 

**Return**: Exit status code. 


## Attributes Documentation

### variable applet_map

```cpp
static const struct applet_map[] applet_map = {
    { .name = "terminal",   .path = "/bin/terminal",    .action = DESKTOP_ACTION_TERMINAL },
    { .name = "calculator", .path = "/bin/calc",        .action = DESKTOP_ACTION_CALCULATOR },
    { .name = "filemgr",        .path = "/bin/filemgr",     .action = DESKTOP_ACTION_FILE_MANAGER },
    { .name = "taskman",        .path = "/bin/taskman",     .action = DESKTOP_ACTION_TASK_MANAGER },
    { .name = "settings",   .path = "/bin/settings",    .action = DESKTOP_ACTION_SETTINGS },
};
```

Array of applet mappings, associating applet names with their binary paths and desktop actions. 


## Macros Documentation

### define APPLET_NUM

```cpp
#define APPLET_NUM sizeof(applet_map) / sizeof(applet_map[0])
```


## Source code

```cpp
#include "../lib/ui/display.h"

static void do_launch_app(const char* path, const char* name)
{
    const int child = fork();
    if (child == 0)
    {
        const char* argv[] = { name, NULL };
        execv(path, argv);
        exit(127);
    }
}

struct applet_map
{
    const char* name;
    const char* path;
    enum desktop_action action;
};

static const struct applet_map applet_map[] = {
    { .name = "terminal",   .path = "/bin/terminal",    .action = DESKTOP_ACTION_TERMINAL },
    { .name = "calculator", .path = "/bin/calc",        .action = DESKTOP_ACTION_CALCULATOR },
    { .name = "filemgr",        .path = "/bin/filemgr",     .action = DESKTOP_ACTION_FILE_MANAGER },
    { .name = "taskman",        .path = "/bin/taskman",     .action = DESKTOP_ACTION_TASK_MANAGER },
    { .name = "settings",   .path = "/bin/settings",    .action = DESKTOP_ACTION_SETTINGS },
};

#define APPLET_NUM sizeof(applet_map) / sizeof(applet_map[0])

int main(void)
{
    const int event_port = display_create_event_port();
    if (event_port < 0) return 1;

    display_register_desktop(event_port);

    while (1)
    {
        struct display_packet event;
        if (display_poll_event(event_port, &event))
        {
            if (event.type == DISPLAY_EVENT_ACTION)
            {
                for (size_t i = 0; i < APPLET_NUM; i++)
                {
                    if (applet_map[i].action == event.a)
                    {
                        do_launch_app(applet_map[i].path, applet_map[i].name);
                        break;
                    }
                }
            }
        }

        int status = 0;
        while (waitpid(-1, &status, WAIT_NOHANG) > 0) { }
        yield();
    }
}
```


-------------------------------

Updated on 2026-11-01 at 09:59:13 +0000
