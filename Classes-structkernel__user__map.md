---
title: kernel_user_map
summary: Struct to represent the user map. 

---

# kernel_user_map



Struct to represent the user map. 


`#include <perm.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [kernel_user_id](Classes/structkernel__user__id) *[KERNEL_MAX_USERS] | **[users](Classes/structkernel__user__map#variable-users)**  |
| [kernel_group_id](Classes/structkernel__group__id) *[KERNEL_MAX_USERS] | **[groups](Classes/structkernel__user__map#variable-groups)**  |
| [kernel_cred_t](Classes/structkernel__cred__t) *[KERNEL_MAX_USERS] | **[creds](Classes/structkernel__user__map#variable-creds)**  |
| uint32_t | **[user_count](Classes/structkernel__user__map#variable-user-count)**  |
| uint32_t | **[group_count](Classes/structkernel__user__map#variable-group-count)**  |
| uint32_t | **[creds_count](Classes/structkernel__user__map#variable-creds-count)**  |

## Public Attributes Documentation

### variable users

```cpp
kernel_user_id *[KERNEL_MAX_USERS] users;
```


### variable groups

```cpp
kernel_group_id *[KERNEL_MAX_USERS] groups;
```


### variable creds

```cpp
kernel_cred_t *[KERNEL_MAX_USERS] creds;
```


### variable user_count

```cpp
uint32_t user_count;
```


### variable group_count

```cpp
uint32_t group_count;
```


### variable creds_count

```cpp
uint32_t creds_count;
```


-------------------------------

Updated on 2026-10-22 at 18:46:14 +0000