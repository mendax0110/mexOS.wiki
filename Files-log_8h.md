---
title: kernel/lib/log.h

---

# kernel/lib/log.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[log_entry](Classes/structlog__entry)** <br>Log entry structure.  |
| struct | **[t_log_storage](Classes/structt__log__storage)** <br>Log storage structure for persistent logging.  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[log_level_t](Files/log_8h#enum-log-level-t)** { LOG_LEVEL_DEBUG = 0, LOG_LEVEL_INFO = 1, LOG_LEVEL_WARN = 2, LOG_LEVEL_ERROR = 3}<br>Log levels.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| const char * | **[log_level_to_string](Files/log_8h#function-log-level-to-string)**([log_level_t](Files/log_8h#enum-log-level-t) level)<br>Convert log level to string.  |
| void | **[log_init](Files/log_8h#function-log-init)**(void )<br>Initialize the logging system.  |
| void | **[log_write](Files/log_8h#function-log-write)**(uint8_t level, const char * file, int line, const char * msg)<br>Write a log entry.  |
| void | **[log_info](Files/log_8h#function-log-info)**(const char * msg)<br>Write an info log entry.  |
| uint32_t | **[log_get_count](Files/log_8h#function-log-get-count)**(void )<br>Get the number of log entries currently stored.  |
| uint32_t | **[log_get_total_written](Files/log_8h#function-log-get-total-written)**(void )<br>Get the total number of log entries written since system start.  |
| uint32_t | **[log_get_dropped](Files/log_8h#function-log-get-dropped)**(void )<br>Get the number of log entries dropped due to buffer overflow.  |
| void | **[log_stats](Files/log_8h#function-log-stats)**(void )<br>Get log statistics.  |
| const struct [log_entry](Classes/structlog__entry) * | **[log_get_entry](Files/log_8h#function-log-get-entry)**(uint32_t index)<br>Get a log entry by index.  |
| void | **[log_clear](Files/log_8h#function-log-clear)**(void )<br>Clear all log entries.  |
| void | **[log_dump](Files/log_8h#function-log-dump)**(void )<br>Dump all log entries to the console.  |
| int | **[log_save](Files/log_8h#function-log-save)**(const char * path)<br>Save the current log entries to a file.  |
| int | **[log_load](Files/log_8h#function-log-load)**(const char * path)<br>Load log entries from a file.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[LOG_MAX_ENTRIES](Files/log_8h#define-log-max-entries)** <br>Simple in-memory logging system.  |
|  | **[LOG_MAX_MSG_LEN](Files/log_8h#define-log-max-msg-len)**  |
|  | **[LOG_FLAG_TRUNCATE](Files/log_8h#define-log-flag-truncate)** <br>Identifier for truncated log messages.  |
|  | **[LOG_STORAGE_MAGIC](Files/log_8h#define-log-storage-magic)** <br>Magic number for log storage validation.  |
|  | **[LOG_STORAGE_VERSION](Files/log_8h#define-log-storage-version)** <br>Version number for log storage format.  |
|  | **[LOG_LEVELS](Files/log_8h#define-log-levels)** <br>Macro to define log levels and their string representations.  |
|  | **[log_debug](Files/log_8h#define-log-debug)**(log_msg) <br>Write a debug log entry.  |
|  | **[log_info](Files/log_8h#define-log-info)**(log_msg) <br>Write a info log entry.  |
|  | **[log_warn](Files/log_8h#define-log-warn)**(log_msg) <br>Write a warning log entry.  |
|  | **[log_error](Files/log_8h#define-log-error)**(log_msg) <br>Write an error log entry.  |
|  | **[log_info_fmt](Files/log_8h#define-log-info-fmt)**(fmt, ...) <br>Write a formatted log info entry.  |
|  | **[log_warn_fmt](Files/log_8h#define-log-warn-fmt)**(fmt, ...) <br>Write a formatted log warning entry.  |
|  | **[log_error_fmt](Files/log_8h#define-log-error-fmt)**(fmt, ...) <br>Write a formatted log error entry.  |

## Types Documentation

### enum log_level_t

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| LOG_LEVEL_DEBUG | 0|   |
| LOG_LEVEL_INFO | 1|   |
| LOG_LEVEL_WARN | 2|   |
| LOG_LEVEL_ERROR | 3|   |



Log levels. 


## Functions Documentation

### function log_level_to_string

```cpp
const char * log_level_to_string(
    log_level_t level
)
```

Convert log level to string. 

**Parameters**: 

  * **level** The log level 


**Return**: String representation of the log level 

### function log_init

```cpp
void log_init(
    void 
)
```

Initialize the logging system. 

### function log_write

```cpp
void log_write(
    uint8_t level,
    const char * file,
    int line,
    const char * msg
)
```

Write a log entry. 

**Parameters**: 

  * **level** The log level 
  * **file** The source file name 
  * **line** The line number in the source file 
  * **msg** The log message 


### function log_info

```cpp
void log_info(
    const char * msg
)
```

Write an info log entry. 

**Parameters**: 

  * **msg** The log message 


### function log_get_count

```cpp
uint32_t log_get_count(
    void 
)
```

Get the number of log entries currently stored. 

**Return**: The number of log entries 

### function log_get_total_written

```cpp
uint32_t log_get_total_written(
    void 
)
```

Get the total number of log entries written since system start. 

**Return**: The total number of log entries written 

### function log_get_dropped

```cpp
uint32_t log_get_dropped(
    void 
)
```

Get the number of log entries dropped due to buffer overflow. 

**Return**: The number of log entries dropped 

### function log_stats

```cpp
void log_stats(
    void 
)
```

Get log statistics. 

### function log_get_entry

```cpp
const struct log_entry * log_get_entry(
    uint32_t index
)
```

Get a log entry by index. 

**Parameters**: 

  * **index** The index of the log entry 


**Return**: Pointer to the log entry, or NULL if index is out of bounds 

### function log_clear

```cpp
void log_clear(
    void 
)
```

Clear all log entries. 

### function log_dump

```cpp
void log_dump(
    void 
)
```

Dump all log entries to the console. 

### function log_save

```cpp
int log_save(
    const char * path
)
```

Save the current log entries to a file. 

**Parameters**: 

  * **path** The path to the file where logs will be saved 


**Return**: 0 on success, or a negative error code 

### function log_load

```cpp
int log_load(
    const char * path
)
```

Load log entries from a file. 

**Parameters**: 

  * **path** The path to the file from which logs will be loaded 


**Return**: 0 on success, or a negative error code 



## Macros Documentation

### define LOG_MAX_ENTRIES

```cpp
#define LOG_MAX_ENTRIES 2048
```

Simple in-memory logging system. 

### define LOG_MAX_MSG_LEN

```cpp
#define LOG_MAX_MSG_LEN 1024
```


### define LOG_FLAG_TRUNCATE

```cpp
#define LOG_FLAG_TRUNCATE 0x01
```

Identifier for truncated log messages. 

### define LOG_STORAGE_MAGIC

```cpp
#define LOG_STORAGE_MAGIC 0x4CF4753u
```

Magic number for log storage validation. 

### define LOG_STORAGE_VERSION

```cpp
#define LOG_STORAGE_VERSION 1u
```

Version number for log storage format. 

### define LOG_LEVELS

```cpp
#define LOG_LEVELS X(LOG_LEVEL_DEBUG, "DBG ")    \
    X(LOG_LEVEL_INFO,  "INF ")    \
    X(LOG_LEVEL_WARN,  "WRN ")    \
    X(LOG_LEVEL_ERROR, "ERR ")
```

Macro to define log levels and their string representations. 

### define log_debug

```cpp
#define log_debug(
    log_msg
)
{                                   \
    log_write(LOG_LEVEL_DEBUG,      \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}
```

Write a debug log entry. 

**Parameters**: 

  * **log_msg** The log message 


### define log_info

```cpp
#define log_info(
    log_msg
)
{                                   \
    log_write(LOG_LEVEL_INFO,       \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}
```

Write a info log entry. 

**Parameters**: 

  * **log_msg** The log message 


### define log_warn

```cpp
#define log_warn(
    log_msg
)
{                                   \
    log_write(LOG_LEVEL_WARN,       \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}
```

Write a warning log entry. 

**Parameters**: 

  * **log_msg** The log message 


### define log_error

```cpp
#define log_error(
    log_msg
)
{                                   \
    log_write(LOG_LEVEL_ERROR,      \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}
```

Write an error log entry. 

**Parameters**: 

  * **log_msg** The log message 


### define log_info_fmt

```cpp
#define log_info_fmt(
    fmt,
    ...
)
{                                                                   \
    char log_buffer[LOG_MAX_MSG_LEN];                               \
    snprintf(log_buffer, LOG_MAX_MSG_LEN, fmt, ##__VA_ARGS__);      \
    log_write(LOG_LEVEL_INFO, __FILENAME__, __LINE__, log_buffer);  \
}
```

Write a formatted log info entry. 

**Parameters**: 

  * **fmt** The format string 
  * **...** Additional arguments for formatting 


### define log_warn_fmt

```cpp
#define log_warn_fmt(
    fmt,
    ...
)
{                                                                   \
    char log_buffer[LOG_MAX_MSG_LEN];                               \
    snprintf(log_buffer, LOG_MAX_MSG_LEN, fmt, ##__VA_ARGS__);      \
    log_write(LOG_LEVEL_WARN, __FILENAME__, __LINE__, log_buffer);  \
}
```

Write a formatted log warning entry. 

**Parameters**: 

  * **fmt** The format string 
  * **...** Additional arguments for formatting 


### define log_error_fmt

```cpp
#define log_error_fmt(
    fmt,
    ...
)
{                                                                   \
    char log_buffer[LOG_MAX_MSG_LEN];                               \
    snprintf(log_buffer, LOG_MAX_MSG_LEN, fmt, ##__VA_ARGS__);      \
    log_write(LOG_LEVEL_ERROR, __FILENAME__, __LINE__, log_buffer); \
}
```

Write a formatted log error entry. 

**Parameters**: 

  * **fmt** The format string 
  * **...** Additional arguments for formatting 


## Source code

```cpp
#ifndef KERNEL_LOG_H
#define KERNEL_LOG_H

#include "../../shared/types.h"
#include "include/source_location.h"
#include "lib/string.h"

#define LOG_MAX_ENTRIES     2048
#define LOG_MAX_MSG_LEN     1024

#define LOG_FLAG_TRUNCATE 0x01

#define LOG_STORAGE_MAGIC 0x4CF4753u

#define LOG_STORAGE_VERSION 1u

struct log_entry
{
    uint32_t sequence;
    uint32_t timestamp;
    uint8_t level;
    uint8_t flags;
    uint16_t reserved;
    char message[LOG_MAX_MSG_LEN];
};

typedef enum
{
    LOG_LEVEL_DEBUG = 0,
    LOG_LEVEL_INFO = 1,
    LOG_LEVEL_WARN = 2,
    LOG_LEVEL_ERROR = 3,
} log_level_t;

typedef struct
{
    uint32_t magic;
    uint32_t version;
    uint32_t count;
    uint32_t sequence;
    uint32_t total_written;
    uint32_t dropped;
} t_log_storage;

#define LOG_LEVELS                \
    X(LOG_LEVEL_DEBUG, "DBG ")    \
    X(LOG_LEVEL_INFO,  "INF ")    \
    X(LOG_LEVEL_WARN,  "WRN ")    \
    X(LOG_LEVEL_ERROR, "ERR ")

const char* log_level_to_string(log_level_t level);

void log_init(void);

void log_write(uint8_t level, const char* file, int line , const char* msg);

void log_info(const char* msg);

#define log_debug(log_msg)          \
{                                   \
    log_write(LOG_LEVEL_DEBUG,      \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}

#define log_info(log_msg)           \
{                                   \
    log_write(LOG_LEVEL_INFO,       \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}

#define log_warn(log_msg)           \
{                                   \
    log_write(LOG_LEVEL_WARN,       \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}

#define log_error(log_msg)          \
{                                   \
    log_write(LOG_LEVEL_ERROR,      \
                    __FILENAME__,   \
                    __LINE__,       \
                    log_msg         \
    );                              \
}

uint32_t log_get_count(void);

uint32_t log_get_total_written(void);

uint32_t log_get_dropped(void);

void log_stats(void);

const struct log_entry* log_get_entry(uint32_t index);

void log_clear(void);

void log_dump(void);

int log_save(const char* path);

int log_load(const char* path);

#define log_info_fmt(fmt, ...)                                      \
{                                                                   \
    char log_buffer[LOG_MAX_MSG_LEN];                               \
    snprintf(log_buffer, LOG_MAX_MSG_LEN, fmt, ##__VA_ARGS__);      \
    log_write(LOG_LEVEL_INFO, __FILENAME__, __LINE__, log_buffer);  \
}


#define log_warn_fmt(fmt, ...)                                      \
{                                                                   \
    char log_buffer[LOG_MAX_MSG_LEN];                               \
    snprintf(log_buffer, LOG_MAX_MSG_LEN, fmt, ##__VA_ARGS__);      \
    log_write(LOG_LEVEL_WARN, __FILENAME__, __LINE__, log_buffer);  \
}

#define log_error_fmt(fmt, ...)                                     \
{                                                                   \
    char log_buffer[LOG_MAX_MSG_LEN];                               \
    snprintf(log_buffer, LOG_MAX_MSG_LEN, fmt, ##__VA_ARGS__);      \
    log_write(LOG_LEVEL_ERROR, __FILENAME__, __LINE__, log_buffer); \
}

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:00:36 +0000
