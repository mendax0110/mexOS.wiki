---
title: user/bin/sh.c

---

# user/bin/sh.c



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[parse_args](Files/sh_8c#function-parse-args)**(char * line, char * argv[])<br>Parse a command line into arguments.  |
| void | **[shell_prompt](Files/sh_8c#function-shell-prompt)**(void )<br>Display the shell prompt with user and current directory information.  |
| int | **[shell_read_line](Files/sh_8c#function-shell-read-line)**(char * buffer, const size_t size)<br>Read a line of input from the user, handling backspace and line editing.  |
| int | **[resolve_program_path](Files/sh_8c#function-resolve-program-path)**(const char * command, char * path, const size_t path_size)<br>Resolve the full path of a program based on its name.  |
| int | **[run_external](Files/sh_8c#function-run-external)**(const int argc, char * argv[])<br>Run an external command, optionally in the background.  |
| int | **[exec_resolved](Files/sh_8c#function-exec-resolved)**(char * argv[])<br>Execute a command that has already been resolved to a full path.  |
| int | **[run_pipeline](Files/sh_8c#function-run-pipeline)**(char * left_line, char * right_line)<br>Run a pipeline of two commands.  |
| int | **[run_builtin](Files/sh_8c#function-run-builtin)**(const int argc, char * argv[], bool * handled)<br>Run a built-in command.  |
| int | **[main](Files/sh_8c#function-main)**(const int argc, char ** argv)<br>The main entry point of the shell.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[SH_BUFFER_SIZE](Files/sh_8c#define-sh-buffer-size)**  |
|  | **[SH_MAX_ARGS](Files/sh_8c#define-sh-max-args)**  |
|  | **[SH_HELP_MAX_PROGRAMS](Files/sh_8c#define-sh-help-max-programs)**  |


## Functions Documentation

### function parse_args

```cpp
static int parse_args(
    char * line,
    char * argv[]
)
```

Parse a command line into arguments. 

**Parameters**: 

  * **line** The command line to parse 
  * **argv** The array to store the parsed arguments 


**Return**: The number of arguments parsed 

### function shell_prompt

```cpp
static void shell_prompt(
    void 
)
```

Display the shell prompt with user and current directory information. 

### function shell_read_line

```cpp
static int shell_read_line(
    char * buffer,
    const size_t size
)
```

Read a line of input from the user, handling backspace and line editing. 

**Parameters**: 

  * **buffer** The buffer to store the input line 
  * **size** The size of the buffer 


**Return**: The number of characters read, or -1 on error 

### function resolve_program_path

```cpp
static int resolve_program_path(
    const char * command,
    char * path,
    const size_t path_size
)
```

Resolve the full path of a program based on its name. 

**Parameters**: 

  * **command** The name of the program to resolve. 
  * **path** The buffer to store the resolved path. 
  * **path_size** The size of the path buffer. 


**Return**: 0 on success, -1 on failure. 

### function run_external

```cpp
static int run_external(
    const int argc,
    char * argv[]
)
```

Run an external command, optionally in the background. 

**Parameters**: 

  * **argc** The number of arguments. 
  * **argv** The array of argument strings. 


**Return**: The exit status of the command, or -1 on error. 

### function exec_resolved

```cpp
static int exec_resolved(
    char * argv[]
)
```

Execute a command that has already been resolved to a full path. 

**Parameters**: 

  * **argv** The array of argument strings. 


**Return**: The exit status of the command, or -1 on error. 

### function run_pipeline

```cpp
static int run_pipeline(
    char * left_line,
    char * right_line
)
```

Run a pipeline of two commands. 

**Parameters**: 

  * **left_line** The command line for the left-hand side of the pipeline. 
  * **right_line** The command line for the right-hand side of the pipeline. 


**Return**: The exit status of the pipeline, or 1 on error. 

### function run_builtin

```cpp
static int run_builtin(
    const int argc,
    char * argv[],
    bool * handled
)
```

Run a built-in command. 

**Parameters**: 

  * **argc** The number of arguments. 
  * **argv** The array of argument strings. 
  * **handled** A pointer to a boolean that will be set to true if the command is handled. 


**Return**: The exit status of the command, or -1 on error. 

### function main

```cpp
int main(
    const int argc,
    char ** argv
)
```

The main entry point of the shell. 

**Parameters**: 

  * **argc** The argument count (unused). 
  * **argv** The argument vector (unused). 


**Return**: Exit status code. 



## Macros Documentation

### define SH_BUFFER_SIZE

```cpp
#define SH_BUFFER_SIZE 256
```


### define SH_MAX_ARGS

```cpp
#define SH_MAX_ARGS 16
```


### define SH_HELP_MAX_PROGRAMS

```cpp
#define SH_HELP_MAX_PROGRAMS 64
```


## Source code

```cpp
#include "runtime.h"
#include "../../shared/user_abi.h"
#include "../shared/math.h"
#include "../shared/string_utils.h"

#define SH_BUFFER_SIZE 256
#define SH_MAX_ARGS 16
#define SH_HELP_MAX_PROGRAMS 64

static int parse_args(char* line, char* argv[])
{
    int argc = 0;
    char* p = line;

    while (*p && argc < SH_MAX_ARGS)
    {
        while (*p == ' ')
        {
            p++;
        }

        if (*p == '\0')
        {
            break;
        }

        argv[argc++] = p;
        while (*p && *p != ' ')
        {
            p++;
        }

        if (*p)
        {
            *p++ = '\0';
        }
    }

    argv[argc] = NULL;
    return argc;
}

static void shell_prompt(void)
{
    struct user_info info;
    char cwd[128];

    if (getuser(&info) >= 0)
    {
        const char* path = user_get_directory_path();
        user_print(info.username);
        user_print("@mexOS:");
        user_print(path);
        user_print("$ ");
        return;
    }

    if (getcwd(cwd, sizeof(cwd)) >= 0)
    {
        user_print(cwd);
        user_print("$ ");
        return;
    }

    user_print("sh$ ");
}

static int shell_read_line(char* buffer, const size_t size)
{
    size_t pos = 0;

    while (1)
    {
        char ch = 0;
        const int result = read(STDIN_FILENO, &ch, 1);
        if (result < 0)
        {
            return -1;
        }

        if (result == 0)
        {
            continue;
        }

        if (ch == '\r')
        {
            continue;
        }

        if (ch == '\n')
        {
            user_putc('\n');
            buffer[pos] = '\0';
            return (int)pos;
        }

        if (ch == '\b')
        {
            if (pos > 0)
            {
                pos--;
                user_print("\b \b");
            }
            continue;
        }

        if (ch < 0x20 || ch >= 0x7F || pos + 1 >= size)
        {
            continue;
        }

        buffer[pos++] = ch;
        user_putc(ch);
    }
}

static int resolve_program_path(const char* command, char* path, const size_t path_size)
{
    if (!command || !path || path_size == 0)
    {
        return -1;
    }

    struct fs_stat info;
    if (user_has_slash(command))
    {
        if (stat(command, &info) == 0 && info.type == FS_ABI_TYPE_FILE)
        {
            copy_string(path, path_size, command);
            return 0;
        }

        return -1;
    }

    if (stat(command, &info) == 0 && info.type == FS_ABI_TYPE_FILE)
    {
        copy_string(path, path_size, command);
        return 0;
    }

    copy_string(path, path_size, "/bin/");
    const size_t cmd_len = user_strlen(command);
    if (cmd_len + 5 >= path_size)
    {
        return -1;
    }

    append_string(path, path_size, command);

    if (stat(path, &info) == 0 && info.type == FS_ABI_TYPE_FILE)
    {
        return 0;
    }

    return -1;
}

static int run_external(const int argc, char* argv[])
{
    const bool background = argc > 1 && user_streq(argv[argc - 1], "&");
    if (background) argv[argc - 1] = NULL;
    char path[128];
    if (resolve_program_path(argv[0], path, sizeof(path)) != 0)
    {
        return -1;
    }

    const int child = fork();
    if (child < 0)
    {
        user_println("sh: fork failed");
        return 1;
    }

    if (child == 0)
    {
        if (execv(path, (const char* const*)argv) < 0)
        {
            user_print("sh: failed to exec ");
            user_println(path);
            exit(127);
        }

        exit(127);
    }

    if (background)
    {
        setpgid(child, child);
        user_print("[");
        user_print_dec(child);
        user_println("]");
        return 0;
    }

    int status = 0;
    if (wait(child, &status) < 0)
    {
        user_println("sh: wait failed");
        return 1;
    }

    UNUSED(argc);
    return status;
}

static int exec_resolved(char* argv[])
{
    char path[128];
    if (resolve_program_path(argv[0], path, sizeof(path)) != 0)
    {
        user_print("sh: command not found: ");
        user_println(argv[0]);
        return -1;
    }
    execv(path, (const char* const*)argv);
    return -1;
}

static int run_pipeline(char* left_line, char* right_line)
{
    char* left_args[SH_MAX_ARGS + 1];
    char* right_args[SH_MAX_ARGS + 1];
    if (parse_args(left_line, left_args) == 0 || parse_args(right_line, right_args) == 0)
    {
        return 1;
    }

    int fds[2];
    if (pipe(fds) < 0)
    {
        user_println("sh: pipe failed");
        return 1;
    }

    const int left = fork();
    if (left == 0)
    {
        dup2(fds[1], STDOUT_FILENO);
        close(fds[0]);
        close(fds[1]);
        exec_resolved(left_args);
        exit(127);
    }

    const int right = fork();
    if (right == 0)
    {
        dup2(fds[0], STDIN_FILENO);
        close(fds[0]);
        close(fds[1]);
        exec_resolved(right_args);
        exit(127);
    }

    close(fds[0]);
    close(fds[1]);
    if (left < 0 || right < 0) return 1;
    setpgid(left, left);
    setpgid(right, left);
    int status = 0;
    wait(left, &status);
    wait(right, &status);
    return status;
}

static int run_builtin(const int argc, char* argv[], bool* handled)
{
    *handled = true;

    if (user_streq(argv[0], "exit"))
    {
        return argc > 1 ? parse_int(argv[1]) : 0;
    }

    if (user_streq(argv[0], "cd"))
    {
        if (chdir(argc > 1 ? argv[1] : "/") < 0)
        {
            user_println("sh: cd failed");
            return 1;
        }
        return 0;
    }

    if (user_streq(argv[0], "help"))
    {
        user_println("Built-ins: cd exit help");
        user_println("Kernel commands: login, disksetup, shutdown, reboot");
        struct fs_dirent programs[SH_HELP_MAX_PROGRAMS];
        const int count = readdir("/bin", programs, SH_HELP_MAX_PROGRAMS);
        if (count < 0)
        {
            user_println("Programs: unable to read /bin");
            return 1;
        }

        user_println("Installed programs:");
        for (int i = 0; i < count; i++)
        {
            if (programs[i].type != FS_ABI_TYPE_FILE)
            {
                continue;
            }
            user_print("  ");
            user_println(programs[i].name);
        }
        return 0;
    }

    *handled = false;
    return -1;
}

int main(const int argc, char** argv)
{
    UNUSED(argc);
    UNUSED(argv);

    user_println("[sh] mexOS user shell");

    char line[SH_BUFFER_SIZE];
    char* args[SH_MAX_ARGS + 1];

    while (1)
    {
        int child_status = 0;
        while (waitpid(-1, &child_status, WAIT_NOHANG) > 0)
        {
        }
        shell_prompt();

        const int line_len = shell_read_line(line, sizeof(line));
        if (line_len < 0)
        {
            user_println("sh: input error");
            return 1;
        }

        if (line_len == 0)
        {
            continue;
        }

        char* pipeline = NULL;
        for (int i = 0; i < line_len; i++)
        {
            if (line[i] == '|')
            {
                pipeline = &line[i];
                break;
            }
        }
        if (pipeline)
        {
            *pipeline = '\0';
            run_pipeline(line, pipeline + 1);
            continue;
        }

        const int arg_count = parse_args(line, args);
        if (arg_count == 0)
        {
            continue;
        }

        bool handled = false;
        const int builtin_rc = run_builtin(arg_count, args, &handled);
        if (handled)
        {
            if (user_streq(args[0], "exit"))
            {
                return builtin_rc;
            }
            continue;
        }

        if (run_external(arg_count, args) >= 0)
        {
            continue;
        }

        if (arg_count == 1 || !user_streq(args[arg_count - 1], "&"))
        {
            char kernel_command[SH_BUFFER_SIZE];
            size_t position = 0;
            bool command_fits = true;

            for (int i = 0; i < arg_count && command_fits; i++)
            {
                if (i > 0)
                {
                    if (position + 1 >= sizeof(kernel_command))
                    {
                        command_fits = false;
                        break;
                    }
                    kernel_command[position++] = ' ';
                }

                for (const char* character = args[i]; *character; character++)
                {
                    if (position + 1 >= sizeof(kernel_command))
                    {
                        command_fits = false;
                        break;
                    }
                    kernel_command[position++] = *character;
                }
            }

            if (command_fits)
            {
                kernel_command[position] = '\0';
                if (shell_exec(kernel_command) == 0)
                {
                    continue;
                }
            }
        }

        user_print("sh: command not found: ");
        user_println(args[0]);
    }
}
```


-------------------------------

Updated on 2026-12-06 at 13:26:10 +0000
