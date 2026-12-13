---
title: kernel/drivers/network/network.c

---

# kernel/drivers/network/network.c



## Functions

|                | Name           |
| -------------- | -------------- |
| uint32_t | **[mmio_read32](Files/network_8c#function-mmio-read32)**(const uint16_t reg)<br>Read one word from the NIC's MMIO space at the given register offset.  |
| void | **[mmio_write32](Files/network_8c#function-mmio-write32)**(const uint16_t reg, const uint32_t value)<br>Write one word to the NIC's MMIO space at the given register offset.  |
| void * | **[dma_alloc_page](Files/network_8c#function-dma-alloc-page)**(uint32_t * out_phys)<br>Allocate one physically-contiguous 4KB page for DMA use.  |
| uint16_t | **[e1000_eeprom_read](Files/network_8c#function-e1000-eeprom-read)**(const uint8_t addr)<br>Read one word from the EEPROM via the EERD register. Used as a MAC-address.  |
| void | **[e1000_read_mac_address](Files/network_8c#function-e1000-read-mac-address)**(void )<br>Read the MAC address from RAL0/RAH0 if present, otherwise fall back to EEPROM. Populates g_nic.mac_address[].  |
| void | **[e1000_unmask_irq](Files/network_8c#function-e1000-unmask-irq)**(const uint8_t irq_line)<br>Unmask a legacy PIC IRQ line (0-15) so its interrupts reach the CPU.  |
| void | **[e1000_drain_rx](Files/network_8c#function-e1000-drain-rx)**(void )<br>Drain every RX descriptor the hardware has marked done, handing each frame to the net_stack.  |
| void | **[e1000_irq_handler](Files/network_8c#function-e1000-irq-handler)**(struct [registers](Classes/structregisters) * regs)<br>Interrupt handler for the e1000 NIC. Reads the ICR to determine the cause,.  |
| bool | **[network_is_present](Files/network_8c#function-network-is-present)**(void )<br>Check if a NIC is present and initialized.  |
| bool | **[network_get_debug_status](Files/network_8c#function-network-get-debug-status)**([network_debug_status_t](Classes/structnetwork__debug__status__t) * out_status)<br>Retrieve Yukon-II polling and ring counters for network diagnostics.  |
| void | **[network_poll](Files/network_8c#function-network-poll)**(void )<br>Poll NICs that do not currently use an interrupt-driven receive path.  |
| void | **[network_get_traffic_stats](Files/network_8c#function-network-get-traffic-stats)**([network_traffic_internal_t](Classes/structnetwork__traffic__internal__t) * out_traffic)<br>Retrieve network traffic statistics.  |
| bool | **[network_get_mac_address](Files/network_8c#function-network-get-mac-address)**(uint8_t * out_mac)<br>Get the MAC address of the initialized NIC.  |
| bool | **[network_send](Files/network_8c#function-network-send)**(const uint8_t * data, size_t length)<br>Transmit a raw ethernet frame.  |
| struct [pci_device](Classes/structpci__device) * | **[e1000_find_device](Files/network_8c#function-e1000-find-device)**(void ) |
| bool | **[network_init](Files/network_8c#function-network-init)**(void )<br>Detect an e1000-family NIC on the PCI bus and bring it online. Maps its MMIO BAR, resets the chip, sets up RX/TX descriptor rings backed by physically-contiguous pages, unmasks interrupts, and registers the IRQ handler.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [e1000_device_t](Classes/structe1000__device__t) | **[g_nic](Files/network_8c#variable-g-nic)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[E1000_MMIO_MAP_SIZE](Files/network_8c#define-e1000-mmio-map-size)** <br>e1000 MMIO BAR size. Not reported by this kernel's [pci_get_bar()](Files/pci_8c#function-pci-get-bar), so we map a fixed upper bound generously covering every register we touch (highest offset used is the multicast table at 0x5200 + 512 bytes). Real 8254x BARs are typically 128KB; 0x20000 covers that with margin.  |


## Functions Documentation

### function mmio_read32

```cpp
static uint32_t mmio_read32(
    const uint16_t reg
)
```

Read one word from the NIC's MMIO space at the given register offset. 

**Parameters**: 

  * **reg** The register offset to read from (e.g., E1000_REG_CTRL) 


**Return**: The read 32-bit value 

### function mmio_write32

```cpp
static void mmio_write32(
    const uint16_t reg,
    const uint32_t value
)
```

Write one word to the NIC's MMIO space at the given register offset. 

**Parameters**: 

  * **reg** The register offset to write to (e.g., E1000_REG_CTRL) 
  * **value** The 32-bit value to write 


### function dma_alloc_page

```cpp
static void * dma_alloc_page(
    uint32_t * out_phys
)
```

Allocate one physically-contiguous 4KB page for DMA use. 

**Parameters**: 

  * **out_phys** Receives the physical address to program into hardware registers/descriptors 


**Return**: CPU-dereferenceable virtual pointer to the same page, or NULL on failure 

### function e1000_eeprom_read

```cpp
static uint16_t e1000_eeprom_read(
    const uint8_t addr
)
```

Read one word from the EEPROM via the EERD register. Used as a MAC-address. 

**Parameters**: 

  * **addr** The address of the word to read 


**Return**: The read word fallback on hardware where RAL0/RAH0 aren't pre-populated by firmware. 

### function e1000_read_mac_address

```cpp
static void e1000_read_mac_address(
    void 
)
```

Read the MAC address from RAL0/RAH0 if present, otherwise fall back to EEPROM. Populates g_nic.mac_address[]. 

### function e1000_unmask_irq

```cpp
static void e1000_unmask_irq(
    const uint8_t irq_line
)
```

Unmask a legacy PIC IRQ line (0-15) so its interrupts reach the CPU. 

**Parameters**: 

  * **irq_line** Mirrors the remap performed by [idt_init()](Files/idt_8c#function-idt-init): IRQ0-7 -> PIC1, IRQ8-15 -> PIC2. 


### function e1000_drain_rx

```cpp
static void e1000_drain_rx(
    void 
)
```

Drain every RX descriptor the hardware has marked done, handing each frame to the net_stack. 

RDT semantics: the descriptor AT index RDT is owned by software (it's the boundary hardware won't write past); everything from RDH up to RDT-1 is hardware's to fill. So after processing and clearing descriptor rx_cur, we write RDT = rx_cur (the index we just freed) to hand that slot back to the NIC, then advance rx_cur to the next one to inspect. Advancing rx_cur first and writing the new value would hand back the wrong (still-boundary) slot. 


### function e1000_irq_handler

```cpp
static void e1000_irq_handler(
    struct registers * regs
)
```

Interrupt handler for the e1000 NIC. Reads the ICR to determine the cause,. 

**Parameters**: 

  * **regs** The register state at the time of the interrupt 


### function network_is_present

```cpp
bool network_is_present(
    void 
)
```

Check if a NIC is present and initialized. 

**Return**: true if a NIC is present, false otherwise 

### function network_get_debug_status

```cpp
bool network_get_debug_status(
    network_debug_status_t * out_status
)
```

Retrieve Yukon-II polling and ring counters for network diagnostics. 

**Parameters**: 

  * **out_status** Pointer to a [network_debug_status_t](Classes/structnetwork__debug__status__t) struct to receive the counters 


**Return**: true if a Yukon-II NIC is present and the status was written, false otherwise 

### function network_poll

```cpp
void network_poll(
    void 
)
```

Poll NICs that do not currently use an interrupt-driven receive path. 

### function network_get_traffic_stats

```cpp
void network_get_traffic_stats(
    network_traffic_internal_t * out_traffic
)
```

Retrieve network traffic statistics. 

**Parameters**: 

  * **out_traffic** Pointer to a [network_traffic_internal_t](Classes/structnetwork__traffic__internal__t) struct to receive the statistics 


### function network_get_mac_address

```cpp
bool network_get_mac_address(
    uint8_t * out_mac
)
```

Get the MAC address of the initialized NIC. 

**Parameters**: 

  * **out_mac** Buffer of at least 6 bytes to receive the MAC address 


**Return**: true if a NIC is present and the address was written 

### function network_send

```cpp
bool network_send(
    const uint8_t * data,
    size_t length
)
```

Transmit a raw ethernet frame. 

**Parameters**: 

  * **data** Pointer to frame data (dest MAC .. payload), no trailing CRC (hardware appends it) 
  * **length** Frame length in bytes (must be <= E1000_BUFFER_SIZE) 


**Return**: true if the frame was handed off to a TX descriptor 

### function e1000_find_device

```cpp
static struct pci_device * e1000_find_device(
    void 
)
```


### function network_init

```cpp
bool network_init(
    void 
)
```

Detect an e1000-family NIC on the PCI bus and bring it online. Maps its MMIO BAR, resets the chip, sets up RX/TX descriptor rings backed by physically-contiguous pages, unmasks interrupts, and registers the IRQ handler. 

**Return**: true if a device was found and initialized, false otherwise 


## Attributes Documentation

### variable g_nic

```cpp
static e1000_device_t g_nic;
```



## Macros Documentation

### define E1000_MMIO_MAP_SIZE

```cpp
#define E1000_MMIO_MAP_SIZE 0x20000
```

e1000 MMIO BAR size. Not reported by this kernel's [pci_get_bar()](Files/pci_8c#function-pci-get-bar), so we map a fixed upper bound generously covering every register we touch (highest offset used is the multicast table at 0x5200 + 512 bytes). Real 8254x BARs are typically 128KB; 0x20000 covers that with margin. 

## Source code

```cpp
#include "network.h"
#include "arch/i686/arch.h"
#include "arch/i686/idt.h"
#include "drivers/bus/pci.h"
#include "lib/log.h"
#include "lib/string.h"
#include "mm/pmm.h"
#include "mm/vmm.h"
#include "yukon2.h"

static e1000_device_t g_nic;

#define E1000_MMIO_MAP_SIZE 0x20000

static uint32_t mmio_read32(const uint16_t reg)
{
    return *(volatile uint32_t*)(g_nic.mmio_base + reg);
}

static void mmio_write32(const uint16_t reg, const uint32_t value)
{
    *(volatile uint32_t*)(g_nic.mmio_base + reg) = value;
}

static void* dma_alloc_page(uint32_t* out_phys)
{
    void* phys = pmm_alloc_block();
    if (!phys)
    {
        return NULL;
    }

    *out_phys = (uint32_t)(uintptr_t)phys;
    return phys_to_virt(*out_phys);
}

static uint16_t e1000_eeprom_read(const uint8_t addr)
{
    mmio_write32(E1000_REG_EERD, E1000_EERD_START | ((uint32_t)addr << E1000_EERD_ADDR_SHIFT));

    uint32_t value = 0;
    uint32_t timeout = 100000;
    while (--timeout)
    {
        value = mmio_read32(E1000_REG_EERD);
        if (value & E1000_EERD_DONE)
        {
            break;
        }
        io_wait();
    }

    return (uint16_t)(value >> E1000_EERD_DATA_SHIFT);
}

static void e1000_read_mac_address(void)
{
    const uint32_t ral = mmio_read32(E1000_REG_RAL0);
    const uint32_t rah = mmio_read32(E1000_REG_RAH0);

    if (ral != 0 || (rah & 0xFFFF) != 0)
    {
        g_nic.mac_address[0] = (uint8_t)(ral & 0xFF);
        g_nic.mac_address[1] = (uint8_t)((ral >> 8) & 0xFF);
        g_nic.mac_address[2] = (uint8_t)((ral >> 16) & 0xFF);
        g_nic.mac_address[3] = (uint8_t)((ral >> 24) & 0xFF);
        g_nic.mac_address[4] = (uint8_t)(rah & 0xFF);
        g_nic.mac_address[5] = (uint8_t)((rah >> 8) & 0xFF);
        return;
    }

    log_warn("e1000 RAL0/RAH0 empty, falling back to EEPROM for MAC address");

    for (int i = 0; i < 3; i++)
    {
        const uint16_t word = e1000_eeprom_read((uint8_t)i);
        g_nic.mac_address[i * 2] = (uint8_t)(word & 0xFF);
        g_nic.mac_address[i * 2 + 1] = (uint8_t)(word >> 8);
    }
}

static void e1000_unmask_irq(const uint8_t irq_line)
{
    uint16_t port = PIC1_DATA;
    uint8_t irq = irq_line;

    if (irq >= 8)
    {
        port = PIC2_DATA;
        irq -= 8;
    }

    const uint8_t mask = inb(port) & ~((uint8_t)(1 << irq));
    outb(port, mask);
}

static void e1000_drain_rx(void)
{
    while (g_nic.rx_ring[g_nic.rx_cur].status & E1000_RXD_STATUS_DD)
    {
        const uint32_t idx = g_nic.rx_cur;
        e1000_rx_desc_t* desc = &g_nic.rx_ring[idx];

        if ((desc->status & E1000_RXD_STATUS_EOP) && desc->length > 0 && desc->length <= E1000_BUFFER_SIZE)
        {
            net_stack_handle_frame(g_nic.rx_buffer_virt[idx], desc->length);
        }
        else
        {
            log_warn_fmt("e1000 dropping fragmented/invalid RX descriptor, len=%d", desc->length);
        }

        desc->status = 0;

        g_nic.rx_cur = (idx + 1) % E1000_RX_DESC_COUNT;
        mmio_write32(E1000_REG_RDT, idx);
    }
}

static void e1000_irq_handler(struct registers* regs)
{
    UNUSED(regs);

    // Reading ICR both tells us the cause and clears it.
    const uint32_t cause = mmio_read32(E1000_REG_ICR);

    if (cause == 0)
    {
        return;
    }

    if (cause & (E1000_INT_RXT0 | E1000_INT_RXO))
    {
        if (cause & E1000_INT_RXO)
        {
            log_warn("e1000 receiver overrun");
        }
        e1000_drain_rx();
    }

    if (cause & E1000_INT_LSC)
    {
        const uint32_t status = mmio_read32(E1000_REG_STATUS);
        log_info_fmt("e1000 link status changed: %s", (status & (1u << 1)) ? "up" : "down");
    }
}

bool network_is_present(void)
{
    return g_nic.present || yukon2_is_present();
}

bool network_get_debug_status(network_debug_status_t* out_status)
{
    if (g_nic.present)
    {
        return false;
    }
    return yukon2_get_debug_status(out_status);
}

void network_poll(void)
{
    if (!g_nic.present)
    {
        yukon2_poll();
    }
}

void network_get_traffic_stats(network_traffic_internal_t* out_traffic)
{
    if (!out_traffic)
    {
        return;
    }

    if (g_nic.present)
    {
        out_traffic->rx_bytes = mmio_read32(E1000_REG_GPRC);
        out_traffic->tx_bytes = mmio_read32(E1000_REG_GPTC);
        out_traffic->rx_packets = mmio_read32(E1000_REG_GPRC);
        out_traffic->tx_packets = mmio_read32(E1000_REG_GPTC);
    }
    else
    {
        yukon2_get_traffic_stats(out_traffic);
    }
}

bool network_get_mac_address(uint8_t* out_mac)
{
    if (!g_nic.present)
    {
        return yukon2_get_mac_address(out_mac);
    }
    if (!out_mac)
    {
        return false;
    }

    memcpy(out_mac, g_nic.mac_address, 6);
    return true;
}

bool network_send(const uint8_t* data, const size_t length)
{
    if (!g_nic.present)
    {
        return yukon2_send(data, length);
    }
    if (!data || length == 0 || length > E1000_BUFFER_SIZE)
    {
        return false;
    }

    const uint32_t idx = g_nic.tx_tail;
    e1000_tx_desc_t* desc = &g_nic.tx_ring[idx];

    if (desc->cmd != 0 && !(desc->status & E1000_TXD_STATUS_DD))
    {
        log_warn("e1000 TX ring full, dropping frame");
        return false;
    }

    memcpy(g_nic.tx_buffer_virt[idx], data, length);

    desc->addr = g_nic.tx_buffer_phys[idx];
    desc->length = (uint16_t)length;
    desc->cso = 0;
    desc->cmd = E1000_TXD_CMD_EOP | E1000_TXD_CMD_IFCS | E1000_TXD_CMD_RS;
    desc->status = 0;
    desc->css = 0;
    desc->special = 0;

    g_nic.tx_tail = (idx + 1) % E1000_TX_DESC_COUNT;
    mmio_write32(E1000_REG_TDT, g_nic.tx_tail);

    return true;
}

static struct pci_device* e1000_find_device(void)
{
    static const uint16_t known_ids[] = { E1000_KNOWN_DEVICE_IDS };

    for (size_t i = 0; i < ARRAY_SIZE(known_ids); i++)
    {
        struct pci_device* dev = pci_find_device_by_id(E1000_VENDOR_INTEL, known_ids[i]);
        if (dev)
        {
            return dev;
        }
    }

    return NULL;
}

bool network_init(void)
{
    memset(&g_nic, 0, sizeof(g_nic));

    struct pci_device* dev = e1000_find_device();
    if (!dev)
    {
        log_info("No e1000-family NIC found");
        if (!yukon2_init())
        {
            return false;
        }

        uint8_t mac[6];
        if (!yukon2_get_mac_address(mac))
        {
            return false;
        }

        net_stack_init(NULL);
        return configure_hardware_address(mac);
    }

    uint8_t is_io = 0;
    const uint32_t bar0 = pci_get_bar(dev, 0, &is_io);
    if (is_io || bar0 == 0)
    {
        log_error("e1000 BAR0 is not a memory BAR, cannot continue");
        return false;
    }

    g_nic.mmio_phys = bar0;
    g_nic.mmio_size = E1000_MMIO_MAP_SIZE;
    g_nic.irq_line = dev->interrupt_line;

    g_nic.mmio_base = (volatile uint8_t*)vmm_map_temp(g_nic.mmio_phys, g_nic.mmio_size);
    if (!g_nic.mmio_base)
    {
        log_error("e1000 failed to map MMIO region");
        return false;
    }

    pci_enable_bus_mastering(dev);

    // Disable interrupts while we bring the chip up.
    mmio_write32(E1000_REG_IMC, 0xFFFFFFFF);

    // Reset, then wait for the chip to clear the bit itself.
    mmio_write32(E1000_REG_CTRL, mmio_read32(E1000_REG_CTRL) | E1000_CTRL_RST);
    uint32_t timeout = 1000000;
    while ((mmio_read32(E1000_REG_CTRL) & E1000_CTRL_RST) && --timeout)
    {
        io_wait();
    }
    if (timeout == 0)
    {
        log_error("e1000 reset timed out");
        return false;
    }

    mmio_write32(E1000_REG_IMC, 0xFFFFFFFF);
    mmio_read32(E1000_REG_ICR);

    e1000_read_mac_address();

    for (int i = 0; i < 128; i++)
    {
        mmio_write32((uint16_t)(E1000_REG_MTA + i * 4), 0);
    }

    // RX ring setup...
    uint32_t rx_ring_phys = 0;
    g_nic.rx_ring = (e1000_rx_desc_t*)dma_alloc_page(&rx_ring_phys);
    if (!g_nic.rx_ring)
    {
        log_error("e1000 failed to allocate RX descriptor ring");
        return false;
    }
    memset(g_nic.rx_ring, 0, PMM_BLOCK_SIZE);
    g_nic.rx_ring_phys = rx_ring_phys;

    for (int i = 0; i < E1000_RX_DESC_COUNT; i++)
    {
        uint32_t buf_phys = 0;
        void* buf_virt = dma_alloc_page(&buf_phys);
        if (!buf_virt)
        {
            log_error_fmt("e1000 failed to allocate RX buffer %d", i);
            return false;
        }

        g_nic.rx_buffer_virt[i] = (uint8_t*)buf_virt;
        g_nic.rx_buffer_phys[i] = buf_phys;
        g_nic.rx_ring[i].addr = buf_phys;
        g_nic.rx_ring[i].status = 0;
    }

    mmio_write32(E1000_REG_RDBAL, g_nic.rx_ring_phys);
    mmio_write32(E1000_REG_RDBAH, 0);
    mmio_write32(E1000_REG_RDLEN, E1000_RX_DESC_COUNT * sizeof(e1000_rx_desc_t));
    mmio_write32(E1000_REG_RDH, 0);
    mmio_write32(E1000_REG_RDT, E1000_RX_DESC_COUNT - 1);
    g_nic.rx_cur = 0;

    //TX ring setup ....
    uint32_t tx_ring_phys = 0;
    g_nic.tx_ring = (e1000_tx_desc_t*)dma_alloc_page(&tx_ring_phys);
    if (!g_nic.tx_ring)
    {
        log_error("e1000 failed to allocate TX descriptor ring");
        return false;
    }
    memset(g_nic.tx_ring, 0, PMM_BLOCK_SIZE);
    g_nic.tx_ring_phys = tx_ring_phys;

    for (int i = 0; i < E1000_TX_DESC_COUNT; i++)
    {
        uint32_t buf_phys = 0;
        void* buf_virt = dma_alloc_page(&buf_phys);
        if (!buf_virt)
        {
            log_error_fmt("e1000 failed to allocate TX buffer %d", i);
            return false;
        }

        g_nic.tx_buffer_virt[i] = (uint8_t*)buf_virt;
        g_nic.tx_buffer_phys[i] = buf_phys;
        g_nic.tx_ring[i].status = E1000_TXD_STATUS_DD;
    }

    mmio_write32(E1000_REG_TDBAL, g_nic.tx_ring_phys);
    mmio_write32(E1000_REG_TDBAH, 0);
    mmio_write32(E1000_REG_TDLEN, E1000_TX_DESC_COUNT * sizeof(e1000_tx_desc_t));
    mmio_write32(E1000_REG_TDH, 0);
    mmio_write32(E1000_REG_TDT, 0);
    g_nic.tx_tail = 0;

    mmio_write32(E1000_REG_TIPG, E1000_TIPG_DEFAULT);
    mmio_write32(E1000_REG_TCTL, E1000_TCTL_DEFAULT);
    mmio_write32(E1000_REG_RCTL, E1000_RCTL_DEFAULT);

    mmio_write32(E1000_REG_CTRL, mmio_read32(E1000_REG_CTRL) | E1000_CTRL_SLU | E1000_CTRL_ASDE);

    if (g_nic.irq_line < 16)
    {
        register_interrupt_handler((uint8_t)(PIC1_VECTOR_OFFSET + g_nic.irq_line), e1000_irq_handler);
        e1000_unmask_irq(g_nic.irq_line);
    }
    else
    {
        log_warn_fmt("e1000 interrupt_line %d looks invalid, IRQ not hooked", g_nic.irq_line);
    }

    mmio_write32(E1000_REG_IMS, E1000_IMS_ENABLE);

    g_nic.present = true;

    log_info_fmt("e1000 initialized: mmio=0x%x irq=%d mac=%x:%x:%x:%x:%x:%x",
                 g_nic.mmio_phys, g_nic.irq_line,
                 g_nic.mac_address[0], g_nic.mac_address[1], g_nic.mac_address[2],
                 g_nic.mac_address[3], g_nic.mac_address[4], g_nic.mac_address[5]);

    net_stack_init(NULL);
    configure_hardware_address(g_nic.mac_address);

    return true;
}
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000
