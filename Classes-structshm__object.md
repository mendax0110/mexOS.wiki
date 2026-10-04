---
title: shm_object
summary: Structure representing a shared memory object. 

---

# shm_object



Structure representing a shared memory object. 

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[used](Classes-structshm__object#variable-used)**  |
| bool | **[destroy_pending](Classes-structshm__object#variable-destroy-pending)**  |
| pid_t | **[owner](Classes-structshm__object#variable-owner)**  |
| uint32_t | **[physical](Classes-structshm__object#variable-physical)**  |
| uint32_t | **[pages](Classes-structshm__object#variable-pages)**  |
| uint32_t | **[size](Classes-structshm__object#variable-size)**  |
| uint32_t | **[references](Classes-structshm__object#variable-references)**  |

## Public Attributes Documentation

### variable used

```cpp
bool used;
```


### variable destroy_pending

```cpp
bool destroy_pending;
```


### variable owner

```cpp
pid_t owner;
```


### variable physical

```cpp
uint32_t physical;
```


### variable pages

```cpp
uint32_t pages;
```


### variable size

```cpp
uint32_t size;
```


### variable references

```cpp
uint32_t references;
```


-------------------------------

Updated on 2026-10-04 at 09:05:03 +0000