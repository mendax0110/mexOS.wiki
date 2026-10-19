---
title: kernel/perm/perm.c

---

# kernel/perm/perm.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[set_user_id](Files-perm_8c#function-set-user-id)**([kernel_user_id](Classes-structkernel__user__id) * user)<br>Sets the user id.  |
| [kernel_user_id](Classes-structkernel__user__id) * | **[get_current_user](Files-perm_8c#function-get-current-user)**(void )<br>Gets the current user.  |
| void | **[set_group_id](Files-perm_8c#function-set-group-id)**([kernel_group_id](Classes-structkernel__group__id) * group)<br>Sets the group id.  |
| [kernel_group_id](Classes-structkernel__group__id) * | **[get_current_group](Files-perm_8c#function-get-current-group)**(void )<br>Gets the current group.  |
| void | **[create_user_map](Files-perm_8c#function-create-user-map)**([kernel_user_map](Classes-structkernel__user__map) * user_map)<br>Creates a new user map.  |
| int | **[user_map_add_user](Files-perm_8c#function-user-map-add-user)**([kernel_user_map](Classes-structkernel__user__map) * user_map, [kernel_user_id](Classes-structkernel__user__id) * user)<br>Adds user to the user map.  |
| int | **[user_map_add_group](Files-perm_8c#function-user-map-add-group)**([kernel_user_map](Classes-structkernel__user__map) * user_map, [kernel_group_id](Classes-structkernel__group__id) * group)<br>Adds user group to the user map.  |
| int | **[user_map_add_cred](Files-perm_8c#function-user-map-add-cred)**([kernel_user_map](Classes-structkernel__user__map) * user_map, [kernel_cred_t](Classes-structkernel__cred__t) * cred)<br>Adds credentials to the user map.  |
| int | **[user_map_remove_user](Files-perm_8c#function-user-map-remove-user)**([kernel_user_map](Classes-structkernel__user__map) * user_map, uint32_t uid)<br>Removes user from the user map.  |
| int | **[user_map_remove_group](Files-perm_8c#function-user-map-remove-group)**([kernel_user_map](Classes-structkernel__user__map) * user_map, uint32_t gid)<br>Removes the group from the user map.  |
| int | **[user_map_remove_cred](Files-perm_8c#function-user-map-remove-cred)**([kernel_user_map](Classes-structkernel__user__map) * user_map, const uint32_t uid, const uint32_t gid) |
| [kernel_user_id](Classes-structkernel__user__id) * | **[user_map_find_user_by_uid](Files-perm_8c#function-user-map-find-user-by-uid)**([kernel_user_map](Classes-structkernel__user__map) * user_map, uint32_t uid)<br>Finds user by the given uid.  |
| [kernel_group_id](Classes-structkernel__group__id) * | **[user_map_find_group_by_gid](Files-perm_8c#function-user-map-find-group-by-gid)**([kernel_user_map](Classes-structkernel__user__map) * user_map, uint32_t gid)<br>Finds group by the given gid.  |
| [kernel_cred_t](Classes-structkernel__cred__t) * | **[user_map_find_cred](Files-perm_8c#function-user-map-find-cred)**([kernel_user_map](Classes-structkernel__user__map) * user_map, uint32_t uid, uint32_t gid)<br>Finds credentials by the given uid and gid.  |
| void | **[perm_grant](Files-perm_8c#function-perm-grant)**([kernel_user_id](Classes-structkernel__user__id) * user, uint32_t perm_mask)<br>Grants permissions.  |
| void | **[perm_revoke](Files-perm_8c#function-perm-revoke)**([kernel_user_id](Classes-structkernel__user__id) * user, uint32_t perm_mask)<br>Revokes permissions.  |
| int | **[perm_check](Files-perm_8c#function-perm-check)**(const [kernel_user_id](Classes-structkernel__user__id) * user, uint32_t perm_mask)<br>Checks if the user has the given permissions.  |
| int | **[current_user_has_perm](Files-perm_8c#function-current-user-has-perm)**(uint32_t perm_mask)<br>Checks if the current user has the given permissions.  |
| void | **[perm_set_active_map](Files-perm_8c#function-perm-set-active-map)**([kernel_user_map](Classes-structkernel__user__map) * user_map)<br>Setter for the active map.  |
| [kernel_user_map](Classes-structkernel__user__map) * | **[perm_get_active_map](Files-perm_8c#function-perm-get-active-map)**(void )<br>Getter for the active map.  |
| [kernel_user_id](Classes-structkernel__user__id) * | **[user_map_find_user_by_name](Files-perm_8c#function-user-map-find-user-by-name)**([kernel_user_map](Classes-structkernel__user__map) * user_map, const char * username)<br>Finds user by the username in the map.  |
| [kernel_group_id](Classes-structkernel__group__id) * | **[user_map_find_group_by_name](Files-perm_8c#function-user-map-find-group-by-name)**([kernel_user_map](Classes-structkernel__user__map) * user_map, const char * groupname)<br>Finds group by the groupname in the map.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [kernel_user_id](Classes-structkernel__user__id) * | **[current_user](Files-perm_8c#variable-current-user)**  |
| [kernel_group_id](Classes-structkernel__group__id) * | **[current_group](Files-perm_8c#variable-current-group)**  |
| [kernel_user_map](Classes-structkernel__user__map) * | **[active_map](Files-perm_8c#variable-active-map)**  |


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

### function user_map_remove_cred

```cpp
int user_map_remove_cred(
    kernel_user_map * user_map,
    const uint32_t uid,
    const uint32_t gid
)
```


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


## Attributes Documentation

### variable current_user

```cpp
static kernel_user_id * current_user = NULL;
```


### variable current_group

```cpp
static kernel_group_id * current_group = NULL;
```


### variable active_map

```cpp
static kernel_user_map * active_map = NULL;
```



## Source code

```cpp
#include "perm/perm.h"
#include "lib/string.h"
#include "sched/sched.h"

static kernel_user_id* current_user = NULL;
static kernel_group_id* current_group = NULL;
static kernel_user_map* active_map = NULL;

void set_user_id(kernel_user_id* user)
{
    struct task* task = sched_get_current();
    if (task)
    {
        task->uid = user ? user->uid : UINT32_INVALID_UNSIGNED;
        return;
    }
    if (current_user == user)
    {
        return;
    }
    current_user = user;
}

kernel_user_id* get_current_user(void)
{
    const struct task* task = sched_get_current();
    if (task && active_map)
    {
        return user_map_find_user_by_uid(active_map, task->uid);
    }
    return current_user;
}

void set_group_id(kernel_group_id* group)
{
    struct task* task = sched_get_current();
    if (task)
    {
        task->gid = group ? group->gid : UINT32_INVALID_UNSIGNED;
        return;
    }
    if (current_group == group)
    {
        return;
    }
    current_group = group;
}

kernel_group_id* get_current_group(void)
{
    const struct task* task = sched_get_current();
    if (task && active_map)
    {
        return user_map_find_group_by_gid(active_map, task->gid);
    }
    return current_group;
}

void create_user_map(kernel_user_map* user_map)
{
    if (user_map == NULL)
    {
        return;
    }

    for (uint32_t i = 0; i < KERNEL_MAX_USERS; i++)
    {
        user_map->users[i] = NULL;
        user_map->groups[i] = NULL;
        user_map->creds[i] = NULL;
    }

    user_map->user_count = 0;
    user_map->group_count = 0;
    user_map->creds_count = 0;
}

int user_map_add_user(kernel_user_map* user_map, kernel_user_id* user)
{
    if (!user_map || !user) return -1;
    if (user_map->user_count >= KERNEL_MAX_USERS) return -1;

    user_map->users[user_map->user_count++] = user;
    return 0;
}

int user_map_add_group(kernel_user_map* user_map, kernel_group_id* group)
{
    if (!user_map || !group) return -1;
    if (user_map->group_count >= KERNEL_MAX_USERS) return -1;

    user_map->groups[user_map->group_count++] = group;
    return 0;
}

int user_map_add_cred(kernel_user_map* user_map, kernel_cred_t* cred)
{
    if (!user_map || !cred) return -1;
    if (user_map->creds_count >= KERNEL_MAX_USERS) return -1;

    user_map->creds[user_map->creds_count++] = cred;
    return 0;
}

int user_map_remove_user(kernel_user_map* user_map, const uint32_t uid)
{
    if (!user_map) return -1;

    for (uint32_t i = 0; i < user_map->user_count; i++)
    {
        if (user_map->users[i] && user_map->users[i]->uid == uid)
        {
            if (current_user == user_map->users[i])
            {
                current_user = NULL;
            }

            const uint32_t last = user_map->user_count - 1;
            user_map->users[i] = user_map->users[last];
            user_map->users[last] = NULL;
            user_map->user_count--;
            return 0;
        }
    }

    return -1;
}

int user_map_remove_group(kernel_user_map* user_map, const uint32_t gid)
{
    if (!user_map) return -1;

    for (uint32_t i = 0; i < user_map->group_count; i++)
    {
        if (user_map->groups[i] && user_map->groups[i]->gid == gid)
        {
            if (current_group == user_map->groups[i])
            {
                current_group = NULL;
            }

            const uint32_t last = user_map->group_count - 1;
            user_map->groups[i] = user_map->groups[last];
            user_map->groups[last] = NULL;
            user_map->group_count--;
            return 0;
        }
    }

    return -1;
}

int user_map_remove_cred(kernel_user_map* user_map, const uint32_t uid, const uint32_t gid)
{
    if (!user_map) return -1;

    for (uint32_t i = 0; i < user_map->creds_count; i++)
    {
        const kernel_cred_t* cred = user_map->creds[i];

        if (cred &&
            cred->user &&
            cred->group &&
            cred->user->uid == uid &&
            cred->group->gid == gid
        )
        {
            const uint32_t last = user_map->creds_count - 1;
            user_map->creds[i] = user_map->creds[last];
            user_map->creds[last] = NULL;
            user_map->creds_count--;
            return 0;
        }
    }

    return -1;
}

kernel_user_id* user_map_find_user_by_uid(kernel_user_map* user_map, const uint32_t uid)
{
    if (!user_map) return NULL;

    for (uint32_t i = 0; i < user_map->user_count; i++)
    {
        if (user_map->users[i] && user_map->users[i]->uid == uid)
        {
            return user_map->users[i];
        }
    }

    return NULL;
}

kernel_group_id* user_map_find_group_by_gid(kernel_user_map* user_map, const uint32_t gid)
{
    if (!user_map) return NULL;

    for (uint32_t i = 0; i < user_map->group_count; i++)
    {
        if (user_map->groups[i] && user_map->groups[i]->gid == gid)
        {
            return user_map->groups[i];
        }
    }

    return NULL;
}

kernel_cred_t* user_map_find_cred(kernel_user_map* user_map, const uint32_t uid, const uint32_t gid)
{
    if (!user_map) return NULL;

    for (uint32_t i = 0; i < user_map->creds_count; i++)
    {
        kernel_cred_t* cred = user_map->creds[i];

        if (cred &&
            cred->user &&
            cred->group &&
            cred->user->uid == uid &&
            cred->group->gid == gid
        )
        {
            return cred;
        }
    }

    return NULL;
}

void perm_grant(kernel_user_id* user, const uint32_t perm_mask)
{
    if (!user) return;
    BIT_SET(user->type, perm_mask);
}

void perm_revoke(kernel_user_id* user, const uint32_t perm_mask)
{
    if (!user) return;
    BIT_CLEAR(user->type, perm_mask);
}

int perm_check(const kernel_user_id* user, const uint32_t perm_mask)
{
    if (!user) return 0;
    return BIT_MASK(user->type, perm_mask) != 0 ? 1 : 0;
}

int current_user_has_perm(const uint32_t perm_mask)
{
    return perm_check(get_current_user(), perm_mask);
}

void perm_set_active_map(kernel_user_map* user_map)
{
    if (active_map == user_map)
    {
        return;
    }
    active_map = user_map;
}

kernel_user_map* perm_get_active_map(void)
{
    return active_map;
}

kernel_user_id* user_map_find_user_by_name(kernel_user_map* user_map, const char* username)
{
    if (!user_map || !username) return NULL;

    for (uint32_t i = 0; i < user_map->user_count; i++)
    {
        if (user_map->users[i] && strcmp(user_map->users[i]->username, username) == 0)
        {
            return user_map->users[i];
        }
    }

    return NULL;
}

kernel_group_id* user_map_find_group_by_name(kernel_user_map* user_map, const char* groupname)
{
    if (!user_map || !groupname) return NULL;

    for (uint32_t i = 0; i < user_map->group_count; i++)
    {
        if (user_map->groups[i] && strcmp(user_map->groups[i]->name, groupname) == 0)
        {
            return user_map->groups[i];
        }
    }

    return NULL;
}
```


-------------------------------

Updated on 2026-10-19 at 18:09:13 +0000
