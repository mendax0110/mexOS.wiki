---
title: user/lib/syscall.h

---

# user/lib/syscall.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[rtc_time](Classes/structrtc__time)** <br>Date and time struct.  |
| struct | **[message](Classes/structmessage)** <br>IPC message structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[syscall0](Files/user_2lib_2syscall_8h#function-syscall0)**(int num)<br>Perform a system call with 0 arguments.  |
| int | **[syscall1](Files/user_2lib_2syscall_8h#function-syscall1)**(int num, int arg1)<br>Perform a system call with 1 argument.  |
| int | **[syscall2](Files/user_2lib_2syscall_8h#function-syscall2)**(int num, int arg1, int arg2)<br>Perform a system call with 2 arguments.  |
| int | **[syscall3](Files/user_2lib_2syscall_8h#function-syscall3)**(int num, int arg1, int arg2, int arg3)<br>Perform a system call with 3 arguments.  |
| void | **[exit](Files/user_2lib_2syscall_8h#function-exit)**(const int code)<br>Exit the current process.  |
| int | **[write](Files/user_2lib_2syscall_8h#function-write)**(const int fd, const void * str, const int len)<br>Write data to a file descriptor.  |
| int | **[read](Files/user_2lib_2syscall_8h#function-read)**(const int fd, void * buf, const int len)<br>Read data from a file descriptor.  |
| void | **[yield](Files/user_2lib_2syscall_8h#function-yield)**(void )<br>Yield the CPU to other processes.  |
| int | **[getpid](Files/user_2lib_2syscall_8h#function-getpid)**(void )<br>Get the process ID of the current process.  |
| int | **[send](Files/user_2lib_2syscall_8h#function-send)**(const int port, struct [message](Classes/structmessage) * msg, const int flags)<br>Send a message to a port.  |
| int | **[recv](Files/user_2lib_2syscall_8h#function-recv)**(const int port, struct [message](Classes/structmessage) * msg, const int flags)<br>Receive a message from a port.  |
| int | **[fork](Files/user_2lib_2syscall_8h#function-fork)**(void )<br>Fork the current process.  |
| int | **[wait](Files/user_2lib_2syscall_8h#function-wait)**(const int pid, int * status)<br>Wait for a child process to exit.  |
| int | **[waitpid](Files/user_2lib_2syscall_8h#function-waitpid)**(const int pid, int * status, const int flags)<br>Wait for a specific child process to exit with options.  |
| int | **[kill](Files/user_2lib_2syscall_8h#function-kill)**(const int pid, const int status)<br>Kill a given PID.  |
| int | **[execv](Files/user_2lib_2syscall_8h#function-execv)**(const char * path, const char *const argv[])<br>Execute a program.  |
| int | **[exec](Files/user_2lib_2syscall_8h#function-exec)**(const char * path)<br>Execute a program with argv[0] defaulted to the path.  |
| int | **[port_create](Files/user_2lib_2syscall_8h#function-port-create)**(void )<br>Create a new port.  |
| int | **[port_destroy](Files/user_2lib_2syscall_8h#function-port-destroy)**(const int port)<br>Destroy a port.  |
| int | **[open](Files/user_2lib_2syscall_8h#function-open)**(const char * path, const int flags)<br>Open a file.  |
| int | **[close](Files/user_2lib_2syscall_8h#function-close)**(const int port)<br>Closes a file descriptor.  |
| int | **[readdir](Files/user_2lib_2syscall_8h#function-readdir)**(const char * path, struct fs_dirent * entries, const int max_entries)<br>Read structured directory entries.  |
| int | **[stat](Files/user_2lib_2syscall_8h#function-stat)**(const char * path, struct [fs_stat](Files/fs_8c#function-fs-stat) * info)<br>Get metadata for a file or directory.  |
| int | **[chdir](Files/user_2lib_2syscall_8h#function-chdir)**(const char * path)<br>Change the current working directory.  |
| int | **[getcwd](Files/user_2lib_2syscall_8h#function-getcwd)**(char * buffer, const int size)<br>Copy the current working directory into a buffer.  |
| int | **[shell_exec](Files/user_2lib_2syscall_8h#function-shell-exec)**(const char * line)<br>Execute a kernel-backed shell command line.  |
| int | **[poll_key](Files/user_2lib_2syscall_8h#function-poll-key)**(unsigned char * key)<br>Poll one keyboard/serial input byte without blocking.  |
| int | **[ioctl](Files/user_2lib_2syscall_8h#function-ioctl)**(const int device, const int request, void * argp)<br>Perform an I/O control operation.  |
| void * | **[mmap_fb](Files/user_2lib_2syscall_8h#function-mmap-fb)**(void * info)<br>Map a framebuffer into user space.  |
| int | **[gettime](Files/user_2lib_2syscall_8h#function-gettime)**(struct [rtc_time](Classes/structrtc__time) * time)<br>Getter for the time.  |
| int | **[settime](Files/user_2lib_2syscall_8h#function-settime)**(const struct [rtc_time](Classes/structrtc__time) * time)<br>Setter for the time.  |
| int | **[poll_mouse](Files/user_2lib_2syscall_8h#function-poll-mouse)**(struct mouse_state * state)<br>Poll current mouse position and button state wihtout blocking.  |
| void * | **[mmap_anon](Files/user_2lib_2syscall_8h#function-mmap-anon)**(const size_t size)<br>Map anonymous zeroed memory into the calling process address space.  |
| int | **[pty_create](Files/user_2lib_2syscall_8h#function-pty-create)**(void )<br>Create a new pseudo-terminal master.  |
| int | **[pty_attach_slave](Files/user_2lib_2syscall_8h#function-pty-attach-slave)**(const int id)<br>Attach a pseudo-terminal slave to a master.  |
| int | **[pty_read](Files/user_2lib_2syscall_8h#function-pty-read)**(const int id, void * buffer, const int size)<br>Detach a pseudo-terminal slave from a master.  |
| int | **[pty_write](Files/user_2lib_2syscall_8h#function-pty-write)**(const int id, const void * buffer, const int size)<br>Write data to a pseudo-terminal master.  |
| int | **[pty_destroy](Files/user_2lib_2syscall_8h#function-pty-destroy)**(const int id)<br>Destroy a pseudo-terminal.  |
| int | **[display_claim](Files/user_2lib_2syscall_8h#function-display-claim)**(void )<br>Claim the display server port.  |
| int | **[power_control](Files/user_2lib_2syscall_8h#function-power-control)**(const int action)<br>Power control.  |
| int | **[getprocs](Files/user_2lib_2syscall_8h#function-getprocs)**(struct process_info * output, const int capacity)<br>Get the list of processes.  |
| int | **[getuid](Files/user_2lib_2syscall_8h#function-getuid)**(void )<br>Get the user ID of the current process.  |
| int | **[getuser](Files/user_2lib_2syscall_8h#function-getuser)**(struct user_info * info)<br>Get info about the current user (uid, admin flag, username).  |
| int | **[fs_mutate](Files/user_2lib_2syscall_8h#function-fs-mutate)**(const int operation, const char * path)<br>File system mutation operations (create, delete, etc.).  |
| int | **[uptime_ticks](Files/user_2lib_2syscall_8h#function-uptime-ticks)**(void )<br>Get the uptime in ticks.  |
| int | **[sysinfo](Files/user_2lib_2syscall_8h#function-sysinfo)**(struct system_info * info)<br>Get system information.  |
| int | **[usb_get_info](Files/user_2lib_2syscall_8h#function-usb-get-info)**(struct usb_system_info * info)<br>Read USB host-controller and connected-port status.  |
| int | **[usb_do_edit](Files/user_2lib_2syscall_8h#function-usb-do-edit)**(const uint32_t operation, const uint32_t controller, const uint32_t port)<br>Perform an operation on a USB controller port.  |
| int | **[net_get_info](Files/user_2lib_2syscall_8h#function-net-get-info)**(struct network_info * info)<br>Read network interface status and IPv4 configuration.  |
| int | **[net_set_config](Files/user_2lib_2syscall_8h#function-net-set-config)**(const struct network_config_update * update)<br>Update selected network configuration fields.  |
| int | **[net_get_traffic_stats](Files/user_2lib_2syscall_8h#function-net-get-traffic-stats)**(struct network_traffic * out_traffic)<br>Get network traffic statistics.  |
| int | **[shm_create](Files/user_2lib_2syscall_8h#function-shm-create)**(const size_t size)<br>Create a shared memory segment.  |
| void * | **[shm_map](Files/user_2lib_2syscall_8h#function-shm-map)**(const int id)<br>Map a shared memory segment into the calling process address space.  |
| int | **[shm_detach](Files/user_2lib_2syscall_8h#function-shm-detach)**(const int id)<br>Detach a shared memory segment from the calling process address space.  |
| int | **[shm_destroy](Files/user_2lib_2syscall_8h#function-shm-destroy)**(const int id)<br>Destroy a shared memory segment.  |
| int | **[pipe](Files/user_2lib_2syscall_8h#function-pipe)**(int fds[2])<br>Create a pipe.  |
| int | **[dup2](Files/user_2lib_2syscall_8h#function-dup2)**(const int old_fd, const int new_fd)<br>Duplicate a file descriptor to a new file descriptor.  |
| int | **[poll_fd](Files/user_2lib_2syscall_8h#function-poll-fd)**(const int fd, const int events)<br>Poll a file descriptor for events.  |
| int | **[setpgid](Files/user_2lib_2syscall_8h#function-setpgid)**(const int pid, const int pgid)<br>Set the process group ID of a process.  |
| int | **[getpgid](Files/user_2lib_2syscall_8h#function-getpgid)**(const int pid)<br>Get the process group ID of a process.  |
| int | **[munmap](Files/user_2lib_2syscall_8h#function-munmap)**(void * address, const size_t size)<br>Unmap a memory region from the calling process address space.  |
| int | **[get_display_info](Files/user_2lib_2syscall_8h#function-get-display-info)**(struct vesa_mode_info * info)<br>Get information about the display.  |
| int | **[serial_write_char](Files/user_2lib_2syscall_8h#function-serial-write-char)**(const char c)<br>Write a character to console.  |
| int | **[serial_read_char](Files/user_2lib_2syscall_8h#function-serial-read-char)**(unsigned char * out)<br>Read a character to console.  |
| int | **[serial_poll_char](Files/user_2lib_2syscall_8h#function-serial-poll-char)**(unsigned char * out)<br>Poll a char.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[MAX_MSG_SIZE](Files/user_2lib_2syscall_8h#define-max-msg-size)** <br>Maximum message size for IPC.  |
|  | **[IPC_BLOCK](Files/user_2lib_2syscall_8h#define-ipc-block)** <br>IPC flags.  |
|  | **[IPC_NONBLOCK](Files/user_2lib_2syscall_8h#define-ipc-nonblock)**  |
|  | **[STDIN_FILENO](Files/user_2lib_2syscall_8h#define-stdin-fileno)**  |
|  | **[STDOUT_FILENO](Files/user_2lib_2syscall_8h#define-stdout-fileno)**  |
|  | **[STDERR_FILENO](Files/user_2lib_2syscall_8h#define-stderr-fileno)**  |
|  | **[O_RDONLY](Files/user_2lib_2syscall_8h#define-o-rdonly)**  |
|  | **[O_WRONLY](Files/user_2lib_2syscall_8h#define-o-wronly)**  |
|  | **[O_RDWR](Files/user_2lib_2syscall_8h#define-o-rdwr)**  |


## Functions Documentation

### function syscall0

```cpp
static inline int syscall0(
    int num
)
```

Perform a system call with 0 arguments. 

**Parameters**: 

  * **num** The system call number 


**Return**: The return value of the system call 

### function syscall1

```cpp
static inline int syscall1(
    int num,
    int arg1
)
```

Perform a system call with 1 argument. 

**Parameters**: 

  * **num** The system call number 
  * **arg1** The first argument 


**Return**: The return value of the system call 

### function syscall2

```cpp
static inline int syscall2(
    int num,
    int arg1,
    int arg2
)
```

Perform a system call with 2 arguments. 

**Parameters**: 

  * **num** The system call number 
  * **arg1** The first argument 
  * **arg2** The second argument 


**Return**: The return value of the system call 

### function syscall3

```cpp
static inline int syscall3(
    int num,
    int arg1,
    int arg2,
    int arg3
)
```

Perform a system call with 3 arguments. 

**Parameters**: 

  * **num** The system call number 
  * **arg1** The first argument 
  * **arg2** The second argument 
  * **arg3** The third argument 


**Return**: The return value of the system call 

### function exit

```cpp
static inline void exit(
    const int code
)
```

Exit the current process. 

**Parameters**: 

  * **code** The exit code 


### function write

```cpp
static inline int write(
    const int fd,
    const void * str,
    const int len
)
```

Write data to a file descriptor. 

**Parameters**: 

  * **fd** The file descriptor 
  * **str** The buffer to write 
  * **len** The length of the string 


**Return**: The number of bytes written 

### function read

```cpp
static inline int read(
    const int fd,
    void * buf,
    const int len
)
```

Read data from a file descriptor. 

**Parameters**: 

  * **fd** The file descriptor 
  * **buf** The buffer to read into 
  * **len** The maximum number of bytes to read 


**Return**: The number of bytes read 

### function yield

```cpp
static inline void yield(
    void 
)
```

Yield the CPU to other processes. 

### function getpid

```cpp
static inline int getpid(
    void 
)
```

Get the process ID of the current process. 

**Return**: The process ID 

### function send

```cpp
static inline int send(
    const int port,
    struct message * msg,
    const int flags
)
```

Send a message to a port. 

**Parameters**: 

  * **port** The port to send the message to 
  * **msg** The message to send 
  * **flags** Message flags 


**Return**: 0 on success, or a negative error code 

### function recv

```cpp
static inline int recv(
    const int port,
    struct message * msg,
    const int flags
)
```

Receive a message from a port. 

**Parameters**: 

  * **port** The port to receive the message from 
  * **msg** The message buffer to receive into 
  * **flags** Message flags 


**Return**: 0 on success, or a negative error code 

### function fork

```cpp
static inline int fork(
    void 
)
```

Fork the current process. 

**Return**: Child PID in parent, 0 in child, -1 on error 

### function wait

```cpp
static inline int wait(
    const int pid,
    int * status
)
```

Wait for a child process to exit. 

**Parameters**: 

  * **pid** Child PID to wait for, or -1 for any child 
  * **status** Pointer to store exit status 


**Return**: PID of exited child, or -1 on error 

### function waitpid

```cpp
static inline int waitpid(
    const int pid,
    int * status,
    const int flags
)
```

Wait for a specific child process to exit with options. 

**Parameters**: 

  * **pid** The PID to wait for 
  * **status** The status of the PID 
  * **flags** Message flags 


**Return**: 

### function kill

```cpp
static inline int kill(
    const int pid,
    const int status
)
```

Kill a given PID. 

**Parameters**: 

  * **pid** 
  * **status** 


**Return**: 

### function execv

```cpp
static inline int execv(
    const char * path,
    const char *const argv[]
)
```

Execute a program. 

**Parameters**: 

  * **path** Path to the executable 
  * **argv** Argument vector 


**Return**: Does not return on success, -1 on error 

### function exec

```cpp
static inline int exec(
    const char * path
)
```

Execute a program with argv[0] defaulted to the path. 

**Parameters**: 

  * **path** Path to the executable 


**Return**: Does not return on success, -1 on error 

### function port_create

```cpp
static inline int port_create(
    void 
)
```

Create a new port. 

**Return**: Port ID on success, or -1 on error 

### function port_destroy

```cpp
static inline int port_destroy(
    const int port
)
```

Destroy a port. 

**Parameters**: 

  * **port** The port ID to destroy 


**Return**: 0 on success, or -1 on error 

### function open

```cpp
static inline int open(
    const char * path,
    const int flags
)
```

Open a file. 

**Parameters**: 

  * **path** The path to the file 
  * **flags** The flags for opening the file 


**Return**: The file descriptor on success, or -1 on error 

### function close

```cpp
static inline int close(
    const int port
)
```

Closes a file descriptor. 

**Parameters**: 

  * **port** The port (fd) 


**Return**: 0 on success, or -1 on error 

### function readdir

```cpp
static inline int readdir(
    const char * path,
    struct fs_dirent * entries,
    const int max_entries
)
```

Read structured directory entries. 

**Parameters**: 

  * **path** The directory path 
  * **entries** The destination entry array 
  * **max_entries** Maximum number of entries to read 


**Return**: Number of entries read, or -1 on error 

### function stat

```cpp
static inline int stat(
    const char * path,
    struct fs_stat * info
)
```

Get metadata for a file or directory. 

**Parameters**: 

  * **path** The path to inspect 
  * **info** The destination metadata buffer 


**Return**: 0 on success, or -1 on error 

### function chdir

```cpp
static inline int chdir(
    const char * path
)
```

Change the current working directory. 

**Parameters**: 

  * **path** Target directory 


**Return**: 0 on success, or -1 on error 

### function getcwd

```cpp
static inline int getcwd(
    char * buffer,
    const int size
)
```

Copy the current working directory into a buffer. 

**Parameters**: 

  * **buffer** Destination buffer 
  * **size** Size of the destination buffer 


**Return**: Number of bytes copied, or -1 on error 

### function shell_exec

```cpp
static inline int shell_exec(
    const char * line
)
```

Execute a kernel-backed shell command line. 

**Parameters**: 

  * **line** Full command line 


**Return**: 0 on success, or -1 on error 

### function poll_key

```cpp
static inline int poll_key(
    unsigned char * key
)
```

Poll one keyboard/serial input byte without blocking. 

**Parameters**: 

  * **key** Destination byte 


**Return**: 1 if a key was read, 0 if no key is pending, or -1 on error 

### function ioctl

```cpp
static inline int ioctl(
    const int device,
    const int request,
    void * argp
)
```

Perform an I/O control operation. 

**Parameters**: 

  * **device** The device to control 
  * **request** The control request 
  * **argp** The argument for the control request 


**Return**: 0 on success, or -1 on error 

### function mmap_fb

```cpp
static inline void * mmap_fb(
    void * info
)
```

Map a framebuffer into user space. 

**Parameters**: 

  * **info** The info vvoid ptr 


**Return**: 0 on success, or -1 on error 

### function gettime

```cpp
static inline int gettime(
    struct rtc_time * time
)
```

Getter for the time. 

**Parameters**: 

  * **time** The time 


**Return**: 0 on success, or -1 on error 

### function settime

```cpp
static inline int settime(
    const struct rtc_time * time
)
```

Setter for the time. 

**Parameters**: 

  * **time** The time 


**Return**: 0 on success, or -1 on error 

### function poll_mouse

```cpp
static inline int poll_mouse(
    struct mouse_state * state
)
```

Poll current mouse position and button state wihtout blocking. 

**Parameters**: 

  * **state** Destination mouse state structure 


**Return**: 1 on success, or negative on error 

### function mmap_anon

```cpp
static inline void * mmap_anon(
    const size_t size
)
```

Map anonymous zeroed memory into the calling process address space. 

**Parameters**: 

  * **size** Number of bytes requrested 


**Return**: Virtual address of the mapped region, or NULL on failure 

### function pty_create

```cpp
static inline int pty_create(
    void 
)
```

Create a new pseudo-terminal master. 

**Return**: File descriptor of the new master, or -1 on error 

### function pty_attach_slave

```cpp
static inline int pty_attach_slave(
    const int id
)
```

Attach a pseudo-terminal slave to a master. 

**Parameters**: 

  * **id** The master pseudo-terminal ID 


**Return**: 0 on success, or -1 on error 

### function pty_read

```cpp
static inline int pty_read(
    const int id,
    void * buffer,
    const int size
)
```

Detach a pseudo-terminal slave from a master. 

**Parameters**: 

  * **id** The master pseudo-terminal ID 
  * **buffer** The buffer to read from the slave 
  * **size** The number of bytes to read 


**Return**: 0 on success, or -1 on error 

### function pty_write

```cpp
static inline int pty_write(
    const int id,
    const void * buffer,
    const int size
)
```

Write data to a pseudo-terminal master. 

**Parameters**: 

  * **id** The master pseudo-terminal ID 
  * **buffer** The data to write 
  * **size** The number of bytes to write 


**Return**: Number of bytes written, or -1 on error 

### function pty_destroy

```cpp
static inline int pty_destroy(
    const int id
)
```

Destroy a pseudo-terminal. 

**Parameters**: 

  * **id** The pseudo-terminal ID 


**Return**: 0 on success, or -1 on error 

### function display_claim

```cpp
static inline int display_claim(
    void 
)
```

Claim the display server port. 

**Return**: The display server port ID, or -1 on error 

### function power_control

```cpp
static inline int power_control(
    const int action
)
```

Power control. 

**Parameters**: 

  * **action** The power action to perform 


**Return**: 0 on success, or -1 on error 

### function getprocs

```cpp
static inline int getprocs(
    struct process_info * output,
    const int capacity
)
```

Get the list of processes. 

**Parameters**: 

  * **output** The destination array for process info 
  * **capacity** The maximum number of entries to write 


**Return**: The number of processes written, or -1 on error 

### function getuid

```cpp
static inline int getuid(
    void 
)
```

Get the user ID of the current process. 

**Return**: The user ID 

### function getuser

```cpp
static inline int getuser(
    struct user_info * info
)
```

Get info about the current user (uid, admin flag, username). 

**Parameters**: 

  * **info** The destination struct for user info 


**Return**: 0 on success, or -1 on failure 

### function fs_mutate

```cpp
static inline int fs_mutate(
    const int operation,
    const char * path
)
```

File system mutation operations (create, delete, etc.). 

**Parameters**: 

  * **operation** The mutation operation to perform 
  * **path** The path to the file or directory to mutate 


**Return**: 0 on success, or -1 on error 

### function uptime_ticks

```cpp
static inline int uptime_ticks(
    void 
)
```

Get the uptime in ticks. 

**Return**: The number of ticks since system start 

### function sysinfo

```cpp
static inline int sysinfo(
    struct system_info * info
)
```

Get system information. 

**Parameters**: 

  * **info** The destination structure for system info 


**Return**: 0 on success, or -1 on error 

### function usb_get_info

```cpp
static inline int usb_get_info(
    struct usb_system_info * info
)
```

Read USB host-controller and connected-port status. 

**Return**: 0 on success, or -1 on failure. 

### function usb_do_edit

```cpp
static inline int usb_do_edit(
    const uint32_t operation,
    const uint32_t controller,
    const uint32_t port
)
```

Perform an operation on a USB controller port. 

**Parameters**: 

  * **operation** The reset or eject operation 
  * **controller** The Controller index 
  * **port** The port index 


**Return**: 0 on success, -1 otherwise 

### function net_get_info

```cpp
static inline int net_get_info(
    struct network_info * info
)
```

Read network interface status and IPv4 configuration. 

**Parameters**: 

  * **info** Destination structure for network information 


**Return**: 0 on success, or -1 on failure 

### function net_set_config

```cpp
static inline int net_set_config(
    const struct network_config_update * update
)
```

Update selected network configuration fields. 

**Parameters**: 

  * **update** Fields and values to update 


**Return**: 0 on success, or -1 on failure 

### function net_get_traffic_stats

```cpp
static inline int net_get_traffic_stats(
    struct network_traffic * out_traffic
)
```

Get network traffic statistics. 

**Parameters**: 

  * **out_traffic** The destination structure for network traffic statistics 


**Return**: A non-negative value on success, or -1 on failure 

### function shm_create

```cpp
static inline int shm_create(
    const size_t size
)
```

Create a shared memory segment. 

**Parameters**: 

  * **size** The size of the shared memory segment 


**Return**: The ID of the created shared memory segment, or -1 on error 

### function shm_map

```cpp
static inline void * shm_map(
    const int id
)
```

Map a shared memory segment into the calling process address space. 

**Parameters**: 

  * **id** The ID of the shared memory segment to map 


**Return**: Virtual address of the mapped region, or NULL on failure 

### function shm_detach

```cpp
static inline int shm_detach(
    const int id
)
```

Detach a shared memory segment from the calling process address space. 

**Parameters**: 

  * **id** The ID of the shared memory segment to detach 


**Return**: 0 on success, or -1 on error 

### function shm_destroy

```cpp
static inline int shm_destroy(
    const int id
)
```

Destroy a shared memory segment. 

**Parameters**: 

  * **id** The ID of the shared memory segment to destroy 


**Return**: 0 on success, or -1 on error 

### function pipe

```cpp
static inline int pipe(
    int fds[2]
)
```

Create a pipe. 

**Parameters**: 

  * **fds** An array of two integers to hold the read and write file descriptors 


**Return**: 0 on success, or -1 on error 

### function dup2

```cpp
static inline int dup2(
    const int old_fd,
    const int new_fd
)
```

Duplicate a file descriptor to a new file descriptor. 

**Parameters**: 

  * **old_fd** The old file descriptor to duplicate 
  * **new_fd** The new file descriptor to duplicate to 


**Return**: 0 on success, or -1 on error 

### function poll_fd

```cpp
static inline int poll_fd(
    const int fd,
    const int events
)
```

Poll a file descriptor for events. 

**Parameters**: 

  * **fd** The file descriptor to poll 
  * **events** The events to poll for (e.g., read, write) 


**Return**: 0 if no events, >0 if events occurred, -1 on error 

### function setpgid

```cpp
static inline int setpgid(
    const int pid,
    const int pgid
)
```

Set the process group ID of a process. 

**Parameters**: 

  * **pid** The PID of the process 
  * **pgid** The new process group ID 


**Return**: 0 on success, or -1 on error 

### function getpgid

```cpp
static inline int getpgid(
    const int pid
)
```

Get the process group ID of a process. 

**Parameters**: 

  * **pid** The PID of the process to query 


**Return**: The process group ID, or -1 on error 

### function munmap

```cpp
static inline int munmap(
    void * address,
    const size_t size
)
```

Unmap a memory region from the calling process address space. 

**Parameters**: 

  * **address** The starting address of the region to unmap 
  * **size** The size of the region to unmap 


**Return**: 0 on success, or -1 on error 

### function get_display_info

```cpp
static inline int get_display_info(
    struct vesa_mode_info * info
)
```

Get information about the display. 

**Parameters**: 

  * **info** A pointer to a vesa_mode_info structure to be filled with display information 


**Return**: 0 on success, or -1 on error 

### function serial_write_char

```cpp
static inline int serial_write_char(
    const char c
)
```

Write a character to console. 

**Parameters**: 

  * **c** The char to write 


**Return**: 0 on success, -1 otherwise 

### function serial_read_char

```cpp
static inline int serial_read_char(
    unsigned char * out
)
```

Read a character to console. 

**Parameters**: 

  * **out** The char to read 


**Return**: 0 on success, -1 otherwise 

### function serial_poll_char

```cpp
static inline int serial_poll_char(
    unsigned char * out
)
```

Poll a char. 

**Parameters**: 

  * **out** The char to poll 


**Return**: 0 on success, -1 otherwise 



## Macros Documentation

### define MAX_MSG_SIZE

```cpp
#define MAX_MSG_SIZE 256
```

Maximum message size for IPC. 

### define IPC_BLOCK

```cpp
#define IPC_BLOCK 0x01
```

IPC flags. 

### define IPC_NONBLOCK

```cpp
#define IPC_NONBLOCK 0x02
```


### define STDIN_FILENO

```cpp
#define STDIN_FILENO 0
```


### define STDOUT_FILENO

```cpp
#define STDOUT_FILENO 1
```


### define STDERR_FILENO

```cpp
#define STDERR_FILENO 2
```


### define O_RDONLY

```cpp
#define O_RDONLY 0x01
```


### define O_WRONLY

```cpp
#define O_WRONLY 0x02
```


### define O_RDWR

```cpp
#define O_RDWR (O_RDONLY | O_WRONLY)
```


## Source code

```cpp
#ifndef USER_SYSCALL_H
#define USER_SYSCALL_H

#include "../shared/types.h"
#include "../shared/syscall_numbers.h"
#include "../shared/fs_abi.h"
#include "../shared/video_abi.h"
#include "../shared/process_abi.h"
#include "../shared/pty_abi.h"
#include "../shared/system_abi.h"
#include "../shared/io_abi.h"
#include "../shared/asm.h"
#include "../shared/user_abi.h"
#include "../shared/usb_abi.h"
#include "../shared/net_abi.h"

#define MAX_MSG_SIZE 256

#define IPC_BLOCK    0x01
#define IPC_NONBLOCK 0x02

#define STDIN_FILENO  0
#define STDOUT_FILENO 1
#define STDERR_FILENO 2

#define O_RDONLY 0x01
#define O_WRONLY 0x02
#define O_RDWR   (O_RDONLY | O_WRONLY)

struct rtc_time
{
    uint8_t second;
    uint8_t minute;
    uint8_t hour;
    uint8_t day;
    uint8_t month;
    uint16_t year;
    uint8_t weekday;
};

struct message
{
    pid_t    sender;
    pid_t    receiver;
    uint32_t type;
    uint32_t len;
    uint8_t  data[MAX_MSG_SIZE];
};

static inline int syscall0(int num)
{
    int ret;
    ASM_V("int $0x80" : "=a"(ret) : "a"(num));
    return ret;
}

static inline int syscall1(int num, int arg1)
{
    int ret;
    ASM_V("int $0x80" : "=a"(ret) : "a"(num), "b"(arg1));
    return ret;
}

static inline int syscall2(int num, int arg1, int arg2)
{
    int ret;
    ASM_V("int $0x80" : "=a"(ret) : "a"(num), "b"(arg1), "c"(arg2));
    return ret;
}

static inline int syscall3(int num, int arg1, int arg2, int arg3)
{
    int ret;
    ASM_V("int $0x80" : "=a"(ret) : "a"(num), "b"(arg1), "c"(arg2), "d"(arg3));
    return ret;
}

static inline void exit(const int code)
{
    syscall1(SYS_EXIT, code);
}

static inline int write(const int fd, const void* str, const int len)
{
    return syscall3(SYS_WRITE, fd, (int)str, len);
}

static inline int read(const int fd, void* buf, const int len)
{
    return syscall3(SYS_READ, fd, (int)buf, len);
}

static inline void yield(void)
{
    syscall0(SYS_YIELD);
}

static inline int getpid(void)
{
    return syscall0(SYS_GETPID);
}

static inline int send(const int port, struct message* msg, const int flags)
{
    return syscall3(SYS_SEND, port, (int)msg, flags);
}

static inline int recv(const int port, struct message* msg, const int flags)
{
    return syscall3(SYS_RECV, port, (int)msg, flags);
}

static inline int fork(void)
{
    return syscall0(SYS_FORK);
}

static inline int wait(const int pid, int* status)
{
    return syscall2(SYS_WAIT, pid, (int)status);
}

static inline int waitpid(const int pid, int* status, const int flags)
{
    return syscall3(SYS_WAITPID, pid, (int)status, flags);
}

static inline int kill(const int pid, const int status)
{
    return syscall2(SYS_KILL, pid, status);
}

static inline int execv(const char* path, const char* const argv[])
{
    int argc = 0;
    if (argv)
    {
        while (argv[argc])
        {
            argc++;
        }
    }

    return syscall3(SYS_EXEC, (int)path, (int)argv, argc);
}

static inline int exec(const char* path)
{
    const char* argv[] = { path, NULL };
    return execv(path, argv);
}

static inline int port_create(void)
{
    return syscall0(SYS_PORT_CREATE);
}

static inline int port_destroy(const int port)
{
    return syscall1(SYS_PORT_DESTROY, port);
}

static inline int open(const char* path, const int flags)
{
    return syscall2(SYS_OPEN, (int)path, flags);
}

static inline int close(const int port)
{
    return syscall1(SYS_CLOSE, port);
}

static inline int readdir(const char* path, struct fs_dirent* entries, const int max_entries)
{
    return syscall3(SYS_READDIR, (int)path, (int)entries, max_entries);
}

static inline int stat(const char* path, struct fs_stat* info)
{
    return syscall2(SYS_STAT, (int)path, (int)info);
}

static inline int chdir(const char* path)
{
    return syscall1(SYS_CHDIR, (int)path);
}

static inline int getcwd(char* buffer, const int size)
{
    return syscall2(SYS_GETCWD, (int)buffer, size);
}

static inline int shell_exec(const char* line)
{
    return syscall1(SYS_SHELL_EXEC, (int)line);
}

static inline int poll_key(unsigned char* key)
{
    return syscall1(SYS_POLL_KEY, (int)key);
}

static inline int ioctl(const int device, const int request, void* argp)
{
    return syscall3(SYS_IOCTL, device, request, (int)argp);
}

static inline void* mmap_fb(void* info)
{
    return (void*)syscall1(SYS_MMAP, (int)info);
}

static inline int gettime(struct rtc_time* time)
{
    return syscall1(SYS_GETTIME, (int)time);
}

static inline int settime(const struct rtc_time* time)
{
    return syscall1(SYS_SETTIME, (int)time);
}

static inline int poll_mouse(struct mouse_state* state)
{
    return syscall1(SYS_POLL_MOUSE, (int)state);
}

static inline void* mmap_anon(const size_t size)
{
    return (void*)syscall1(SYS_MMAP_ANON, size);
}

static inline int pty_create(void)
{
    return syscall0(SYS_PTY_CREATE);
}

static inline int pty_attach_slave(const int id)
{
    return syscall2(SYS_PTY_ATTACH, id, PTY_ATTACH_SLAVE);
}

static inline int pty_read(const int id, void* buffer, const int size)
{
    return syscall3(SYS_PTY_READ, id, (int)buffer, size);
}

static inline int pty_write(const int id, const void* buffer, const int size)
{
    return syscall3(SYS_PTY_WRITE, id, (int)buffer, size);
}

static inline int pty_destroy(const int id)
{
    return syscall1(SYS_PTY_DESTROY, id);
}

static inline int display_claim(void)
{
    return syscall0(SYS_DISPLAY_CLAIM);
}

static inline int power_control(const int action)
{
    return syscall1(SYS_POWER, action);
}

static inline int getprocs(struct process_info* output, const int capacity)
{
    return syscall2(SYS_GETPROCS, (int)output, capacity);
}

static inline int getuid(void)
{
    return syscall0(SYS_GETUID);
}

static inline int getuser(struct user_info* info)
{
    return syscall1(SYS_GETUSER, (int)info);
}

static inline int fs_mutate(const int operation, const char* path)
{
    return syscall2(SYS_FS_MUTATE, operation, (int)path);
}

static inline int uptime_ticks(void)
{
    return syscall0(SYS_UPTIME);
}

static inline int sysinfo(struct system_info* info)
{
    return syscall1(SYS_SYSINFO, (int)info);
}

static inline int usb_get_info(struct usb_system_info* info)
{
    return syscall1(SYS_USB_INFO, (int)info);
}

static inline int usb_do_edit(const uint32_t operation, const uint32_t controller, const uint32_t port)
{
    return syscall3(SYS_USB_EDIT, operation, controller, port);
}

static inline int net_get_info(struct network_info* info)
{
    return syscall1(SYS_NET_INFO, (int)info);
}

static inline int net_set_config(const struct network_config_update* update)
{
    return syscall1(SYS_NET_CONFIG, (int)update);
}


static inline int net_get_traffic_stats(struct network_traffic* out_traffic)
{
    return syscall1(SYS_NET_TRAFFIC, (int)out_traffic);
}

static inline int shm_create(const size_t size)
{
    return syscall1(SYS_SHM_CREATE, size);
}

static inline void* shm_map(const int id)
{
    return (void*)syscall1(SYS_SHM_MAP, id);
}

static inline int shm_detach(const int id)
{
    return syscall1(SYS_SHM_DETACH, id);
}

static inline int shm_destroy(const int id)
{
    return syscall1(SYS_SHM_DESTROY, id);
}

static inline int pipe(int fds[2])
{
    return syscall1(SYS_PIPE, (int)fds);
}

static inline int dup2(const int old_fd, const int new_fd)
{
    return syscall2(SYS_DUP2, old_fd, new_fd);
}

static inline int poll_fd(const int fd, const int events)
{
    return syscall2(SYS_POLL_FD, fd, events);
}

static inline int setpgid(const int pid, const int pgid)
{
    return syscall2(SYS_SETPGID, pid, pgid);
}

static inline int getpgid(const int pid)
{
    return syscall1(SYS_GETPGID, pid);
}

static inline int munmap(void* address, const size_t size)
{
    return syscall2(SYS_MUNMAP, (int)address, size);
}

static inline int get_display_info(struct vesa_mode_info* info)
{
    return syscall1(SYS_MMAP, (int)info);
}

static inline int serial_write_char(const char c)
{
    return syscall1(SYS_SERIAL_WRITE, (int)c);
}

static inline int serial_read_char(unsigned char* out)
{
    return syscall1(SYS_SERIAL_READ, (int)out);
}

static inline int serial_poll_char(unsigned char* out)
{
    return syscall1(SYS_SERIAL_POLL, (int)out);
}

#endif
```


-------------------------------

Updated on 2026-12-14 at 19:32:30 +0000
