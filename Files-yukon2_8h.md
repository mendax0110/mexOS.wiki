---
title: kernel/drivers/network/yukon2.h

---

# kernel/drivers/network/yukon2.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[yukon_le_t](Classes/structyukon__le__t)** <br>Yukon LE (List Element) structure for RX/TX descriptors.  |
| struct | **[yukon_status_le_t](Classes/structyukon__status__le__t)** <br>Yukon Status LE (List Element) structure for status descriptors.  |
| struct | **[yukon2_device_t](Classes/structyukon2__device__t)** <br>Yukon-II device structure for tracking state and resources.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[yukon2_init](Files/yukon2_8h#function-yukon2-init)**(void )<br>Initialize the Yukon-II network interface.  |
| bool | **[yukon2_is_present](Files/yukon2_8h#function-yukon2-is-present)**(void )<br>Check if the Yukon-II network interface is present.  |
| bool | **[yukon2_get_mac_address](Files/yukon2_8h#function-yukon2-get-mac-address)**(uint8_t * out_mac)<br>Retrieve the MAC address of the Yukon-II network interface.  |
| bool | **[yukon2_send](Files/yukon2_8h#function-yukon2-send)**(const uint8_t * data, size_t length)<br>Send a network frame using the Yukon-II network interface.  |
| void | **[yukon2_poll](Files/yukon2_8h#function-yukon2-poll)**(void )<br>Poll the Yukon-II network interface for received frames and status updates.  |
| bool | **[yukon2_get_debug_status](Files/yukon2_8h#function-yukon2-get-debug-status)**([network_debug_status_t](Classes/structnetwork__debug__status__t) * out_status)<br>Retrieve debug status information from the Yukon-II network interface.  |
| void | **[yukon2_get_traffic_stats](Files/yukon2_8h#function-yukon2-get-traffic-stats)**([network_traffic_internal_t](Classes/structnetwork__traffic__internal__t) * out_traffic)<br>Retrieve network traffic statistics from the Yukon-II network interface.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[YUKON_VENDOR_ID](Files/yukon2_8h#define-yukon-vendor-id)**  |
|  | **[YUKON_DEVICE_ID](Files/yukon2_8h#define-yukon-device-id)**  |
|  | **[YUKON_MMIO_SIZE](Files/yukon2_8h#define-yukon-mmio-size)**  |
|  | **[YUKON_RX_COUNT](Files/yukon2_8h#define-yukon-rx-count)**  |
|  | **[YUKON_RX_RING_COUNT](Files/yukon2_8h#define-yukon-rx-ring-count)**  |
|  | **[YUKON_TX_COUNT](Files/yukon2_8h#define-yukon-tx-count)**  |
|  | **[YUKON_STATUS_COUNT](Files/yukon2_8h#define-yukon-status-count)**  |
|  | **[YUKON_FRAME_SIZE](Files/yukon2_8h#define-yukon-frame-size)**  |
|  | **[B0_CTST](Files/yukon2_8h#define-b0-ctst)**  |
|  | **[B0_IMSK](Files/yukon2_8h#define-b0-imsk)**  |
|  | **[B0_Y2_SP_ISRC2](Files/yukon2_8h#define-b0-y2-sp-isrc2)**  |
|  | **[B0_Y2_SP_LISR](Files/yukon2_8h#define-b0-y2-sp-lisr)**  |
|  | **[B0_Y2_SP_ICR](Files/yukon2_8h#define-b0-y2-sp-icr)**  |
|  | **[B2_MAC_1](Files/yukon2_8h#define-b2-mac-1)**  |
|  | **[B2_E_0](Files/yukon2_8h#define-b2-e-0)**  |
|  | **[B2_TST_CTRL1](Files/yukon2_8h#define-b2-tst-ctrl1)**  |
|  | **[B2_CHIP_ID](Files/yukon2_8h#define-b2-chip-id)**  |
|  | **[B8_Q_REGS](Files/yukon2_8h#define-b8-q-regs)**  |
|  | **[Y2_B8_PREF_REGS](Files/yukon2_8h#define-y2-b8-pref-regs)**  |
|  | **[B16_RAM_REGS](Files/yukon2_8h#define-b16-ram-regs)**  |
|  | **[STAT_CTRL](Files/yukon2_8h#define-stat-ctrl)**  |
|  | **[STAT_LAST_IDX](Files/yukon2_8h#define-stat-last-idx)**  |
|  | **[STAT_LIST_ADDR_LO](Files/yukon2_8h#define-stat-list-addr-lo)**  |
|  | **[STAT_LIST_ADDR_HI](Files/yukon2_8h#define-stat-list-addr-hi)**  |
|  | **[STAT_PUT_IDX](Files/yukon2_8h#define-stat-put-idx)**  |
|  | **[STAT_FIFO_WM](Files/yukon2_8h#define-stat-fifo-wm)**  |
|  | **[STAT_FIFO_ISR_WM](Files/yukon2_8h#define-stat-fifo-isr-wm)**  |
|  | **[STAT_LEV_TIMER_INI](Files/yukon2_8h#define-stat-lev-timer-ini)**  |
|  | **[STAT_LEV_TIMER_CTRL](Files/yukon2_8h#define-stat-lev-timer-ctrl)**  |
|  | **[STAT_TX_TIMER_INI](Files/yukon2_8h#define-stat-tx-timer-ini)**  |
|  | **[STAT_TX_TIMER_CTRL](Files/yukon2_8h#define-stat-tx-timer-ctrl)**  |
|  | **[STAT_ISR_TIMER_INI](Files/yukon2_8h#define-stat-isr-timer-ini)**  |
|  | **[STAT_ISR_TIMER_CTRL](Files/yukon2_8h#define-stat-isr-timer-ctrl)**  |
|  | **[BASE_GMAC_1](Files/yukon2_8h#define-base-gmac-1)**  |
|  | **[Q_R1](Files/yukon2_8h#define-q-r1)**  |
|  | **[Q_XA1](Files/yukon2_8h#define-q-xa1)**  |
|  | **[Q_CSR](Files/yukon2_8h#define-q-csr)**  |
|  | **[Q_WM](Files/yukon2_8h#define-q-wm)**  |
|  | **[PREF_UNIT_CTRL](Files/yukon2_8h#define-pref-unit-ctrl)**  |
|  | **[PREF_UNIT_LAST_IDX](Files/yukon2_8h#define-pref-unit-last-idx)**  |
|  | **[PREF_UNIT_ADDR_LO](Files/yukon2_8h#define-pref-unit-addr-lo)**  |
|  | **[PREF_UNIT_ADDR_HI](Files/yukon2_8h#define-pref-unit-addr-hi)**  |
|  | **[PREF_UNIT_GET_IDX](Files/yukon2_8h#define-pref-unit-get-idx)**  |
|  | **[PREF_UNIT_PUT_IDX](Files/yukon2_8h#define-pref-unit-put-idx)**  |
|  | **[RB_START](Files/yukon2_8h#define-rb-start)**  |
|  | **[RB_END](Files/yukon2_8h#define-rb-end)**  |
|  | **[RB_WP](Files/yukon2_8h#define-rb-wp)**  |
|  | **[RB_RP](Files/yukon2_8h#define-rb-rp)**  |
|  | **[RB_CTRL](Files/yukon2_8h#define-rb-ctrl)**  |
|  | **[RX_GMF_CTRL_T](Files/yukon2_8h#define-rx-gmf-ctrl-t)**  |
|  | **[RX_GMF_FL_MSK](Files/yukon2_8h#define-rx-gmf-fl-msk)**  |
|  | **[RX_GMF_FL_THR](Files/yukon2_8h#define-rx-gmf-fl-thr)**  |
|  | **[RX_GMF_TR_THR](Files/yukon2_8h#define-rx-gmf-tr-thr)**  |
|  | **[TX_GMF_CTRL_T](Files/yukon2_8h#define-tx-gmf-ctrl-t)**  |
|  | **[GMAC_CTRL](Files/yukon2_8h#define-gmac-ctrl)**  |
|  | **[GPHY_CTRL](Files/yukon2_8h#define-gphy-ctrl)**  |
|  | **[GMAC_IRQ_SRC](Files/yukon2_8h#define-gmac-irq-src)**  |
|  | **[GMAC_IRQ_MSK](Files/yukon2_8h#define-gmac-irq-msk)**  |
|  | **[GMAC_LINK_CTRL](Files/yukon2_8h#define-gmac-link-ctrl)**  |
|  | **[GM_GP_CTRL](Files/yukon2_8h#define-gm-gp-ctrl)**  |
|  | **[GM_TX_CTRL](Files/yukon2_8h#define-gm-tx-ctrl)**  |
|  | **[GM_RX_CTRL](Files/yukon2_8h#define-gm-rx-ctrl)**  |
|  | **[GM_TX_FLOW_CTRL](Files/yukon2_8h#define-gm-tx-flow-ctrl)**  |
|  | **[GM_SERIAL_MODE](Files/yukon2_8h#define-gm-serial-mode)**  |
|  | **[GM_SRC_ADDR_1L](Files/yukon2_8h#define-gm-src-addr-1l)**  |
|  | **[GM_SRC_ADDR_2L](Files/yukon2_8h#define-gm-src-addr-2l)**  |
|  | **[GM_SMI_CTRL](Files/yukon2_8h#define-gm-smi-ctrl)**  |
|  | **[GM_SMI_DATA](Files/yukon2_8h#define-gm-smi-data)**  |
|  | **[GM_PHY_ADDR](Files/yukon2_8h#define-gm-phy-addr)**  |
|  | **[GM_MC_ADDR_H1](Files/yukon2_8h#define-gm-mc-addr-h1)**  |
|  | **[GM_MIB_CNT_BASE](Files/yukon2_8h#define-gm-mib-cnt-base)**  |
|  | **[GM_MIB_CNT_END](Files/yukon2_8h#define-gm-mib-cnt-end)**  |
|  | **[GM_RXF_UC_OK](Files/yukon2_8h#define-gm-rxf-uc-ok)**  |
|  | **[GM_TXF_UC_OK](Files/yukon2_8h#define-gm-txf-uc-ok)**  |
|  | **[GM_RXF_BC_OK](Files/yukon2_8h#define-gm-rxf-bc-ok)**  |
|  | **[GM_RXE_FIFO_OV](Files/yukon2_8h#define-gm-rxe-fifo-ov)**  |
|  | **[CS_RST_CLR](Files/yukon2_8h#define-cs-rst-clr)**  |
|  | **[CS_MRST_CLR](Files/yukon2_8h#define-cs-mrst-clr)**  |
|  | **[TST_CFG_WRITE_ON](Files/yukon2_8h#define-tst-cfg-write-on)**  |
|  | **[TST_CFG_WRITE_OFF](Files/yukon2_8h#define-tst-cfg-write-off)**  |
|  | **[GPC_RST_CLR](Files/yukon2_8h#define-gpc-rst-clr)**  |
|  | **[GPC_RST_SET](Files/yukon2_8h#define-gpc-rst-set)**  |
|  | **[GMC_RST_CLR](Files/yukon2_8h#define-gmc-rst-clr)**  |
|  | **[GMLC_RST_CLR](Files/yukon2_8h#define-gmlc-rst-clr)**  |
|  | **[GMLC_RST_SET](Files/yukon2_8h#define-gmlc-rst-set)**  |
|  | **[GM_GPCR_TX_ENA](Files/yukon2_8h#define-gm-gpcr-tx-ena)**  |
|  | **[GM_GPCR_RX_ENA](Files/yukon2_8h#define-gm-gpcr-rx-ena)**  |
|  | **[GM_GPCR_PROM_ENA](Files/yukon2_8h#define-gm-gpcr-prom-ena)**  |
|  | **[GM_RXCR_UCF_ENA](Files/yukon2_8h#define-gm-rxcr-ucf-ena)**  |
|  | **[GM_RXCR_MCF_ENA](Files/yukon2_8h#define-gm-rxcr-mcf-ena)**  |
|  | **[GM_RXCR_CRC_DIS](Files/yukon2_8h#define-gm-rxcr-crc-dis)**  |
|  | **[GM_SMOD_VLAN_ENA](Files/yukon2_8h#define-gm-smod-vlan-ena)**  |
|  | **[GMF_OPER_ON](Files/yukon2_8h#define-gmf-oper-on)**  |
|  | **[GMF_RX_F_FL_ON](Files/yukon2_8h#define-gmf-rx-f-fl-on)**  |
|  | **[GMF_RST_CLR](Files/yukon2_8h#define-gmf-rst-clr)**  |
|  | **[SC_STAT_CLR_IRQ](Files/yukon2_8h#define-sc-stat-clr-irq)**  |
|  | **[SC_STAT_OP_ON](Files/yukon2_8h#define-sc-stat-op-on)**  |
|  | **[SC_STAT_RST_CLR](Files/yukon2_8h#define-sc-stat-rst-clr)**  |
|  | **[TIM_START](Files/yukon2_8h#define-tim-start)**  |
|  | **[BMU_CLR_IRQ_CHK](Files/yukon2_8h#define-bmu-clr-irq-chk)**  |
|  | **[BMU_START](Files/yukon2_8h#define-bmu-start)**  |
|  | **[BMU_FIFO_OP_ON](Files/yukon2_8h#define-bmu-fifo-op-on)**  |
|  | **[BMU_FIFO_ENA](Files/yukon2_8h#define-bmu-fifo-ena)**  |
|  | **[BMU_FIFO_RST](Files/yukon2_8h#define-bmu-fifo-rst)**  |
|  | **[BMU_OP_OFF](Files/yukon2_8h#define-bmu-op-off)**  |
|  | **[BMU_OP_ON](Files/yukon2_8h#define-bmu-op-on)**  |
|  | **[BMU_RST_CLR](Files/yukon2_8h#define-bmu-rst-clr)**  |
|  | **[BMU_CLR_RESET](Files/yukon2_8h#define-bmu-clr-reset)**  |
|  | **[PREF_UNIT_OP_ON](Files/yukon2_8h#define-pref-unit-op-on)**  |
|  | **[PREF_UNIT_RST_CLR](Files/yukon2_8h#define-pref-unit-rst-clr)**  |
|  | **[PREF_UNIT_RST_SET](Files/yukon2_8h#define-pref-unit-rst-set)**  |
|  | **[RB_RST_CLR](Files/yukon2_8h#define-rb-rst-clr)**  |
|  | **[RB_ENA_OP_MD](Files/yukon2_8h#define-rb-ena-op-md)**  |
|  | **[RB_ENA_STFWD](Files/yukon2_8h#define-rb-ena-stfwd)**  |
|  | **[HW_OWNER](Files/yukon2_8h#define-hw-owner)**  |
|  | **[OP_ADDR64](Files/yukon2_8h#define-op-addr64)**  |
|  | **[OP_PACKET](Files/yukon2_8h#define-op-packet)**  |
|  | **[OP_RXSTAT](Files/yukon2_8h#define-op-rxstat)**  |
|  | **[OP_TXINDEXLE](Files/yukon2_8h#define-op-txindexle)**  |
|  | **[Y2_IS_STAT_BMU](Files/yukon2_8h#define-y2-is-stat-bmu)**  |
|  | **[Y2_IS_IRQ_PHY1](Files/yukon2_8h#define-y2-is-irq-phy1)**  |
|  | **[Y2_IS_IRQ_MAC1](Files/yukon2_8h#define-y2-is-irq-mac1)**  |
|  | **[Y2_IS_CHK_RX1](Files/yukon2_8h#define-y2-is-chk-rx1)**  |
|  | **[Y2_IS_CHK_TXA1](Files/yukon2_8h#define-y2-is-chk-txa1)**  |
|  | **[Y2_IS_BASE](Files/yukon2_8h#define-y2-is-base)**  |
|  | **[Y2_IS_PORT_1](Files/yukon2_8h#define-y2-is-port-1)**  |
|  | **[GM_SMI_CT_REG_A_MSK](Files/yukon2_8h#define-gm-smi-ct-reg-a-msk)**  |
|  | **[GM_SMI_CT_OP_RD](Files/yukon2_8h#define-gm-smi-ct-op-rd)**  |
|  | **[GM_SMI_CT_RD_VAL](Files/yukon2_8h#define-gm-smi-ct-rd-val)**  |
|  | **[GM_SMI_CT_BUSY](Files/yukon2_8h#define-gm-smi-ct-busy)**  |
|  | **[GM_PAR_MIB_CLR](Files/yukon2_8h#define-gm-par-mib-clr)**  |
|  | **[PHY_MARV_PHY_STAT](Files/yukon2_8h#define-phy-marv-phy-stat)**  |
|  | **[GMR_FS_JABBER](Files/yukon2_8h#define-gmr-fs-jabber)**  |
|  | **[GMR_FS_UN_SIZE](Files/yukon2_8h#define-gmr-fs-un-size)**  |
|  | **[GMR_FS_BAD_FC](Files/yukon2_8h#define-gmr-fs-bad-fc)**  |
|  | **[GMR_FS_MII_ERR](Files/yukon2_8h#define-gmr-fs-mii-err)**  |
|  | **[GMR_FS_LONG_ERR](Files/yukon2_8h#define-gmr-fs-long-err)**  |
|  | **[GMR_FS_FRAGMENT](Files/yukon2_8h#define-gmr-fs-fragment)**  |
|  | **[GMR_FS_CRC_ERR](Files/yukon2_8h#define-gmr-fs-crc-err)**  |
|  | **[GMR_FS_RX_FF_OV](Files/yukon2_8h#define-gmr-fs-rx-ff-ov)**  |
|  | **[GMR_FS_ANY_ERR](Files/yukon2_8h#define-gmr-fs-any-err)**  |
|  | **[PHY_CTRL](Files/yukon2_8h#define-phy-ctrl)**  |
|  | **[PHY_AN_ADV](Files/yukon2_8h#define-phy-an-adv)**  |
|  | **[PHY_CTRL_ANE](Files/yukon2_8h#define-phy-ctrl-ane)**  |
|  | **[PHY_CTRL_RE_CFG](Files/yukon2_8h#define-phy-ctrl-re-cfg)**  |
|  | **[PHY_AN_10_HALF](Files/yukon2_8h#define-phy-an-10-half)**  |
|  | **[PHY_AN_10_FULL](Files/yukon2_8h#define-phy-an-10-full)**  |
|  | **[PHY_AN_100_HALF](Files/yukon2_8h#define-phy-an-100-half)**  |
|  | **[PHY_AN_100_FULL](Files/yukon2_8h#define-phy-an-100-full)**  |
|  | **[PHY_AN_CSMA](Files/yukon2_8h#define-phy-an-csma)**  |
|  | **[RX_TRUNC_ON](Files/yukon2_8h#define-rx-trunc-on)**  |


## Functions Documentation

### function yukon2_init

```cpp
bool yukon2_init(
    void 
)
```

Initialize the Yukon-II network interface. 

**Return**: true if successful, false otherwise 

### function yukon2_is_present

```cpp
bool yukon2_is_present(
    void 
)
```

Check if the Yukon-II network interface is present. 

**Return**: true if present, false otherwise 

### function yukon2_get_mac_address

```cpp
bool yukon2_get_mac_address(
    uint8_t * out_mac
)
```

Retrieve the MAC address of the Yukon-II network interface. 

**Parameters**: 

  * **out_mac** Pointer to a buffer to store the MAC address (6 bytes) 


**Return**: true if successful, false otherwise 

### function yukon2_send

```cpp
bool yukon2_send(
    const uint8_t * data,
    size_t length
)
```

Send a network frame using the Yukon-II network interface. 

**Parameters**: 

  * **data** Pointer to the data to send 
  * **length** Length of the data in bytes 


**Return**: true if successful, false otherwise 

### function yukon2_poll

```cpp
void yukon2_poll(
    void 
)
```

Poll the Yukon-II network interface for received frames and status updates. 

### function yukon2_get_debug_status

```cpp
bool yukon2_get_debug_status(
    network_debug_status_t * out_status
)
```

Retrieve debug status information from the Yukon-II network interface. 

**Parameters**: 

  * **out_status** Pointer to a structure to store the debug status 


**Return**: true if successful, false otherwise 

### function yukon2_get_traffic_stats

```cpp
void yukon2_get_traffic_stats(
    network_traffic_internal_t * out_traffic
)
```

Retrieve network traffic statistics from the Yukon-II network interface. 

**Parameters**: 

  * **out_traffic** Pointer to a structure to store the traffic statistics 




## Macros Documentation

### define YUKON_VENDOR_ID

```cpp
#define YUKON_VENDOR_ID 0x11AB
```


### define YUKON_DEVICE_ID

```cpp
#define YUKON_DEVICE_ID 0x4352
```


### define YUKON_MMIO_SIZE

```cpp
#define YUKON_MMIO_SIZE 0x4000
```


### define YUKON_RX_COUNT

```cpp
#define YUKON_RX_COUNT 32
```


### define YUKON_RX_RING_COUNT

```cpp
#define YUKON_RX_RING_COUNT 64
```


### define YUKON_TX_COUNT

```cpp
#define YUKON_TX_COUNT 64
```


### define YUKON_STATUS_COUNT

```cpp
#define YUKON_STATUS_COUNT 256
```


### define YUKON_FRAME_SIZE

```cpp
#define YUKON_FRAME_SIZE 2048
```


### define B0_CTST

```cpp
#define B0_CTST 0x0004
```


### define B0_IMSK

```cpp
#define B0_IMSK 0x000C
```


### define B0_Y2_SP_ISRC2

```cpp
#define B0_Y2_SP_ISRC2 0x001C
```


### define B0_Y2_SP_LISR

```cpp
#define B0_Y2_SP_LISR 0x0028
```


### define B0_Y2_SP_ICR

```cpp
#define B0_Y2_SP_ICR 0x002C
```


### define B2_MAC_1

```cpp
#define B2_MAC_1 0x0100
```


### define B2_E_0

```cpp
#define B2_E_0 0x011C
```


### define B2_TST_CTRL1

```cpp
#define B2_TST_CTRL1 0x0158
```


### define B2_CHIP_ID

```cpp
#define B2_CHIP_ID 0x011B
```


### define B8_Q_REGS

```cpp
#define B8_Q_REGS 0x0400
```


### define Y2_B8_PREF_REGS

```cpp
#define Y2_B8_PREF_REGS 0x0450
```


### define B16_RAM_REGS

```cpp
#define B16_RAM_REGS 0x0800
```


### define STAT_CTRL

```cpp
#define STAT_CTRL 0x0E80
```


### define STAT_LAST_IDX

```cpp
#define STAT_LAST_IDX 0x0E84
```


### define STAT_LIST_ADDR_LO

```cpp
#define STAT_LIST_ADDR_LO 0x0E88
```


### define STAT_LIST_ADDR_HI

```cpp
#define STAT_LIST_ADDR_HI 0x0E8C
```


### define STAT_PUT_IDX

```cpp
#define STAT_PUT_IDX 0x0E9C
```


### define STAT_FIFO_WM

```cpp
#define STAT_FIFO_WM 0x0EAC
```


### define STAT_FIFO_ISR_WM

```cpp
#define STAT_FIFO_ISR_WM 0x0EAD
```


### define STAT_LEV_TIMER_INI

```cpp
#define STAT_LEV_TIMER_INI 0x0EB0
```


### define STAT_LEV_TIMER_CTRL

```cpp
#define STAT_LEV_TIMER_CTRL 0x0EB8
```


### define STAT_TX_TIMER_INI

```cpp
#define STAT_TX_TIMER_INI 0x0EC0
```


### define STAT_TX_TIMER_CTRL

```cpp
#define STAT_TX_TIMER_CTRL 0x0EC8
```


### define STAT_ISR_TIMER_INI

```cpp
#define STAT_ISR_TIMER_INI 0x0ED0
```


### define STAT_ISR_TIMER_CTRL

```cpp
#define STAT_ISR_TIMER_CTRL 0x0ED8
```


### define BASE_GMAC_1

```cpp
#define BASE_GMAC_1 0x2800
```


### define Q_R1

```cpp
#define Q_R1 0x0000
```


### define Q_XA1

```cpp
#define Q_XA1 0x0280
```


### define Q_CSR

```cpp
#define Q_CSR 0x34
```


### define Q_WM

```cpp
#define Q_WM 0x40
```


### define PREF_UNIT_CTRL

```cpp
#define PREF_UNIT_CTRL 0x00
```


### define PREF_UNIT_LAST_IDX

```cpp
#define PREF_UNIT_LAST_IDX 0x04
```


### define PREF_UNIT_ADDR_LO

```cpp
#define PREF_UNIT_ADDR_LO 0x08
```


### define PREF_UNIT_ADDR_HI

```cpp
#define PREF_UNIT_ADDR_HI 0x0C
```


### define PREF_UNIT_GET_IDX

```cpp
#define PREF_UNIT_GET_IDX 0x10
```


### define PREF_UNIT_PUT_IDX

```cpp
#define PREF_UNIT_PUT_IDX 0x14
```


### define RB_START

```cpp
#define RB_START 0x00
```


### define RB_END

```cpp
#define RB_END 0x04
```


### define RB_WP

```cpp
#define RB_WP 0x08
```


### define RB_RP

```cpp
#define RB_RP 0x0C
```


### define RB_CTRL

```cpp
#define RB_CTRL 0x28
```


### define RX_GMF_CTRL_T

```cpp
#define RX_GMF_CTRL_T 0x0C48
```


### define RX_GMF_FL_MSK

```cpp
#define RX_GMF_FL_MSK 0x0C4C
```


### define RX_GMF_FL_THR

```cpp
#define RX_GMF_FL_THR 0x0C50
```


### define RX_GMF_TR_THR

```cpp
#define RX_GMF_TR_THR 0x0C54
```


### define TX_GMF_CTRL_T

```cpp
#define TX_GMF_CTRL_T 0x0D00
```


### define GMAC_CTRL

```cpp
#define GMAC_CTRL 0x0F00
```


### define GPHY_CTRL

```cpp
#define GPHY_CTRL 0x0F04
```


### define GMAC_IRQ_SRC

```cpp
#define GMAC_IRQ_SRC 0x0F08
```


### define GMAC_IRQ_MSK

```cpp
#define GMAC_IRQ_MSK 0x0F0C
```


### define GMAC_LINK_CTRL

```cpp
#define GMAC_LINK_CTRL 0x0F10
```


### define GM_GP_CTRL

```cpp
#define GM_GP_CTRL 0x0004
```


### define GM_TX_CTRL

```cpp
#define GM_TX_CTRL 0x0008
```


### define GM_RX_CTRL

```cpp
#define GM_RX_CTRL 0x000C
```


### define GM_TX_FLOW_CTRL

```cpp
#define GM_TX_FLOW_CTRL 0x0010
```


### define GM_SERIAL_MODE

```cpp
#define GM_SERIAL_MODE 0x0018
```


### define GM_SRC_ADDR_1L

```cpp
#define GM_SRC_ADDR_1L 0x001C
```


### define GM_SRC_ADDR_2L

```cpp
#define GM_SRC_ADDR_2L 0x0028
```


### define GM_SMI_CTRL

```cpp
#define GM_SMI_CTRL 0x0080
```


### define GM_SMI_DATA

```cpp
#define GM_SMI_DATA 0x0084
```


### define GM_PHY_ADDR

```cpp
#define GM_PHY_ADDR 0x0088
```


### define GM_MC_ADDR_H1

```cpp
#define GM_MC_ADDR_H1 0x0034
```


### define GM_MIB_CNT_BASE

```cpp
#define GM_MIB_CNT_BASE 0x0100
```


### define GM_MIB_CNT_END

```cpp
#define GM_MIB_CNT_END 0x025C
```


### define GM_RXF_UC_OK

```cpp
#define GM_RXF_UC_OK (GM_MIB_CNT_BASE + 0)
```


### define GM_TXF_UC_OK

```cpp
#define GM_TXF_UC_OK (GM_MIB_CNT_BASE + 4)
```


### define GM_RXF_BC_OK

```cpp
#define GM_RXF_BC_OK (GM_MIB_CNT_BASE + 8)
```


### define GM_RXE_FIFO_OV

```cpp
#define GM_RXE_FIFO_OV (GM_MIB_CNT_BASE + 176)
```


### define CS_RST_CLR

```cpp
#define CS_RST_CLR (1u << 1)
```


### define CS_MRST_CLR

```cpp
#define CS_MRST_CLR (1u << 3)
```


### define TST_CFG_WRITE_ON

```cpp
#define TST_CFG_WRITE_ON (1u << 1)
```


### define TST_CFG_WRITE_OFF

```cpp
#define TST_CFG_WRITE_OFF (1u << 0)
```


### define GPC_RST_CLR

```cpp
#define GPC_RST_CLR (1u << 1)
```


### define GPC_RST_SET

```cpp
#define GPC_RST_SET (1u << 0)
```


### define GMC_RST_CLR

```cpp
#define GMC_RST_CLR (1u << 1)
```


### define GMLC_RST_CLR

```cpp
#define GMLC_RST_CLR (1u << 1)
```


### define GMLC_RST_SET

```cpp
#define GMLC_RST_SET (1u << 0)
```


### define GM_GPCR_TX_ENA

```cpp
#define GM_GPCR_TX_ENA (1u << 12)
```


### define GM_GPCR_RX_ENA

```cpp
#define GM_GPCR_RX_ENA (1u << 11)
```


### define GM_GPCR_PROM_ENA

```cpp
#define GM_GPCR_PROM_ENA (1u << 14)
```


### define GM_RXCR_UCF_ENA

```cpp
#define GM_RXCR_UCF_ENA (1u << 15)
```


### define GM_RXCR_MCF_ENA

```cpp
#define GM_RXCR_MCF_ENA (1u << 14)
```


### define GM_RXCR_CRC_DIS

```cpp
#define GM_RXCR_CRC_DIS (1u << 13)
```


### define GM_SMOD_VLAN_ENA

```cpp
#define GM_SMOD_VLAN_ENA (1u << 9)
```


### define GMF_OPER_ON

```cpp
#define GMF_OPER_ON (1u << 3)
```


### define GMF_RX_F_FL_ON

```cpp
#define GMF_RX_F_FL_ON (1u << 7)
```


### define GMF_RST_CLR

```cpp
#define GMF_RST_CLR (1u << 1)
```


### define SC_STAT_CLR_IRQ

```cpp
#define SC_STAT_CLR_IRQ (1u << 4)
```


### define SC_STAT_OP_ON

```cpp
#define SC_STAT_OP_ON (1u << 3)
```


### define SC_STAT_RST_CLR

```cpp
#define SC_STAT_RST_CLR (1u << 1)
```


### define TIM_START

```cpp
#define TIM_START (1u << 2)
```


### define BMU_CLR_IRQ_CHK

```cpp
#define BMU_CLR_IRQ_CHK (1u << 10)
```


### define BMU_START

```cpp
#define BMU_START (1u << 8)
```


### define BMU_FIFO_OP_ON

```cpp
#define BMU_FIFO_OP_ON (1u << 7)
```


### define BMU_FIFO_ENA

```cpp
#define BMU_FIFO_ENA (1u << 5)
```


### define BMU_FIFO_RST

```cpp
#define BMU_FIFO_RST (1u << 4)
```


### define BMU_OP_OFF

```cpp
#define BMU_OP_OFF (1u << 2)
```


### define BMU_OP_ON

```cpp
#define BMU_OP_ON (1u << 3)
```


### define BMU_RST_CLR

```cpp
#define BMU_RST_CLR (1u << 1)
```


### define BMU_CLR_RESET

```cpp
#define BMU_CLR_RESET (BMU_FIFO_RST | BMU_OP_OFF | BMU_RST_CLR)
```


### define PREF_UNIT_OP_ON

```cpp
#define PREF_UNIT_OP_ON (1u << 3)
```


### define PREF_UNIT_RST_CLR

```cpp
#define PREF_UNIT_RST_CLR (1u << 1)
```


### define PREF_UNIT_RST_SET

```cpp
#define PREF_UNIT_RST_SET (1u << 0)
```


### define RB_RST_CLR

```cpp
#define RB_RST_CLR (1u << 1)
```


### define RB_ENA_OP_MD

```cpp
#define RB_ENA_OP_MD (1u << 3)
```


### define RB_ENA_STFWD

```cpp
#define RB_ENA_STFWD (1u << 5)
```


### define HW_OWNER

```cpp
#define HW_OWNER (1u << 7)
```


### define OP_ADDR64

```cpp
#define OP_ADDR64 0x21
```


### define OP_PACKET

```cpp
#define OP_PACKET 0x41
```


### define OP_RXSTAT

```cpp
#define OP_RXSTAT 0x60
```


### define OP_TXINDEXLE

```cpp
#define OP_TXINDEXLE 0x68
```


### define Y2_IS_STAT_BMU

```cpp
#define Y2_IS_STAT_BMU (1u << 30)
```


### define Y2_IS_IRQ_PHY1

```cpp
#define Y2_IS_IRQ_PHY1 (1u << 4)
```


### define Y2_IS_IRQ_MAC1

```cpp
#define Y2_IS_IRQ_MAC1 (1u << 3)
```


### define Y2_IS_CHK_RX1

```cpp
#define Y2_IS_CHK_RX1 (1u << 2)
```


### define Y2_IS_CHK_TXA1

```cpp
#define Y2_IS_CHK_TXA1 (1u << 0)
```


### define Y2_IS_BASE

```cpp
#define Y2_IS_BASE ((1u << 31) | Y2_IS_STAT_BMU)
```


### define Y2_IS_PORT_1

```cpp
#define Y2_IS_PORT_1 (Y2_IS_IRQ_PHY1 | Y2_IS_IRQ_MAC1 | Y2_IS_CHK_TXA1 | Y2_IS_CHK_RX1)
```


### define GM_SMI_CT_REG_A_MSK

```cpp
#define GM_SMI_CT_REG_A_MSK (0x1Fu << 6)
```


### define GM_SMI_CT_OP_RD

```cpp
#define GM_SMI_CT_OP_RD (1u << 5)
```


### define GM_SMI_CT_RD_VAL

```cpp
#define GM_SMI_CT_RD_VAL (1u << 4)
```


### define GM_SMI_CT_BUSY

```cpp
#define GM_SMI_CT_BUSY (1u << 3)
```


### define GM_PAR_MIB_CLR

```cpp
#define GM_PAR_MIB_CLR (1u << 5)
```


### define PHY_MARV_PHY_STAT

```cpp
#define PHY_MARV_PHY_STAT 0x11
```


### define GMR_FS_JABBER

```cpp
#define GMR_FS_JABBER (1u << 12)
```


### define GMR_FS_UN_SIZE

```cpp
#define GMR_FS_UN_SIZE (1u << 11)
```


### define GMR_FS_BAD_FC

```cpp
#define GMR_FS_BAD_FC (1u << 6)
```


### define GMR_FS_MII_ERR

```cpp
#define GMR_FS_MII_ERR (1u << 5)
```


### define GMR_FS_LONG_ERR

```cpp
#define GMR_FS_LONG_ERR (1u << 4)
```


### define GMR_FS_FRAGMENT

```cpp
#define GMR_FS_FRAGMENT (1u << 3)
```


### define GMR_FS_CRC_ERR

```cpp
#define GMR_FS_CRC_ERR (1u << 1)
```


### define GMR_FS_RX_FF_OV

```cpp
#define GMR_FS_RX_FF_OV (1u << 0)
```


### define GMR_FS_ANY_ERR

```cpp
#define GMR_FS_ANY_ERR                         (GMR_FS_JABBER | GMR_FS_UN_SIZE | GMR_FS_BAD_FC | \
                        GMR_FS_MII_ERR | GMR_FS_LONG_ERR | GMR_FS_FRAGMENT | \
                        GMR_FS_CRC_ERR | GMR_FS_RX_FF_OV)
```


### define PHY_CTRL

```cpp
#define PHY_CTRL 0x00
```


### define PHY_AN_ADV

```cpp
#define PHY_AN_ADV 0x04
```


### define PHY_CTRL_ANE

```cpp
#define PHY_CTRL_ANE (1u << 12)
```


### define PHY_CTRL_RE_CFG

```cpp
#define PHY_CTRL_RE_CFG (1u << 9)
```


### define PHY_AN_10_HALF

```cpp
#define PHY_AN_10_HALF (1u << 5)
```


### define PHY_AN_10_FULL

```cpp
#define PHY_AN_10_FULL (1u << 6)
```


### define PHY_AN_100_HALF

```cpp
#define PHY_AN_100_HALF (1u << 7)
```


### define PHY_AN_100_FULL

```cpp
#define PHY_AN_100_FULL (1u << 8)
```


### define PHY_AN_CSMA

```cpp
#define PHY_AN_CSMA 1u
```


### define RX_TRUNC_ON

```cpp
#define RX_TRUNC_ON (1u << 27)
```


## Source code

```cpp
#ifndef KERNEL_YUKON2_H
#define KERNEL_YUKON2_H

#include "network.h"

#define YUKON_VENDOR_ID 0x11AB
#define YUKON_DEVICE_ID 0x4352
#define YUKON_MMIO_SIZE 0x4000
#define YUKON_RX_COUNT 32
#define YUKON_RX_RING_COUNT 64
#define YUKON_TX_COUNT 64
#define YUKON_STATUS_COUNT 256
#define YUKON_FRAME_SIZE 2048

#define B0_CTST 0x0004
#define B0_IMSK 0x000C
#define B0_Y2_SP_ISRC2 0x001C
#define B0_Y2_SP_LISR 0x0028
#define B0_Y2_SP_ICR 0x002C
#define B2_MAC_1 0x0100
#define B2_E_0 0x011C
#define B2_TST_CTRL1 0x0158
#define B2_CHIP_ID 0x011B
#define B8_Q_REGS 0x0400
#define Y2_B8_PREF_REGS 0x0450
#define B16_RAM_REGS 0x0800
#define STAT_CTRL 0x0E80
#define STAT_LAST_IDX 0x0E84
#define STAT_LIST_ADDR_LO 0x0E88
#define STAT_LIST_ADDR_HI 0x0E8C
#define STAT_PUT_IDX 0x0E9C
#define STAT_FIFO_WM 0x0EAC
#define STAT_FIFO_ISR_WM 0x0EAD
#define STAT_LEV_TIMER_INI 0x0EB0
#define STAT_LEV_TIMER_CTRL 0x0EB8
#define STAT_TX_TIMER_INI 0x0EC0
#define STAT_TX_TIMER_CTRL 0x0EC8
#define STAT_ISR_TIMER_INI 0x0ED0
#define STAT_ISR_TIMER_CTRL 0x0ED8
#define BASE_GMAC_1 0x2800

#define Q_R1 0x0000
#define Q_XA1 0x0280
#define Q_CSR 0x34
#define Q_WM 0x40
#define PREF_UNIT_CTRL 0x00
#define PREF_UNIT_LAST_IDX 0x04
#define PREF_UNIT_ADDR_LO 0x08
#define PREF_UNIT_ADDR_HI 0x0C
#define PREF_UNIT_GET_IDX 0x10
#define PREF_UNIT_PUT_IDX 0x14

#define RB_START 0x00
#define RB_END 0x04
#define RB_WP 0x08
#define RB_RP 0x0C
#define RB_CTRL 0x28

#define RX_GMF_CTRL_T 0x0C48
#define RX_GMF_FL_MSK 0x0C4C
#define RX_GMF_FL_THR 0x0C50
#define RX_GMF_TR_THR 0x0C54
#define TX_GMF_CTRL_T 0x0D00
#define GMAC_CTRL 0x0F00
#define GPHY_CTRL 0x0F04
#define GMAC_IRQ_SRC 0x0F08
#define GMAC_IRQ_MSK 0x0F0C
#define GMAC_LINK_CTRL 0x0F10

#define GM_GP_CTRL 0x0004
#define GM_TX_CTRL 0x0008
#define GM_RX_CTRL 0x000C
#define GM_TX_FLOW_CTRL 0x0010
#define GM_SERIAL_MODE 0x0018
#define GM_SRC_ADDR_1L 0x001C
#define GM_SRC_ADDR_2L 0x0028
#define GM_SMI_CTRL 0x0080
#define GM_SMI_DATA 0x0084
#define GM_PHY_ADDR 0x0088
#define GM_MC_ADDR_H1 0x0034
#define GM_MIB_CNT_BASE 0x0100
#define GM_MIB_CNT_END 0x025C
#define GM_RXF_UC_OK (GM_MIB_CNT_BASE + 0)
#define GM_TXF_UC_OK (GM_MIB_CNT_BASE + 4)
#define GM_RXF_BC_OK (GM_MIB_CNT_BASE + 8)
#define GM_RXE_FIFO_OV (GM_MIB_CNT_BASE + 176)

#define CS_RST_CLR (1u << 1)
#define CS_MRST_CLR (1u << 3)
#define TST_CFG_WRITE_ON (1u << 1)
#define TST_CFG_WRITE_OFF (1u << 0)
#define GPC_RST_CLR (1u << 1)
#define GPC_RST_SET (1u << 0)
#define GMC_RST_CLR (1u << 1)
#define GMLC_RST_CLR (1u << 1)
#define GMLC_RST_SET (1u << 0)
#define GM_GPCR_TX_ENA (1u << 12)
#define GM_GPCR_RX_ENA (1u << 11)
#define GM_GPCR_PROM_ENA (1u << 14)
#define GM_RXCR_UCF_ENA (1u << 15)
#define GM_RXCR_MCF_ENA (1u << 14)
#define GM_RXCR_CRC_DIS (1u << 13)
#define GM_SMOD_VLAN_ENA (1u << 9)
#define GMF_OPER_ON (1u << 3)
#define GMF_RX_F_FL_ON (1u << 7)
#define GMF_RST_CLR (1u << 1)
#define SC_STAT_CLR_IRQ (1u << 4)
#define SC_STAT_OP_ON (1u << 3)
#define SC_STAT_RST_CLR (1u << 1)
#define TIM_START (1u << 2)
#define BMU_CLR_IRQ_CHK (1u << 10)
#define BMU_START (1u << 8)
#define BMU_FIFO_OP_ON (1u << 7)
#define BMU_FIFO_ENA (1u << 5)
#define BMU_FIFO_RST (1u << 4)
#define BMU_OP_OFF (1u << 2)
#define BMU_OP_ON (1u << 3)
#define BMU_RST_CLR (1u << 1)
#define BMU_CLR_RESET (BMU_FIFO_RST | BMU_OP_OFF | BMU_RST_CLR)
#define PREF_UNIT_OP_ON (1u << 3)
#define PREF_UNIT_RST_CLR (1u << 1)
#define PREF_UNIT_RST_SET (1u << 0)
#define RB_RST_CLR (1u << 1)
#define RB_ENA_OP_MD (1u << 3)
#define RB_ENA_STFWD (1u << 5)
#define HW_OWNER (1u << 7)
#define OP_ADDR64 0x21
#define OP_PACKET 0x41
#define OP_RXSTAT 0x60
#define OP_TXINDEXLE 0x68
#define Y2_IS_STAT_BMU (1u << 30)
#define Y2_IS_IRQ_PHY1 (1u << 4)
#define Y2_IS_IRQ_MAC1 (1u << 3)
#define Y2_IS_CHK_RX1 (1u << 2)
#define Y2_IS_CHK_TXA1 (1u << 0)
#define Y2_IS_BASE ((1u << 31) | Y2_IS_STAT_BMU)
#define Y2_IS_PORT_1 (Y2_IS_IRQ_PHY1 | Y2_IS_IRQ_MAC1 | Y2_IS_CHK_TXA1 | Y2_IS_CHK_RX1)
#define GM_SMI_CT_REG_A_MSK (0x1Fu << 6)
#define GM_SMI_CT_OP_RD (1u << 5)
#define GM_SMI_CT_RD_VAL (1u << 4)
#define GM_SMI_CT_BUSY (1u << 3)
#define GM_PAR_MIB_CLR (1u << 5)
#define PHY_MARV_PHY_STAT 0x11
#define GMR_FS_JABBER (1u << 12)
#define GMR_FS_UN_SIZE (1u << 11)
#define GMR_FS_BAD_FC (1u << 6)
#define GMR_FS_MII_ERR (1u << 5)
#define GMR_FS_LONG_ERR (1u << 4)
#define GMR_FS_FRAGMENT (1u << 3)
#define GMR_FS_CRC_ERR (1u << 1)
#define GMR_FS_RX_FF_OV (1u << 0)
#define GMR_FS_ANY_ERR (GMR_FS_JABBER | GMR_FS_UN_SIZE | GMR_FS_BAD_FC | \
                        GMR_FS_MII_ERR | GMR_FS_LONG_ERR | GMR_FS_FRAGMENT | \
                        GMR_FS_CRC_ERR | GMR_FS_RX_FF_OV)
#define PHY_CTRL 0x00
#define PHY_AN_ADV 0x04
#define PHY_CTRL_ANE (1u << 12)
#define PHY_CTRL_RE_CFG (1u << 9)
#define PHY_AN_10_HALF (1u << 5)
#define PHY_AN_10_FULL (1u << 6)
#define PHY_AN_100_HALF (1u << 7)
#define PHY_AN_100_FULL (1u << 8)
#define PHY_AN_CSMA 1u
#define RX_TRUNC_ON (1u << 27)

typedef struct yukon_le
{
    uint32_t address;
    uint16_t length;
    uint8_t control;
    volatile uint8_t opcode;
} PACKED yukon_le_t;

typedef struct yukon_status_le
{
    uint32_t status;
    uint16_t length;
    uint8_t css;
    volatile uint8_t opcode;
} PACKED yukon_status_le_t;

typedef struct yukon2_device
{
    volatile uint8_t* mmio;
    uint8_t irq_line;
    uint8_t mac[6];
    yukon_le_t* rx_ring;
    uint32_t rx_ring_phys;
    uint8_t* rx_buffers[YUKON_RX_COUNT];
    uint32_t rx_buffer_phys[YUKON_RX_COUNT];
    yukon_le_t* tx_ring;
    uint32_t tx_ring_phys;
    uint8_t* tx_buffers[YUKON_TX_COUNT];
    uint32_t tx_buffer_phys[YUKON_TX_COUNT];
    yukon_status_le_t* status_ring;
    uint32_t status_ring_phys;
    uint16_t rx_consumer;
    uint16_t rx_producer;
    uint16_t tx_consumer;
    uint16_t tx_producer;
    uint16_t status_consumer;
    network_debug_status_t debug;
    bool present;
} yukon2_device_t;

bool yukon2_init(void);

bool yukon2_is_present(void);

bool yukon2_get_mac_address(uint8_t* out_mac);

bool yukon2_send(const uint8_t* data, size_t length);

void yukon2_poll(void);

bool yukon2_get_debug_status(network_debug_status_t* out_status);

void yukon2_get_traffic_stats(network_traffic_internal_t* out_traffic);

#endif
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000
