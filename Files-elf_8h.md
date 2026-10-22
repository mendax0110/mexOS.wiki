---
title: kernel/exec/elf.h

---

# kernel/exec/elf.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[elf32_header](Classes/structelf32__header)** <br>ELF32 file header structure.  |
| struct | **[elf32_phdr](Classes/structelf32__phdr)** <br>ELF32 program header structure.  |
| struct | **[elf32_shdr](Classes/structelf32__shdr)** <br>ELF32 section header structure.  |
| struct | **[elf32_sym](Classes/structelf32__sym)** <br>ELF32 symbol table entry structure.  |
| struct | **[elf_load_result](Classes/structelf__load__result)** <br>ELF load result structure.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[elf_validate](Files/elf_8h#function-elf-validate)**(const struct [elf32_header](Classes/structelf32__header) * header)<br>Validate an ELF32 header.  |
| int | **[elf_load](Files/elf_8h#function-elf-load)**(const void * data, size_t size, page_directory_t * page_dir, struct [elf_load_result](Classes/structelf__load__result) * result)<br>Load an ELF32 executable into an address space.  |
| int | **[elf_load_file](Files/elf_8h#function-elf-load-file)**(const char * path, page_directory_t * page_dir, struct [elf_load_result](Classes/structelf__load__result) * result)<br>Load an ELF32 executable from the filesystem.  |
| int | **[elf_load_program](Files/elf_8h#function-elf-load-program)**(const char * path, page_directory_t * page_dir, int argc, const char *const argv[], struct [elf_load_result](Classes/structelf__load__result) * result, uint32_t * out_user_stack_base, uint32_t * out_user_stack_top)<br>Load an ELF executable and prepare its initial user stack.  |
| void | **[elf_init_symbols](Files/elf_8h#function-elf-init-symbols)**(uint32_t mboot_info)<br>Locate the kernel's own .symtab/.strtab via Multiboot ELF section info.  |
| char * | **[elf_find_symtab](Files/elf_8h#function-elf-find-symtab)**(void )<br>Get a raw pointer to the kernel's symbol table string table.  |
| char * | **[elf_lookup_symbol](Files/elf_8h#function-elf-lookup-symbol)**(uint32_t addr)<br>Look up a symbol name by its address in the kernel's symbol table.  |
| void | **[elf_reserve_grub_sections](Files/elf_8h#function-elf-reserve-grub-sections)**(uint32_t mboot_info)<br>Reserve memory regions for GRUB's ELF sections to prevent them from being overwritten.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| struct [elf32_header](Classes/structelf32__header) | **[PACKED](Files/elf_8h#variable-packed)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[ELF_MAGIC0](Files/elf_8h#define-elf-magic0)** <br>ELF magic number bytes.  |
|  | **[ELF_MAGIC1](Files/elf_8h#define-elf-magic1)**  |
|  | **[ELF_MAGIC2](Files/elf_8h#define-elf-magic2)**  |
|  | **[ELF_MAGIC3](Files/elf_8h#define-elf-magic3)**  |
|  | **[ELFCLASS32](Files/elf_8h#define-elfclass32)** <br>ELF class types.  |
|  | **[ELFCLASS64](Files/elf_8h#define-elfclass64)**  |
|  | **[ELFDATA2LSB](Files/elf_8h#define-elfdata2lsb)** <br>ELF data encoding.  |
|  | **[ELFDATA2MSB](Files/elf_8h#define-elfdata2msb)**  |
|  | **[ET_NONE](Files/elf_8h#define-et-none)** <br>ELF file types.  |
|  | **[ET_REL](Files/elf_8h#define-et-rel)**  |
|  | **[ET_EXEC](Files/elf_8h#define-et-exec)**  |
|  | **[ET_DYN](Files/elf_8h#define-et-dyn)**  |
|  | **[ET_CORE](Files/elf_8h#define-et-core)**  |
|  | **[EM_386](Files/elf_8h#define-em-386)** <br>ELF machine types.  |
|  | **[EM_X86_64](Files/elf_8h#define-em-x86-64)**  |
|  | **[PT_NULL](Files/elf_8h#define-pt-null)** <br>ELF program header types.  |
|  | **[PT_LOAD](Files/elf_8h#define-pt-load)**  |
|  | **[PT_DYNAMIC](Files/elf_8h#define-pt-dynamic)**  |
|  | **[PT_INTERP](Files/elf_8h#define-pt-interp)**  |
|  | **[PT_NOTE](Files/elf_8h#define-pt-note)**  |
|  | **[PT_SHLIB](Files/elf_8h#define-pt-shlib)**  |
|  | **[PT_PHDR](Files/elf_8h#define-pt-phdr)**  |
|  | **[PF_X](Files/elf_8h#define-pf-x)** <br>ELF program header flags.  |
|  | **[PF_W](Files/elf_8h#define-pf-w)**  |
|  | **[PF_R](Files/elf_8h#define-pf-r)**  |
|  | **[SHT_SYMTAB](Files/elf_8h#define-sht-symtab)** <br>ELF section types.  |
|  | **[SHT_STRTAB](Files/elf_8h#define-sht-strtab)**  |
|  | **[ELF32_ST_TYPE](Files/elf_8h#define-elf32-st-type)**(info)  |
|  | **[STT_FUNC](Files/elf_8h#define-stt-func)**  |


## Functions Documentation

### function elf_validate

```cpp
int elf_validate(
    const struct elf32_header * header
)
```

Validate an ELF32 header. 

**Parameters**: 

  * **header** Pointer to the ELF header 


**Return**: 0 on success, -1 on failure 

### function elf_load

```cpp
int elf_load(
    const void * data,
    size_t size,
    page_directory_t * page_dir,
    struct elf_load_result * result
)
```

Load an ELF32 executable into an address space. 

**Parameters**: 

  * **data** Pointer to the ELF file data in memory 
  * **size** Size of the ELF file data 
  * **page_dir** Page directory to load into 
  * **result** Pointer to store load results (entry point, brk) 


**Return**: 0 on success, negative error code on failure 

### function elf_load_file

```cpp
int elf_load_file(
    const char * path,
    page_directory_t * page_dir,
    struct elf_load_result * result
)
```

Load an ELF32 executable from the filesystem. 

**Parameters**: 

  * **path** Path to the ELF file 
  * **page_dir** Page directory to load into 
  * **result** Pointer to store load results 


**Return**: 0 on success, negative error code on failure 

### function elf_load_program

```cpp
int elf_load_program(
    const char * path,
    page_directory_t * page_dir,
    int argc,
    const char *const argv[],
    struct elf_load_result * result,
    uint32_t * out_user_stack_base,
    uint32_t * out_user_stack_top
)
```

Load an ELF executable and prepare its initial user stack. 

**Parameters**: 

  * **path** Path to the executable 
  * **page_dir** Target address space 
  * **argc** Argument count 
  * **argv** Argument vector 
  * **result** Load metadata 
  * **out_user_stack_base** Returned user stack base address 
  * **out_user_stack_top** Returned initial user stack pointer 


**Return**: 0 on success, negative error code on failure 

### function elf_init_symbols

```cpp
void elf_init_symbols(
    uint32_t mboot_info
)
```

Locate the kernel's own .symtab/.strtab via Multiboot ELF section info. 

**Parameters**: 

  * **mboot_info** Physical address of the multiboot info struct 


### function elf_find_symtab

```cpp
char * elf_find_symtab(
    void 
)
```

Get a raw pointer to the kernel's symbol table string table. 

**Return**: The string table data, or NULL if not found 

### function elf_lookup_symbol

```cpp
char * elf_lookup_symbol(
    uint32_t addr
)
```

Look up a symbol name by its address in the kernel's symbol table. 

**Parameters**: 

  * **addr** The address to look up 


**Return**: A pointer to the symbol name, or NULL if not found 

### function elf_reserve_grub_sections

```cpp
void elf_reserve_grub_sections(
    uint32_t mboot_info
)
```

Reserve memory regions for GRUB's ELF sections to prevent them from being overwritten. 

**Parameters**: 

  * **mboot_info** Physical address of the multiboot info struct 



## Attributes Documentation

### variable PACKED

```cpp
struct elf32_header PACKED;
```



## Macros Documentation

### define ELF_MAGIC0

```cpp
#define ELF_MAGIC0 0x7F
```

ELF magic number bytes. 

### define ELF_MAGIC1

```cpp
#define ELF_MAGIC1 'E'
```


### define ELF_MAGIC2

```cpp
#define ELF_MAGIC2 'L'
```


### define ELF_MAGIC3

```cpp
#define ELF_MAGIC3 'F'
```


### define ELFCLASS32

```cpp
#define ELFCLASS32 1
```

ELF class types. 

### define ELFCLASS64

```cpp
#define ELFCLASS64 2
```


### define ELFDATA2LSB

```cpp
#define ELFDATA2LSB 1
```

ELF data encoding. 

### define ELFDATA2MSB

```cpp
#define ELFDATA2MSB 2
```


### define ET_NONE

```cpp
#define ET_NONE 0
```

ELF file types. 

### define ET_REL

```cpp
#define ET_REL 1
```


### define ET_EXEC

```cpp
#define ET_EXEC 2
```


### define ET_DYN

```cpp
#define ET_DYN 3
```


### define ET_CORE

```cpp
#define ET_CORE 4
```


### define EM_386

```cpp
#define EM_386 3
```

ELF machine types. 

### define EM_X86_64

```cpp
#define EM_X86_64 62
```


### define PT_NULL

```cpp
#define PT_NULL 0
```

ELF program header types. 

### define PT_LOAD

```cpp
#define PT_LOAD 1
```


### define PT_DYNAMIC

```cpp
#define PT_DYNAMIC 2
```


### define PT_INTERP

```cpp
#define PT_INTERP 3
```


### define PT_NOTE

```cpp
#define PT_NOTE 4
```


### define PT_SHLIB

```cpp
#define PT_SHLIB 5
```


### define PT_PHDR

```cpp
#define PT_PHDR 6
```


### define PF_X

```cpp
#define PF_X 0x1
```

ELF program header flags. 

### define PF_W

```cpp
#define PF_W 0x2
```


### define PF_R

```cpp
#define PF_R 0x4
```


### define SHT_SYMTAB

```cpp
#define SHT_SYMTAB 2
```

ELF section types. 

### define SHT_STRTAB

```cpp
#define SHT_STRTAB 3
```


### define ELF32_ST_TYPE

```cpp
#define ELF32_ST_TYPE(
    info
)
((info) & 0x0F)
```


### define STT_FUNC

```cpp
#define STT_FUNC 2
```


## Source code

```cpp
#ifndef KERNEL_ELF_H
#define KERNEL_ELF_H

#include "../../shared/types.h"
#include "mm/vmm.h"

#define ELF_MAGIC0      0x7F
#define ELF_MAGIC1      'E'
#define ELF_MAGIC2      'L'
#define ELF_MAGIC3      'F'

#define ELFCLASS32      1
#define ELFCLASS64      2

#define ELFDATA2LSB     1
#define ELFDATA2MSB     2

#define ET_NONE         0
#define ET_REL          1
#define ET_EXEC         2
#define ET_DYN          3
#define ET_CORE         4

#define EM_386          3
#define EM_X86_64       62

#define PT_NULL         0
#define PT_LOAD         1
#define PT_DYNAMIC      2
#define PT_INTERP       3
#define PT_NOTE         4
#define PT_SHLIB        5
#define PT_PHDR         6

#define PF_X            0x1
#define PF_W            0x2
#define PF_R            0x4

struct elf32_header
{
    uint8_t  e_ident[16];
    uint16_t e_type;
    uint16_t e_machine;
    uint32_t e_version;
    uint32_t e_entry;
    uint32_t e_phoff;
    uint32_t e_shoff;
    uint32_t e_flags;
    uint16_t e_ehsize;
    uint16_t e_phentsize;
    uint16_t e_phnum;
    uint16_t e_shentsize;
    uint16_t e_shnum;
    uint16_t e_shstrndx;
} PACKED;

struct elf32_phdr
{
    uint32_t p_type;
    uint32_t p_offset;
    uint32_t p_vaddr;
    uint32_t p_paddr;
    uint32_t p_filesz;
    uint32_t p_memsz;
    uint32_t p_flags;
    uint32_t p_align;
} PACKED;

struct elf32_shdr
{
    uint32_t sh_name;
    uint32_t sh_type;
    uint32_t sh_flags;
    uint32_t sh_addr;
    uint32_t sh_offset;
    uint32_t sh_size;
    uint32_t sh_link;
    uint32_t sh_info;
    uint32_t sh_addralign;
    uint32_t sh_entsize;
} PACKED;

struct elf32_sym
{
    uint32_t st_name;
    uint32_t st_value;
    uint32_t st_size;
    uint8_t  st_info;
    uint8_t  st_other;
    uint16_t st_shndx;
} PACKED;

#define SHT_SYMTAB 2
#define SHT_STRTAB 3
#define ELF32_ST_TYPE(info) ((info) & 0x0F)
#define STT_FUNC 2

struct elf_load_result
{
    uint32_t entry_point;
    uint32_t brk;
};

int elf_validate(const struct elf32_header* header);

int elf_load(const void* data, size_t size, page_directory_t* page_dir, struct elf_load_result* result);

int elf_load_file(const char* path, page_directory_t* page_dir, struct elf_load_result* result);

int elf_load_program(const char* path, page_directory_t* page_dir, int argc, const char* const argv[],
                     struct elf_load_result* result, uint32_t* out_user_stack_base, uint32_t* out_user_stack_top);

void elf_init_symbols(uint32_t mboot_info);

char* elf_find_symtab(void);

char* elf_lookup_symbol(uint32_t addr);

void elf_reserve_grub_sections(uint32_t mboot_info);

#endif
```


-------------------------------

Updated on 2026-10-22 at 18:22:54 +0000
