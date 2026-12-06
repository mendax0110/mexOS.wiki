---
title: kernel/mm/vmm.h

---

# kernel/mm/vmm.h



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vmm_init](Files/vmm_8h#function-vmm-init)**(void )<br>Initialize the Virtual Memory Manager Enables paging and sets up the kernel's page directory.  |
| void * | **[vmm_create_address_space](Files/vmm_8h#function-vmm-create-address-space)**(void )<br>Create a new page directory for a process.  |
| void | **[vmm_destroy_address_space](Files/vmm_8h#function-vmm-destroy-address-space)**(page_directory_t * page_dir)<br>Destroy a page directory and free all associated page tables.  |
| void | **[vmm_switch_address_space](Files/vmm_8h#function-vmm-switch-address-space)**(page_directory_t * page_dir)<br>Switch to a different address space.  |
| page_directory_t * | **[vmm_get_current_directory](Files/vmm_8h#function-vmm-get-current-directory)**(void )<br>Get the current page directory.  |
| int | **[vmm_map_page](Files/vmm_8h#function-vmm-map-page)**(page_directory_t * page_dir, uint32_t virt_addr, uint32_t phys_addr, uint32_t flags)<br>Map a virtual page to a physical page.  |
| void | **[vmm_unmap_page](Files/vmm_8h#function-vmm-unmap-page)**(page_directory_t * page_dir, uint32_t virt_addr)<br>Unmap a virtual page.  |
| uint32_t | **[vmm_get_physical_address](Files/vmm_8h#function-vmm-get-physical-address)**(page_directory_t * page_dir, uint32_t virt_addr)<br>Get the physical address mapped to a virtual address.  |
| uint32_t | **[vmm_get_page_flags](Files/vmm_8h#function-vmm-get-page-flags)**(page_directory_t * page_dir, uint32_t virt_addr)<br>Get the flags of a virtual page.  |
| bool | **[vmm_is_mapped](Files/vmm_8h#function-vmm-is-mapped)**(page_directory_t * page_dir, uint32_t virt_addr)<br>Check if a virtual address is mapped.  |
| int | **[vmm_alloc_page](Files/vmm_8h#function-vmm-alloc-page)**(page_directory_t * page_dir, uint32_t virt_addr, uint32_t flags)<br>Allocate and map a page for a virtual address.  |
| void | **[vmm_free_page](Files/vmm_8h#function-vmm-free-page)**(page_directory_t * page_dir, uint32_t virt_addr)<br>Unmap and free a page.  |
| void * | **[vmm_clone_address_space](Files/vmm_8h#function-vmm-clone-address-space)**(page_directory_t * src)<br>Clone a page directory (for [fork()](Files/user_2lib_2syscall_8h#function-fork)).  |
| bool | **[vmm_check_user_ptr](Files/vmm_8h#function-vmm-check-user-ptr)**(const void * ptr, size_t len, bool write)<br>Validate a user pointer range is mapped and accessible.  |
| void * | **[phys_to_virt](Files/vmm_8h#function-phys-to-virt)**(uint32_t phys)<br>Convert a physical address to a virtual address in the kernel space.  |
| page_directory_t * | **[vmm_get_kernel_directory](Files/vmm_8h#function-vmm-get-kernel-directory)**(void )<br>Get the kernel's page directory.  |
| void | **[vmm_write_to_page](Files/vmm_8h#function-vmm-write-to-page)**(page_directory_t * page_dir, uint32_t virt_addr, const void * data, size_t len)<br>Write data to a virtual address in a page.  |
| void | **[vmm_shutdown](Files/vmm_8h#function-vmm-shutdown)**(void )<br>Shutdown the Virtual Memory Manager and free all resources.  |
| void * | **[vmm_map_temp](Files/vmm_8h#function-vmm-map-temp)**(uint32_t phys_addr, uint32_t size)<br>Map a physical address to a temporary virtual address for kernel access.  |
| void | **[vmm_unmap_temp](Files/vmm_8h#function-vmm-unmap-temp)**(void * virt_addr, uint32_t size)<br>Unmap a temporary virtual address mapping.  |


## Functions Documentation

### function vmm_init

```cpp
void vmm_init(
    void 
)
```

Initialize the Virtual Memory Manager Enables paging and sets up the kernel's page directory. 

### function vmm_create_address_space

```cpp
void * vmm_create_address_space(
    void 
)
```

Create a new page directory for a process. 

**Return**: Pointer to the new page directory, or NULL on failure 

### function vmm_destroy_address_space

```cpp
void vmm_destroy_address_space(
    page_directory_t * page_dir
)
```

Destroy a page directory and free all associated page tables. 

**Parameters**: 

  * **page_dir** The page directory to destroy 


### function vmm_switch_address_space

```cpp
void vmm_switch_address_space(
    page_directory_t * page_dir
)
```

Switch to a different address space. 

**Parameters**: 

  * **page_dir** The page directory to switch to 


### function vmm_get_current_directory

```cpp
page_directory_t * vmm_get_current_directory(
    void 
)
```

Get the current page directory. 

**Return**: Pointer to the current page directory 

### function vmm_map_page

```cpp
int vmm_map_page(
    page_directory_t * page_dir,
    uint32_t virt_addr,
    uint32_t phys_addr,
    uint32_t flags
)
```

Map a virtual page to a physical page. 

**Parameters**: 

  * **page_dir** The page directory to map in 
  * **virt_addr** Virtual address (page-aligned) 
  * **phys_addr** Physical address (page-aligned) 
  * **flags** Page flags (PAGE_PRESENT, PAGE_WRITE, PAGE_USER, etc.) 


**Return**: 0 on success, -1 on failure 

### function vmm_unmap_page

```cpp
void vmm_unmap_page(
    page_directory_t * page_dir,
    uint32_t virt_addr
)
```

Unmap a virtual page. 

**Parameters**: 

  * **page_dir** The page directory to unmap from 
  * **virt_addr** Virtual address (page-aligned) 


### function vmm_get_physical_address

```cpp
uint32_t vmm_get_physical_address(
    page_directory_t * page_dir,
    uint32_t virt_addr
)
```

Get the physical address mapped to a virtual address. 

**Parameters**: 

  * **page_dir** The page directory to look up in 
  * **virt_addr** Virtual address 


**Return**: Physical address, or 0 if not mapped 

### function vmm_get_page_flags

```cpp
uint32_t vmm_get_page_flags(
    page_directory_t * page_dir,
    uint32_t virt_addr
)
```

Get the flags of a virtual page. 

**Parameters**: 

  * **page_dir** The page directory to look up in 
  * **virt_addr** Virtual address 


**Return**: Page flags (PAGE_PRESENT, PAGE_WRITE, PAGE_USER, etc.), or 0 if not mapped 

### function vmm_is_mapped

```cpp
bool vmm_is_mapped(
    page_directory_t * page_dir,
    uint32_t virt_addr
)
```

Check if a virtual address is mapped. 

**Parameters**: 

  * **page_dir** The page directory to check 
  * **virt_addr** Virtual address 


**Return**: true if mapped, false otherwise 

### function vmm_alloc_page

```cpp
int vmm_alloc_page(
    page_directory_t * page_dir,
    uint32_t virt_addr,
    uint32_t flags
)
```

Allocate and map a page for a virtual address. 

**Parameters**: 

  * **page_dir** The page directory to map in 
  * **virt_addr** Virtual address (page-aligned) 
  * **flags** Page flags 


**Return**: 0 on success, -1 on failure 

### function vmm_free_page

```cpp
void vmm_free_page(
    page_directory_t * page_dir,
    uint32_t virt_addr
)
```

Unmap and free a page. 

**Parameters**: 

  * **page_dir** The page directory to unmap from 
  * **virt_addr** Virtual address (page-aligned) 


### function vmm_clone_address_space

```cpp
void * vmm_clone_address_space(
    page_directory_t * src
)
```

Clone a page directory (for [fork()](Files/user_2lib_2syscall_8h#function-fork)). 

**Parameters**: 

  * **src** The source page directory to clone 


**Return**: Pointer to the cloned page directory, or NULL on failure 

### function vmm_check_user_ptr

```cpp
bool vmm_check_user_ptr(
    const void * ptr,
    size_t len,
    bool write
)
```

Validate a user pointer range is mapped and accessible. 

**Parameters**: 

  * **ptr** User pointer 
  * **len** Length in bytes 
  * **write** True if the caller intends to write to the buffer 


**Return**: true if the buffer is valid, false otherwise 

### function phys_to_virt

```cpp
void * phys_to_virt(
    uint32_t phys
)
```

Convert a physical address to a virtual address in the kernel space. 

**Parameters**: 

  * **phys** Physical address 


**Return**: Virtual address corresponding to the physical address 

### function vmm_get_kernel_directory

```cpp
page_directory_t * vmm_get_kernel_directory(
    void 
)
```

Get the kernel's page directory. 

**Return**: A pointer to the kernel's page directory 

### function vmm_write_to_page

```cpp
void vmm_write_to_page(
    page_directory_t * page_dir,
    uint32_t virt_addr,
    const void * data,
    size_t len
)
```

Write data to a virtual address in a page. 

**Parameters**: 

  * **page_dir** The page directory to write in 
  * **virt_addr** Virtual address to write to 
  * **data** Pointer to the data to write 
  * **len** Length of data in bytes 


### function vmm_shutdown

```cpp
void vmm_shutdown(
    void 
)
```

Shutdown the Virtual Memory Manager and free all resources. 

### function vmm_map_temp

```cpp
void * vmm_map_temp(
    uint32_t phys_addr,
    uint32_t size
)
```

Map a physical address to a temporary virtual address for kernel access. 

**Parameters**: 

  * **phys_addr** Physical address to map 
  * **size** Size of the mapping in bytes 


**Return**: Virtual address corresponding to the mapped physical address 

### function vmm_unmap_temp

```cpp
void vmm_unmap_temp(
    void * virt_addr,
    uint32_t size
)
```

Unmap a temporary virtual address mapping. 

**Parameters**: 

  * **virt_addr** Virtual address to unmap 
  * **size** Size of the mapping in bytes 




## Source code

```cpp
#ifndef KERNEL_VMM_H
#define KERNEL_VMM_H

#include "../../shared/types.h"
#include "mm/page.h"

void vmm_init(void);

void *vmm_create_address_space(void);

void vmm_destroy_address_space(page_directory_t* page_dir);

void vmm_switch_address_space(page_directory_t* page_dir);

page_directory_t* vmm_get_current_directory(void);

int vmm_map_page(page_directory_t* page_dir, uint32_t virt_addr, uint32_t phys_addr, uint32_t flags);

void vmm_unmap_page(page_directory_t* page_dir, uint32_t virt_addr);

uint32_t vmm_get_physical_address(page_directory_t* page_dir, uint32_t virt_addr);

uint32_t vmm_get_page_flags(page_directory_t* page_dir, uint32_t virt_addr);

bool vmm_is_mapped(page_directory_t* page_dir, uint32_t virt_addr);

int vmm_alloc_page(page_directory_t* page_dir, uint32_t virt_addr, uint32_t flags);

void vmm_free_page(page_directory_t* page_dir, uint32_t virt_addr);

void* vmm_clone_address_space(page_directory_t *src);

bool vmm_check_user_ptr(const void* ptr, size_t len, bool write);

void* phys_to_virt(uint32_t phys);

page_directory_t* vmm_get_kernel_directory(void);

void vmm_write_to_page(page_directory_t* page_dir, uint32_t virt_addr, const void* data, size_t len);

void vmm_shutdown(void);

void* vmm_map_temp(uint32_t phys_addr, uint32_t size);

void vmm_unmap_temp(void* virt_addr, uint32_t size);

#endif
```


-------------------------------

Updated on 2026-12-06 at 13:38:50 +0000
