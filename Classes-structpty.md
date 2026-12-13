---
title: pty
summary: Pseudo-terminal structure representing a master-slave pair. 

---

# pty



Pseudo-terminal structure representing a master-slave pair. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[used](Classes/structpty#variable-used)**  |
| pid_t | **[owner](Classes/structpty#variable-owner)**  |
| struct [byte_ring](Classes/structbyte__ring) | **[input](Classes/structpty#variable-input)**  |
| struct [byte_ring](Classes/structbyte__ring) | **[output](Classes/structpty#variable-output)**  |

## Public Attributes Documentation

### variable used

```cpp
bool used;
```


### variable owner

```cpp
pid_t owner;
```


### variable input

```cpp
struct byte_ring input;
```


### variable output

```cpp
struct byte_ring output;
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000