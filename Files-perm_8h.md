---
title: kernel/perm/perm.h

---

# kernel/perm/perm.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[kernel_user_id](Classes/structkernel__user__id)** <br>Struct to represent the user id.  |
| struct | **[kernel_group_id](Classes/structkernel__group__id)** <br>Struct to represent the group id.  |
| struct | **[kernel_cred_t](Classes/structkernel__cred__t)** <br>Struct to represent the credentials.  |
| struct | **[kernel_user_map](Classes/structkernel__user__map)** <br>Struct to represent the user map.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[set_user_id](Files/perm_8h#function-set-user-id)**([kernel_user_id](Classes/structkernel__user__id) * user)<br>Sets the user id.  |
| [kernel_user_id](Classes/structkernel__user__id) * | **[get_current_user](Files/perm_8h#function-get-current-user)**(void )<br>Gets the current user.  |
| void | **[set_group_id](Files/perm_8h#function-set-group-id)**([kernel_group_id](Classes/structkernel__group__id) * group)<br>Sets the group id.  |
| [kernel_group_id](Classes/structkernel__group__id) * | **[get_current_group](Files/perm_8h#function-get-current-group)**(void )<br>Gets the current group.  |
| void | **[create_user_map](Files/perm_8h#function-create-user-map)**([kernel_user_map](Classes/structkernel__user__map) * user_map)<br>Creates a new user map.  |
| int | **[user_map_add_user](Files/perm_8h#function-user-map-add-user)**([kernel_user_map](Classes/structkernel__user__map) * user_map, [kernel_user_id](Classes/structkernel__user__id) * user)<br>Adds user to the user map.  |
| int | **[user_map_add_group](Files/perm_8h#function-user-map-add-group)**([kernel_user_map](Classes/structkernel__user__map) * user_map, [kernel_group_id](Classes/structkernel__group__id) * group)<br>Adds user group to the user map.  |
| int | **[user_map_add_cred](Files/perm_8h#function-user-map-add-cred)**([kernel_user_map](Classes/structkernel__user__map) * user_map, [kernel_cred_t](Classes/structkernel__cred__t) * cred)<br>Adds credentials to the user map.  |
| int | **[user_map_remove_user](Files/perm_8h#function-user-map-remove-user)**([kernel_user_map](Classes/structkernel__user__map) * user_map, uint32_t uid)<br>Removes user from the user map.  |
| int | **[user_map_remove_group](Files/perm_8h#function-user-map-remove-group)**([kernel_user_map](Classes/structkernel__user__map) * user_map, uint32_t gid)<br>Removes the group from the user map.  |
| int | **[user_map_remove_creds](Files/perm_8h#function-user-map-remove-creds)**([kernel_user_map](Classes/structkernel__user__map) * user_map, uint32_t uid, uint32_t gid)<br>Removes the credentials from the user map.  |
| [kernel_user_id](Classes/structkernel__user__id) * | **[user_map_find_user_by_uid](Files/perm_8h#function-user-map-find-user-by-uid)**([kernel_user_map](Classes/structkernel__user__map) * user_map, uint32_t uid)<br>Finds user by the given uid.  |
| [kernel_group_id](Classes/structkernel__group__id) * | **[user_map_find_group_by_gid](Files/perm_8h#function-user-map-find-group-by-gid)**([kernel_user_map](Classes/structkernel__user__map) * user_map, uint32_t gid)<br>Finds group by the given gid.  |
| [kernel_cred_t](Classes/structkernel__cred__t) * | **[user_map_find_cred](Files/perm_8h#function-user-map-find-cred)**([kernel_user_map](Classes/structkernel__user__map) * user_map, uint32_t uid, uint32_t gid)<br>Finds credentials by the given uid and gid.  |
| void | **[perm_grant](Files/perm_8h#function-perm-grant)**([kernel_user_id](Classes/structkernel__user__id) * user, uint32_t perm_mask)<br>Grants permissions.  |
| void | **[perm_revoke](Files/perm_8h#function-perm-revoke)**([kernel_user_id](Classes/structkernel__user__id) * user, uint32_t perm_mask)<br>Revokes permissions.  |
| int | **[perm_check](Files/perm_8h#function-perm-check)**(const [kernel_user_id](Classes/structkernel__user__id) * user, uint32_t perm_mask)<br>Checks if the user has the given permissions.  |
| int | **[current_user_has_perm](Files/perm_8h#function-current-user-has-perm)**(uint32_t perm_mask)<br>Checks if the current user has the given permissions.  |
| void | **[perm_set_active_map](Files/perm_8h#function-perm-set-active-map)**([kernel_user_map](Classes/structkernel__user__map) * user_map)<br>Setter for the active map.  |
| [kernel_user_map](Classes/structkernel__user__map) * | **[perm_get_active_map](Files/perm_8h#function-perm-get-active-map)**(void )<br>Getter for the active map.  |
| [kernel_user_id](Classes/structkernel__user__id) * | **[user_map_find_user_by_name](Files/perm_8h#function-user-map-find-user-by-name)**([kernel_user_map](Classes/structkernel__user__map) * user_map, const char * username)<br>Finds user by the username in the map.  |
| [kernel_group_id](Classes/structkernel__group__id) * | **[user_map_find_group_by_name](Files/perm_8h#function-user-map-find-group-by-name)**([kernel_user_map](Classes/structkernel__user__map) * user_map, const char * groupname)<br>Finds group by the groupname in the map.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[KERNEL_MAX_USERS](Files/perm_8h#define-kernel-max-users)**  |
|  | **[KERNEL_PERM_READ](Files/perm_8h#define-kernel-perm-read)**  |
|  | **[KERNEL_PERM_WRITE](Files/perm_8h#define-kernel-perm-write)**  |
|  | **[KERNEL_PERM_EXEC](Files/perm_8h#define-kernel-perm-exec)**  |
|  | **[KERNEL_PERM_ADMIN](Files/perm_8h#define-kernel-perm-admin)**  |


## Functions Documentation

### function set_user_id

```cpp
void set_user_id(
    kernel_user_id * user
)
```

Sets the user id. 

**Parameters**: 

  * **user** The user id struct 


### function get_current_user

```cpp
kernel_user_id * get_current_user(
    void 
)
```

Gets the current user. 

**Return**: user id ptr 

### function set_group_id

```cpp
void set_group_id(
    kernel_group_id * group
)
```

Sets the group id. 

**Parameters**: 

  * **group** The group id struct 


### function get_current_group

```cpp
kernel_group_id * get_current_group(
    void 
)
```

Gets the current group. 

**Return**: group id ptr 

### function create_user_map

```cpp
void create_user_map(
    kernel_user_map * user_map
)
```

Creates a new user map. 

**Parameters**: 

  * **user_map** The user map struct 


### function user_map_add_user

```cpp
int user_map_add_user(
    kernel_user_map * user_map,
    kernel_user_id * user
)
```

Adds user to the user map. 

**Parameters**: 

  * **user_map** The user map 
  * **user** The user to add 


**Return**: 0 on success, -1 on failure 

### function user_map_add_group

```cpp
int user_map_add_group(
    kernel_user_map * user_map,
    kernel_group_id * group
)
```

Adds user group to the user map. 

**Parameters**: 

  * **user_map** The user map 
  * **group** The group to add 


**Return**: 0 on success, -1 on failure 

### function user_map_add_cred

```cpp
int user_map_add_cred(
    kernel_user_map * user_map,
    kernel_cred_t * cred
)
```

Adds credentials to the user map. 

**Parameters**: 

  * **user_map** The user map 
  * **cred** The credentials to add 


**Return**: 0 on success, -1 on failure 

### function user_map_remove_user

```cpp
int user_map_remove_user(
    kernel_user_map * user_map,
    uint32_t uid
)
```

Removes user from the user map. 

**Parameters**: 

  * **user_map** The user map 
  * **uid** The user id to remove 


**Return**: 0 on success, -1 on failure 

### function user_map_remove_group

```cpp
int user_map_remove_group(
    kernel_user_map * user_map,
    uint32_t gid
)
```

Removes the group from the user map. 

**Parameters**: 

  * **user_map** The user map 
  * **gid** The group id to remove 


**Return**: 0 on success, -1 on failure 

### function user_map_remove_creds

```cpp
int user_map_remove_creds(
    kernel_user_map * user_map,
    uint32_t uid,
    uint32_t gid
)
```

Removes the credentials from the user map. 

**Parameters**: 

  * **user_map** The user map 
  * **uid** The user id 
  * **gid** The group id 


**Return**: 0 on success, -1 on failure 

### function user_map_find_user_by_uid

```cpp
kernel_user_id * user_map_find_user_by_uid(
    kernel_user_map * user_map,
    uint32_t uid
)
```

Finds user by the given uid. 

**Parameters**: 

  * **user_map** The user map to lookup 
  * **uid** The user it to check 


**Return**: Ptr kernel user id 

### function user_map_find_group_by_gid

```cpp
kernel_group_id * user_map_find_group_by_gid(
    kernel_user_map * user_map,
    uint32_t gid
)
```

Finds group by the given gid. 

**Parameters**: 

  * **user_map** The user map to lookup 
  * **gid** The group id to check 


**Return**: Ptr kernel group id 

### function user_map_find_cred

```cpp
kernel_cred_t * user_map_find_cred(
    kernel_user_map * user_map,
    uint32_t uid,
    uint32_t gid
)
```

Finds credentials by the given uid and gid. 

**Parameters**: 

  * **user_map** The user map to lookup 
  * **uid** The user id to check 
  * **gid** The group id to check 


**Return**: Ptr kernel credentials 

### function perm_grant

```cpp
void perm_grant(
    kernel_user_id * user,
    uint32_t perm_mask
)
```

Grants permissions. 

**Parameters**: 

  * **user** The user to grant permissions 
  * **perm_mask** The permissions mask 


### function perm_revoke

```cpp
void perm_revoke(
    kernel_user_id * user,
    uint32_t perm_mask
)
```

Revokes permissions. 

**Parameters**: 

  * **user** The user to revoke permissions 
  * **perm_mask** The permissions mask 


### function perm_check

```cpp
int perm_check(
    const kernel_user_id * user,
    uint32_t perm_mask
)
```

Checks if the user has the given permissions. 

**Parameters**: 

  * **user** The user to check 
  * **perm_mask** The permissions mask 


**Return**: 0 if the user has the permissions, -1 if not 

### function current_user_has_perm

```cpp
int current_user_has_perm(
    uint32_t perm_mask
)
```

Checks if the current user has the given permissions. 

**Parameters**: 

  * **perm_mask** The permissions mask 


**Return**: 0 if the current user has the permissions, -1 if not 

### function perm_set_active_map

```cpp
void perm_set_active_map(
    kernel_user_map * user_map
)
```

Setter for the active map. 

**Parameters**: 

  * **user_map** The user map to set as active 


### function perm_get_active_map

```cpp
kernel_user_map * perm_get_active_map(
    void 
)
```

Getter for the active map. 

**Return**: The active map 

### function user_map_find_user_by_name

```cpp
kernel_user_id * user_map_find_user_by_name(
    kernel_user_map * user_map,
    const char * username
)
```

Finds user by the username in the map. 

**Parameters**: 

  * **user_map** The user map 
  * **username** the username 


**Return**: The ptr user id struct 

### function user_map_find_group_by_name

```cpp
kernel_group_id * user_map_find_group_by_name(
    kernel_user_map * user_map,
    const char * groupname
)
```

Finds group by the groupname in the map. 

**Parameters**: 

  * **user_map** The user map 
  * **groupname** the groupname 


**Return**: The ptr group id struct 



## Macros Documentation

### define KERNEL_MAX_USERS

```cpp
#define KERNEL_MAX_USERS 16
```


### define KERNEL_PERM_READ

```cpp
#define KERNEL_PERM_READ BIT(0)
```


### define KERNEL_PERM_WRITE

```cpp
#define KERNEL_PERM_WRITE BIT(1)
```


### define KERNEL_PERM_EXEC

```cpp
#define KERNEL_PERM_EXEC BIT(2)
```


### define KERNEL_PERM_ADMIN

```cpp
#define KERNEL_PERM_ADMIN BIT(3)
```


## Source code

```cpp
#ifndef KERNEL_PERM_H
#define KERNEL_PERM_H

#include "../../shared/types.h"
#include "include/config.h"
#include "include/bitops.h"

#define KERNEL_MAX_USERS 16

#define KERNEL_PERM_READ BIT(0)
#define KERNEL_PERM_WRITE BIT(1)
#define KERNEL_PERM_EXEC BIT(2)
#define KERNEL_PERM_ADMIN BIT(3)


typedef struct kernel_user_id
{
    const char* username;
    const char* password;
    uint32_t uid;
    uint32_t type;
} kernel_user_id;

typedef struct kernel_group_id
{
    const char* name;
    uint32_t gid;
} kernel_group_id;

typedef struct kernel_cred_t
{
    kernel_user_id* user;
    kernel_group_id* group;
} kernel_cred_t;

typedef struct
{
    // list of all users
    kernel_user_id* users[KERNEL_MAX_USERS];
    kernel_group_id* groups[KERNEL_MAX_USERS];
    kernel_cred_t* creds[KERNEL_MAX_USERS];
    uint32_t user_count;
    uint32_t group_count;
    uint32_t creds_count;
} kernel_user_map;

void set_user_id(kernel_user_id* user);

kernel_user_id* get_current_user(void);

void set_group_id(kernel_group_id* group);

kernel_group_id* get_current_group(void);

void create_user_map(kernel_user_map* user_map);

int user_map_add_user(kernel_user_map* user_map, kernel_user_id* user);

int user_map_add_group(kernel_user_map* user_map, kernel_group_id* group);

int user_map_add_cred(kernel_user_map* user_map, kernel_cred_t* cred);

int user_map_remove_user(kernel_user_map* user_map, uint32_t uid);

int user_map_remove_group(kernel_user_map* user_map, uint32_t gid);

int user_map_remove_creds(kernel_user_map* user_map, uint32_t uid, uint32_t gid);

kernel_user_id* user_map_find_user_by_uid(kernel_user_map* user_map, uint32_t uid);

kernel_group_id* user_map_find_group_by_gid(kernel_user_map* user_map, uint32_t gid);

kernel_cred_t* user_map_find_cred(kernel_user_map* user_map, uint32_t uid, uint32_t gid);

void perm_grant(kernel_user_id* user, uint32_t perm_mask);

void perm_revoke(kernel_user_id* user, uint32_t perm_mask);

int perm_check(const kernel_user_id* user, uint32_t perm_mask);

int current_user_has_perm(uint32_t perm_mask);

void perm_set_active_map(kernel_user_map* user_map);

kernel_user_map* perm_get_active_map(void);

kernel_user_id* user_map_find_user_by_name(kernel_user_map* user_map, const char* username);

kernel_group_id* user_map_find_group_by_name(kernel_user_map* user_map, const char* groupname);

#endif // KERNEL_PERM_H
```


-------------------------------

Updated on 2026-12-06 at 13:26:11 +0000
