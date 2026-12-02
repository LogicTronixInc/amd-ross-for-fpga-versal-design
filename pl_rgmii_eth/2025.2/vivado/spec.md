# PL 1G RGMII Ethernet on VEK280: technical specification

This is the spec file for PL 1G RGMII Ethernet project on VEK280. The design connects the VEK280 PL Ethernet PHY (PHY0, an ADIN1300 at
MDIO address 2) to the Versal processing system through the AXI 1G/2.5G Ethernet Subsystem
and an AXI DMA.

## Board and part

| Item | Value |
|---|---|
| Board | AMD Versal AI Edge Series VEK280 Evaluation Kit |
| Part | `xcve2802-vsvh1760-2MP-e-S` |
| Board part | `xilinx.com:vek280:part0`, at the version that the Vivado release provides |
| Ethernet PHY | ADIN1300 (PHY0), RGMII, MDIO address 2 |
| Memory | LPDDR4, through one NoC memory controller |

## Project settings

| Setting | Value |
|---|---|
| Project name | `pl_1g_rgmii_eth` |
| Target language | Verilog |
| Block design name | `pl_1g_eth` |
| Top module | `pl_1g_eth_wrapper`, generated with `make_wrapper -top` |
| Block-design synthesis mode | `synth_checkpoint_mode None` (global synthesis) |
| Constraints file | `constraints/pl_eth_vek280.xdc` in `constrs_1`, `used_in_synthesis true` |
| Synthesis strategy | Default strategy of the Vivado release |
| Implementation strategy | Default strategy of the Vivado release |
| Synthesis global retiming | Off. See [Synthesis settings](#synthesis-settings) |
| Hardware export | `pl_1g_eth.xsa`, including the device image |

## Synthesis settings

Set global retiming off on the synthesis run:

```tcl
set_property STEPS.SYNTH_DESIGN.ARGS.GLOBAL_RETIMING off [get_runs synth_1]
```

| Property | Value |
|---|---|
| `STEPS.SYNTH_DESIGN.ARGS.GLOBAL_RETIMING` on `synth_1` | `off` |

The Vivado default, `auto`, turns retiming on for Versal devices. Retiming renames the
static configuration registers of the Ethernet MAC (`managen/conf/int_*_reg`) with a
`_fret` suffix. The false-path constraints in the IP file `bd_*_mac_0_clocks.xdc` then no
longer match those registers, and the paths from `clk_pl_0` to the Ethernet clocks fail
setup timing. With retiming off, the register names match the IP constraints.

Pass conditions:

- The property reads back as `off`.
- The synthesis log has no `Retiming module` lines.
- `get_cells -quiet -hier -filter {NAME =~ *managen/conf/*fret*}` returns no cells.

## Block diagram

The design has three views: the control and Ethernet path, the memory path, and the clocks,
resets, and interrupts. [Connections](#connections) lists every net.

### Control and Ethernet path

The PS reaches the two register blocks through `smc_ctrl`. The DMA moves frames between
memory and the Ethernet MAC over AXI4-Stream, and the MAC drives the board PHY.

```text
+-----------------+  M_AXI_FPD  +--------------------+
|  versal_cips_0  |------------>|      smc_ctrl      |
+-----------------+             |  SmartConnect 1x2  |
                                +--------------------+
                                   |              |
                           M00_AXI |              | M01_AXI
                                   v              v
                    +------------------+    +------------------+              +--------------+
                    |    axi_dma_0     |    |  axi_ethernet_0  |  phy0_rgmii  |   ADIN1300   |
                    |                  |    |                  |<------------>|   PHY0       |
                    | S_AXI_LITE       |    | s_axi            |  phy0_mdio   |   MDIO addr 2|
                    | @ 0xA404_0000    |    | @ 0xA400_0000    |<------------>|              |
                    |                  |    |                  |  phy0_rst_n  |              |
                    |     M_AXIS_MM2S  |--->| s_axis_txd       |------------->|              |
                    |     M_AXIS_CNTRL |--->| s_axis_txc       |              +--------------+
                    |     S_AXIS_S2MM  |<---| m_axis_rxd       |
                    |     S_AXIS_STS   |<---| m_axis_rxs       |
                    +------------------+    +------------------+
```

### Memory path

The PS and the DMA reach LPDDR4 through `axi_noc_0`, which holds one LPDDR4 memory
controller.

```text
+-----------------+  FPD_CCI_NOC_0-3   +------------------------+                +----------+
|  versal_cips_0  |------------------->| S00-S03                |  CH0_LPDDR4_0  |          |
|                 |  LPD_AXI_NOC_0     |                        |--------------->|  LPDDR4  |
|                 |------------------->| S04      axi_noc_0     |  CH1_LPDDR4_0  |  (board) |
|                 |  PMC_NOC_AXI_0     |                        |--------------->|          |
|                 |------------------->| S05   1 LPDDR4 memory  |                +----------+
+-----------------+                    |       controller       |
                                       |                        |  sys_clk0
+-----------------+  M_AXI_SG          |                        |<--------------- lpddr4_clk1
|    axi_dma_0    |------------------->| S06                    |                 (200 MHz)
|                 |  M_AXI_MM2S        |                        |
|                 |------------------->| S07                    |
|                 |  M_AXI_S2MM        |                        |
|                 |------------------->| S08                    |
+-----------------+                    +------------------------+
```

### Clocks, resets, and interrupts

```text
versal_cips_0/pl0_ref_clk (100 MHz)
  +--> clk_wizard_0/clk_in1
  |      +--> clk_out_125 (125 MHz)      --> axi_ethernet_0/gtx_clk
  |      +--> clk_out_333 (333.333 MHz)  --> axi_ethernet_0/ref_clk
  +--> smc_ctrl, axi_dma_0, axi_ethernet_0 (AXI and AXI4-Stream clocks)
  +--> proc_sys_reset_pl_ref_clk, versal_cips_0/m_axi_fpd_aclk, axi_noc_0/aclk6

versal_cips_0/pl0_resetn
  +--> clk_wizard_0/resetn
  +--> proc_sys_reset_pl_ref_clk
         +--> interconnect_aresetn  --> smc_ctrl
         +--> peripheral_aresetn    --> axi_dma_0, axi_ethernet_0 (AXI4-Lite)

axi_dma_0 stream resets             --> axi_ethernet_0 axi_txd, axi_txc, axi_rxd, axi_rxs resets

versal_cips_0 interrupts
  pl_ps_irq0  <-- axi_dma_0/mm2s_introut
  pl_ps_irq1  <-- axi_dma_0/s2mm_introut
  pl_ps_irq2  <-- axi_ethernet_0/mac_irq
  pl_ps_irq3  <-- axi_ethernet_0/interrupt
```

## IP list

The VLNV column gives each IP without a version. Use the version that the Vivado release
provides.

| Instance | IP (VLNV without version) | Purpose |
|---|---|---|
| `versal_cips_0` | `xilinx.com:ip:versal_cips` | Processing system, PL clock and reset, interrupts |
| `axi_noc_0` | `xilinx.com:ip:axi_noc` | NoC and LPDDR4 memory controller |
| `clk_wizard_0` | `xilinx.com:ip:clk_wizard` | 125 MHz and 333.333 MHz Ethernet clocks |
| `smc_ctrl` | `xilinx.com:ip:smartconnect` | AXI4-Lite control path from the PS |
| `axi_ethernet_0` | `xilinx.com:ip:axi_ethernet` | AXI 1G/2.5G Ethernet Subsystem, RGMII |
| `axi_dma_0` | `xilinx.com:ip:axi_dma` | Scatter-gather DMA for Ethernet frames |
| `proc_sys_reset_pl_ref_clk` | `xilinx.com:ip:proc_sys_reset` | Resets in the 100 MHz domain |

## External ports

| Port | Kind | Mode or direction | Interface VLNV or type | Connects to |
|---|---|---|---|---|
| `ch0_lpddr4_trip1` | Interface | Master | `xilinx.com:interface:lpddr4_rtl` | `axi_noc_0/CH0_LPDDR4_0` |
| `ch1_lpddr4_trip1` | Interface | Master | `xilinx.com:interface:lpddr4_rtl` | `axi_noc_0/CH1_LPDDR4_0` |
| `lpddr4_clk1` | Interface | Slave, `FREQ_HZ 200000000` | `xilinx.com:interface:diff_clock_rtl` | `axi_noc_0/sys_clk0` |
| `phy0_mdio` | Interface | Master | `xilinx.com:interface:mdio_rtl` | `axi_ethernet_0/mdio` |
| `phy0_rgmii` | Interface | Master | `xilinx.com:interface:rgmii_rtl` | `axi_ethernet_0/rgmii` |
| `phy0_rst_n` | Port | Output, `[0:0]`, type `rst` | — | `axi_ethernet_0/phy_rst_n` |

The three LPDDR4 ports come from the VEK280 board interfaces, which set their pin
locations. The three Ethernet ports take their pin locations from the
[constraints](#constraints).

## IP settings

### versal_cips_0

The CIPS uses the VEK280 board preset, with the design settings in the second table on top.

Block automation settings:

| Option | Value |
|---|---|
| Design flow | Full System |
| Apply Board Preset | Yes (`PS_BOARD_INTERFACE ps_pmc_fixed_io`) |
| Debug configuration | JTAG |
| Boot configuration | Custom |
| Configure NoC | Add new AXI NoC |
| Memory controller type | LPDDR |
| Number of DDR memory controllers | None |
| Number of LPDDR memory controllers | 1 |
| PL clocks | 1 |
| PL resets | 1 |

```tcl
apply_bd_automation -rule xilinx.com:bd_rule:cips -config { \
  board_preset {Yes} boot_config {Custom} configure_noc {Add new AXI NoC} \
  debug_config {JTAG} design_flow {Full System} mc_type {LPDDR} \
  num_mc_ddr {None} num_mc_lpddr {1} pl_clocks {1} pl_resets {1} } \
  [get_bd_cells versal_cips_0]
```

Design settings in `CONFIG.PS_PMC_CONFIG`, merged into the preset:

```tcl
set_property CONFIG.PS_PMC_CONFIG { \
  PMC_CRP_PL0_REF_CTRL_FREQMHZ {100} \
  PS_NUM_FABRIC_RESETS {1} \
  PS_USE_PMCPL_CLK0 {1} \
  PS_USE_M_AXI_FPD {1} \
  PS_M_AXI_FPD_DATA_WIDTH {32} \
  PS_IRQ_USAGE {{CH0 1} {CH1 1} {CH2 1} {CH3 1} {CH4 1} {CH5 1} {CH6 1} {CH7 1} {CH8 1} {CH9 1} {CH10 0} {CH11 0} {CH12 0} {CH13 0} {CH14 0} {CH15 0}} \
} [get_bd_cells versal_cips_0]
```

Resulting `PS_PMC_CONFIG` keys:

| Key | Value | Source |
|---|---|---|
| `PS_BOARD_INTERFACE` | `ps_pmc_fixed_io` | Preset |
| `DESIGN_MODE`, `DEBUG_MODE` | 1, JTAG | Preset |
| `DDR_MEMORY_MODE` | Connectivity to DDR via NOC | Preset |
| `PMC_REF_CLK_FREQMHZ` | 33.3333 | Preset |
| `PS_UART0_PERIPHERAL` | Enabled, PMC MIO 42-43 (serial console) | Preset |
| `PMC_SD1_PERIPHERAL`, `PMC_SD1_SLOT_TYPE` | Enabled, PMC MIO 26-36, SD 3.0 (boot card) | Preset |
| `PS_ENET0_PERIPHERAL`, `PS_ENET0_MDIO` | Enabled, PS MIO 0-11 and PS MIO 24-25 (PS GEM0) | Preset |
| `PMC_OSPI_PERIPHERAL` | Enabled, PMC MIO 0-11, Single | Preset |
| `PS_USB3_PERIPHERAL` | Enabled, PMC MIO 13-25 | Preset |
| `PS_I2C0_PERIPHERAL`, `PS_I2C1_PERIPHERAL` | Enabled, PMC MIO 46-47 and 44-45 | Preset |
| `PS_CAN0_PERIPHERAL`, `PS_CAN1_PERIPHERAL` | Enabled, PS MIO 14-15 and 16-17 | Preset |
| `PS_USE_FPD_CCI_NOC`, `PS_USE_NOC_LPD_AXI0`, `PMC_USE_PMC_NOC_AXI0` | 1, 1, 1 | Block automation |
| `PMC_CRP_PL0_REF_CTRL_FREQMHZ` | 100 (`pl0_ref_clk`) | Design |
| `PS_USE_PMCPL_CLK0` | 1 | Design |
| `PS_NUM_FABRIC_RESETS` | 1 (`pl0_resetn`) | Design |
| `PS_USE_M_AXI_FPD`, `PS_M_AXI_FPD_DATA_WIDTH` | 1, 32 | Design |
| `PS_IRQ_USAGE` | CH0-CH9 enabled (`pl_ps_irq0` to `pl_ps_irq9`) | Design |

### axi_noc_0

| Parameter | Value |
|---|---|
| `NUM_SI` | 9 |
| `NUM_MI` | 0 |
| `NUM_CLKS` | 7 |
| `NUM_MC` | 1 |
| `NUM_MCP` | 4 |
| `MC_CHAN_REGION1` | `DDR_LOW1` |
| `MC_CHANNEL_INTERLEAVING` | true |
| `MC2_FLIPPED_PINOUT` | true |
| `MC_LP4_OVERWRITE_IO_PROP` | true |
| `MC_LP4_PIN_EFFICIENT` | true |
| `MC_SYSTEM_CLOCK` | Differential |
| `CH0_LPDDR4_0_BOARD_INTERFACE` | `ch0_lpddr4_trip1` |
| `CH1_LPDDR4_0_BOARD_INTERFACE` | `ch1_lpddr4_trip1` |
| `sys_clk0_BOARD_INTERFACE` | `lpddr4_clk1` |

LPDDR4 memory controller. The three board interfaces in the preceding table set these
values; don't set them by hand. Read them back to check that the board interface applied.

| Parameter | Value |
|---|---|
| `MC_BOARD_INTRF_EN` | true |
| `MC_MEMORY_DEVICETYPE` | Components |
| `MC_MEMORY_SPEEDGRADE` | LPDDR4-3733 |
| `MC_MEMORY_DEVICE_DENSITY` | 16Gb |
| `MC_MEMORY_DENSITY` | 2GB |
| `MC_COMPONENT_WIDTH`, `MC_MEM_DEVICE_WIDTH` | x32, x32 |
| `MC_DATAWIDTH`, `MC_DQ_WIDTH`, `MC_DQS_WIDTH`, `MC_DM_WIDTH` | 32, 32, 4, 4 |
| `MC_NO_CHANNELS` | Dual |
| `MC_RANK`, `MC_SLOT`, `MC_STACKHEIGHT` | 1, Single, 1 |
| `MC_ROWADDRESSWIDTH`, `MC_COLUMNADDRESSWIDTH`, `MC_BA_WIDTH`, `MC_BG_WIDTH` | 16, 10, 3, 0 |
| `MC_INPUT_FREQUENCY0` | 200.000 (MHz, from `lpddr4_clk1`) |
| `MC_FREQ_SEL` | `MEMORY_CLK_FROM_SYS_CLK` |
| `MC_MEMORY_TIMEPERIOD0` | 541 (ps) |
| `MC_ECC`, `MC_PARITY`, `MC_CLAMSHELL` | false, false, false |
| `MC_CHAN_REGION0`, `MC_CHAN_REGION1` | `DDR_LOW0`, `DDR_LOW1` |
| `MC_CH_INTERLEAVING_SIZE` | `64_Bytes` |
| `MC_PRE_DEF_ADDR_MAP_SEL` | `ROW_BANK_COLUMN` |
| `MC_USER_DEFINED_ADDRESS_MAP` | `16RA-3BA-10CA` |

Slave interfaces. Every connection uses `read_avg_burst 4` and `write_avg_burst 4`.

| Pin | Source | `CATEGORY` | `CONNECTIONS` | `REGION` |
|---|---|---|---|---|
| `S00_AXI` | `versal_cips_0/FPD_CCI_NOC_0` | `ps_cci` | `MC_3`, read/write 100/100 MB/s, `initial_boot true` | 0 |
| `S01_AXI` | `versal_cips_0/FPD_CCI_NOC_1` | `ps_cci` | `MC_2`, 100/100 MB/s, `initial_boot true` | 0 |
| `S02_AXI` | `versal_cips_0/FPD_CCI_NOC_2` | `ps_cci` | `MC_0`, 100/100 MB/s, `initial_boot true` | 0 |
| `S03_AXI` | `versal_cips_0/FPD_CCI_NOC_3` | `ps_cci` | `MC_1`, 100/100 MB/s, `initial_boot true` | 0 |
| `S04_AXI` | `versal_cips_0/LPD_AXI_NOC_0` | `ps_rpu` | `MC_3`, 100/100 MB/s, `initial_boot true` | 0 |
| `S05_AXI` | `versal_cips_0/PMC_NOC_AXI_0` | `ps_pmc` | `MC_2`, 100/100 MB/s, `initial_boot true` | 0 |
| `S06_AXI` | `axi_dma_0/M_AXI_SG` | `pl` | `MC_0`, 500/500 MB/s | — |
| `S07_AXI` | `axi_dma_0/M_AXI_MM2S` | `pl` | `MC_0`, 500/500 MB/s | — |
| `S08_AXI` | `axi_dma_0/M_AXI_S2MM` | `pl` | `MC_0`, 500/500 MB/s | — |

```tcl
set_property -dict [list CONFIG.REGION {0} \
  CONFIG.CONNECTIONS {MC_3 {read_bw {100} write_bw {100} read_avg_burst {4} write_avg_burst {4} initial_boot {true}}} \
  CONFIG.CATEGORY {ps_cci}] [get_bd_intf_pins axi_noc_0/S00_AXI]
```

Clock association (`CONFIG.ASSOCIATED_BUSIF` on each clock pin):

| Pin | `ASSOCIATED_BUSIF` | Driven by |
|---|---|---|
| `aclk0` | `S00_AXI` | `versal_cips_0/fpd_cci_noc_axi0_clk` |
| `aclk1` | `S01_AXI` | `versal_cips_0/fpd_cci_noc_axi1_clk` |
| `aclk2` | `S02_AXI` | `versal_cips_0/fpd_cci_noc_axi2_clk` |
| `aclk3` | `S03_AXI` | `versal_cips_0/fpd_cci_noc_axi3_clk` |
| `aclk4` | `S04_AXI` | `versal_cips_0/lpd_axi_noc_clk` |
| `aclk5` | `S05_AXI` | `versal_cips_0/pmc_axi_noc_axi0_clk` |
| `aclk6` | `S06_AXI:S07_AXI:S08_AXI` | `versal_cips_0/pl0_ref_clk` |

### clk_wizard_0

| Parameter | Value |
|---|---|
| `CLKOUT_PORT` | `clk_out_125,clk_out_333,clk_out3,clk_out4,clk_out5,clk_out6,clk_out7` |
| `CLKOUT_REQUESTED_OUT_FREQUENCY` | `125,333.33333,100.000,100.000,100.000,100.000,100.000` |
| `CLKOUT_USED` | `true,true,false,false,false,false,false` |
| `PRIM_SOURCE` | `Global_buffer` |
| `RESET_TYPE` | `ACTIVE_LOW` |
| `USE_RESET` | true |
| `ENABLE_CLOCK_MONITOR`, `OVERRIDE_PRIMITIVE`, `USE_DYN_RECONFIG`, `USE_PHASE_ALIGNMENT`, `USE_SPREAD_SPECTRUM` | false |
| `PRIM_IN_FREQ` | 100.000 (propagated from `pl0_ref_clk`) |
| `PRIMITIVE_TYPE` | MMCM |
| `USE_LOCKED` | false |

### smc_ctrl

| Parameter | Value |
|---|---|
| `NUM_SI` | 1 |
| `NUM_MI` | 2 |

### axi_ethernet_0

Set `PHY_TYPE` and `SupportLevel`. All other parameters keep their defaults, which are
listed here.

| Parameter | Value |
|---|---|
| `PHY_TYPE` | RGMII (set) |
| `SupportLevel` | 1, shared logic in the core (set) |
| `speed_1_2p5` | 1G |
| `processor_mode` | true |
| `Include_IO` | true |
| `TXMEM`, `RXMEM` | 4k, 4k |
| `TXCSUM`, `RXCSUM` | None, None |
| `Frame_Filter`, `Number_of_Table_Entries` | true, 4 |
| `Statistics_Counters`, `Statistics_Width` | true, 64bit |
| `ENABLE_AVB`, `Enable_Pfc`, `ENABLE_LVDS` | false |
| All `*VLAN*` options, `MCAST_EXTEND` | false |
| `axiliteclkrate`, `axisclkrate` | 100.0 |
| `gtrefclkrate` | 125 |

The core parameter `PHYADDR` (1) is the address of the core's internal PCS/PMA block, not
of the board PHY. The board PHY is at MDIO address 2, which the Linux device tree sets.

### axi_dma_0

Set `c_addr_width`. The other values follow from the defaults and from the Ethernet stream
connections.

| Parameter | Value |
|---|---|
| `c_addr_width` | 64 (set) |
| `c_include_sg` | 1 |
| `c_sg_include_stscntrl_strm` | 1 |
| `c_sg_length_width` | 14 |
| `c_include_mm2s`, `c_include_s2mm` | 1, 1 |
| `c_m_axi_mm2s_data_width`, `c_m_axis_mm2s_tdata_width` | 32, 32 |
| `c_m_axi_s2mm_data_width`, `c_s_axis_s2mm_tdata_width` | 32, 32 (propagated) |
| `c_mm2s_burst_size`, `c_s2mm_burst_size` | 16, 16 |
| `c_include_mm2s_dre`, `c_include_s2mm_dre` | 0, 0 |
| `c_micro_dma`, `c_enable_multi_channel` | 0, 0 |

### proc_sys_reset_pl_ref_clk

All parameters keep their defaults. `dcm_locked`, `aux_reset_in`, and `mb_debug_sys_rst`
are unconnected.

## Connections

### Interface connections

| From | To |
|---|---|
| `versal_cips_0/M_AXI_FPD` | `smc_ctrl/S00_AXI` |
| `smc_ctrl/M00_AXI` | `axi_dma_0/S_AXI_LITE` |
| `smc_ctrl/M01_AXI` | `axi_ethernet_0/s_axi` |
| `versal_cips_0/FPD_CCI_NOC_0` | `axi_noc_0/S00_AXI` |
| `versal_cips_0/FPD_CCI_NOC_1` | `axi_noc_0/S01_AXI` |
| `versal_cips_0/FPD_CCI_NOC_2` | `axi_noc_0/S02_AXI` |
| `versal_cips_0/FPD_CCI_NOC_3` | `axi_noc_0/S03_AXI` |
| `versal_cips_0/LPD_AXI_NOC_0` | `axi_noc_0/S04_AXI` |
| `versal_cips_0/PMC_NOC_AXI_0` | `axi_noc_0/S05_AXI` |
| `axi_dma_0/M_AXI_SG` | `axi_noc_0/S06_AXI` |
| `axi_dma_0/M_AXI_MM2S` | `axi_noc_0/S07_AXI` |
| `axi_dma_0/M_AXI_S2MM` | `axi_noc_0/S08_AXI` |
| `axi_dma_0/M_AXIS_MM2S` | `axi_ethernet_0/s_axis_txd` |
| `axi_dma_0/M_AXIS_CNTRL` | `axi_ethernet_0/s_axis_txc` |
| `axi_ethernet_0/m_axis_rxd` | `axi_dma_0/S_AXIS_S2MM` |
| `axi_ethernet_0/m_axis_rxs` | `axi_dma_0/S_AXIS_STS` |
| `axi_ethernet_0/rgmii` | port `phy0_rgmii` |
| `axi_ethernet_0/mdio` | port `phy0_mdio` |
| `axi_noc_0/CH0_LPDDR4_0` | port `ch0_lpddr4_trip1` |
| `axi_noc_0/CH1_LPDDR4_0` | port `ch1_lpddr4_trip1` |
| port `lpddr4_clk1` | `axi_noc_0/sys_clk0` |

The design has 21 interface nets.

### Clock nets

| Source | Loads |
|---|---|
| `versal_cips_0/pl0_ref_clk` (100 MHz) | `clk_wizard_0/clk_in1`, `smc_ctrl/aclk`, `proc_sys_reset_pl_ref_clk/slowest_sync_clk`, `axi_dma_0/s_axi_lite_aclk`, `axi_dma_0/m_axi_sg_aclk`, `axi_dma_0/m_axi_mm2s_aclk`, `axi_dma_0/m_axi_s2mm_aclk`, `axi_ethernet_0/s_axi_lite_clk`, `axi_ethernet_0/axis_clk`, `versal_cips_0/m_axi_fpd_aclk`, `axi_noc_0/aclk6` |
| `clk_wizard_0/clk_out_125` (125 MHz) | `axi_ethernet_0/gtx_clk` |
| `clk_wizard_0/clk_out_333` (333.333 MHz) | `axi_ethernet_0/ref_clk` |
| `versal_cips_0/fpd_cci_noc_axi0_clk` to `axi3_clk`, `lpd_axi_noc_clk`, `pmc_axi_noc_axi0_clk` | `axi_noc_0/aclk0` to `aclk5`, as in the clock-association table |

### Reset nets

| Source | Loads |
|---|---|
| `versal_cips_0/pl0_resetn` | `clk_wizard_0/resetn`, `proc_sys_reset_pl_ref_clk/ext_reset_in` |
| `proc_sys_reset_pl_ref_clk/interconnect_aresetn` | `smc_ctrl/aresetn` |
| `proc_sys_reset_pl_ref_clk/peripheral_aresetn` | `axi_dma_0/axi_resetn`, `axi_ethernet_0/s_axi_lite_resetn` |
| `axi_dma_0/mm2s_prmry_reset_out_n` | `axi_ethernet_0/axi_txd_arstn` |
| `axi_dma_0/mm2s_cntrl_reset_out_n` | `axi_ethernet_0/axi_txc_arstn` |
| `axi_dma_0/s2mm_prmry_reset_out_n` | `axi_ethernet_0/axi_rxd_arstn` |
| `axi_dma_0/s2mm_sts_reset_out_n` | `axi_ethernet_0/axi_rxs_arstn` |
| `axi_ethernet_0/phy_rst_n` | port `phy0_rst_n` |

### Interrupt nets

| Source | `versal_cips_0` pin |
|---|---|
| `axi_dma_0/mm2s_introut` | `pl_ps_irq0` |
| `axi_dma_0/s2mm_introut` | `pl_ps_irq1` |
| `axi_ethernet_0/mac_irq` | `pl_ps_irq2` |
| `axi_ethernet_0/interrupt` | `pl_ps_irq3` |

### Unconnected pins

The following pins stay unconnected:

- `versal_cips_0/pl_ps_irq4` to `pl_ps_irq9`
- `versal_cips_0/gem0_tsu_timer_cnt`
- `axi_ethernet_0/idelay_cnt_val`, `odelay_cnt_val`, `idelay_load`, and `odelay_load`
- `proc_sys_reset_pl_ref_clk/dcm_locked`, `aux_reset_in`, and `mb_debug_sys_rst`
- The `proc_sys_reset_pl_ref_clk` outputs that [Reset nets](#reset-nets) doesn't list

## Address map

Each segment is assigned with `assign_bd_address -force` at the offset in the table.

| Address space | Segment | Offset | Range |
|---|---|---|---|
| `versal_cips_0/M_AXI_FPD` | `axi_ethernet_0/s_axi/Reg0` | `0xA4000000` | 256 KB (`0x00040000`) |
| `versal_cips_0/M_AXI_FPD` | `axi_dma_0/S_AXI_LITE/Reg` | `0xA4040000` | 64 KB (`0x00010000`) |
| `versal_cips_0/FPD_CCI_NOC_0` | `axi_noc_0/S00_AXI/C3_DDR_LOW0`, `C3_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `versal_cips_0/FPD_CCI_NOC_1` | `axi_noc_0/S01_AXI/C2_DDR_LOW0`, `C2_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `versal_cips_0/FPD_CCI_NOC_2` | `axi_noc_0/S02_AXI/C0_DDR_LOW0`, `C0_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `versal_cips_0/FPD_CCI_NOC_3` | `axi_noc_0/S03_AXI/C1_DDR_LOW0`, `C1_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `versal_cips_0/LPD_AXI_NOC_0` | `axi_noc_0/S04_AXI/C3_DDR_LOW0`, `C3_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `versal_cips_0/PMC_NOC_AXI_0` | `axi_noc_0/S05_AXI/C2_DDR_LOW0`, `C2_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `axi_dma_0/Data_SG` | `axi_noc_0/S06_AXI/C0_DDR_LOW0`, `C0_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `axi_dma_0/Data_MM2S` | `axi_noc_0/S07_AXI/C0_DDR_LOW0`, `C0_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |
| `axi_dma_0/Data_S2MM` | `axi_noc_0/S08_AXI/C0_DDR_LOW0`, `C0_DDR_LOW1` | `0x0`, `0x800000000` | 2 GB each |

The map has 20 segments: 18 DDR segments and 2 register segments.

```tcl
assign_bd_address -offset 0xA4000000 -range 0x00040000 \
  -target_address_space [get_bd_addr_spaces versal_cips_0/M_AXI_FPD] \
  [get_bd_addr_segs axi_ethernet_0/s_axi/Reg0] -force
```

## Constraints

The constraints file is [`constraints/pl_eth_vek280.xdc`](constraints/pl_eth_vek280.xdc).
It sets the pins of PHY0 only. All pins are `LVCMOS18`. Outputs and the MDIO pin also get
`SLEW SLOW` and `DRIVE 4`. The file has no clock or I/O delay constraints, because the
Ethernet IP supplies its own RGMII timing constraints.

| Port | Pin | Direction |
|---|---|---|
| `phy0_rgmii_txc` | H30 | Output |
| `phy0_rgmii_tx_ctl` | G30 | Output |
| `phy0_rgmii_td[0]` to `[3]` | J29, K29, H28, J28 | Output |
| `phy0_rgmii_rxc` | E29 | Input |
| `phy0_rgmii_rx_ctl` | D29 | Input |
| `phy0_rgmii_rd[0]` to `[3]` | F29, G29, F28, G28 | Input |
| `phy0_mdio_mdc` | B28 | Output |
| `phy0_mdio_mdio_io` | A28 | Bidirectional |
| `phy0_rst_n[0]` | B31 | Output |

The full text of the file:

```text
#PL ETH PHY0
set_property PACKAGE_PIN G30 [get_ports phy0_rgmii_tx_ctl]
set_property IOSTANDARD LVCMOS18 [get_ports phy0_rgmii_tx_ctl]
set_property SLEW SLOW [get_ports phy0_rgmii_tx_ctl]
set_property DRIVE 4 [get_ports phy0_rgmii_tx_ctl]

set_property PACKAGE_PIN H30 [get_ports phy0_rgmii_txc]
set_property IOSTANDARD LVCMOS18 [get_ports phy0_rgmii_txc]
set_property SLEW SLOW [get_ports phy0_rgmii_txc]
set_property DRIVE 4 [get_ports phy0_rgmii_txc]

set_property PACKAGE_PIN J29 [get_ports {phy0_rgmii_td[0]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_td[0]}]
set_property SLEW SLOW [get_ports {phy0_rgmii_td[0]}]
set_property DRIVE 4 [get_ports {phy0_rgmii_td[0]}]

set_property PACKAGE_PIN K29 [get_ports {phy0_rgmii_td[1]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_td[1]}]
set_property SLEW SLOW [get_ports {phy0_rgmii_td[1]}]
set_property DRIVE 4 [get_ports {phy0_rgmii_td[1]}]

set_property PACKAGE_PIN H28 [get_ports {phy0_rgmii_td[2]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_td[2]}]
set_property SLEW SLOW [get_ports {phy0_rgmii_td[2]}]
set_property DRIVE 4 [get_ports {phy0_rgmii_td[2]}]

set_property PACKAGE_PIN J28 [get_ports {phy0_rgmii_td[3]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_td[3]}]
set_property SLEW SLOW [get_ports {phy0_rgmii_td[3]}]
set_property DRIVE 4 [get_ports {phy0_rgmii_td[3]}]

set_property PACKAGE_PIN D29 [get_ports phy0_rgmii_rx_ctl]
set_property IOSTANDARD LVCMOS18 [get_ports phy0_rgmii_rx_ctl]

set_property PACKAGE_PIN E29 [get_ports phy0_rgmii_rxc]
set_property IOSTANDARD LVCMOS18 [get_ports phy0_rgmii_rxc]


set_property PACKAGE_PIN F29 [get_ports {phy0_rgmii_rd[0]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_rd[0]}]

set_property PACKAGE_PIN G29 [get_ports {phy0_rgmii_rd[1]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_rd[1]}]

set_property PACKAGE_PIN F28 [get_ports {phy0_rgmii_rd[2]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_rd[2]}]

set_property PACKAGE_PIN G28 [get_ports {phy0_rgmii_rd[3]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rgmii_rd[3]}]

## MDIO constraints
## PL ETH PHY0
set_property PACKAGE_PIN A28 [get_ports phy0_mdio_mdio_io]
set_property IOSTANDARD LVCMOS18 [get_ports phy0_mdio_mdio_io]
set_property SLEW SLOW [get_ports phy0_mdio_mdio_io]
set_property DRIVE 4 [get_ports phy0_mdio_mdio_io]

set_property PACKAGE_PIN B28 [get_ports phy0_mdio_mdc]
set_property IOSTANDARD LVCMOS18 [get_ports phy0_mdio_mdc]
set_property SLEW SLOW [get_ports phy0_mdio_mdc]
set_property DRIVE 4 [get_ports phy0_mdio_mdc]

set_property PACKAGE_PIN B31 [get_ports {phy0_rst_n[0]}]
set_property IOSTANDARD LVCMOS18 [get_ports {phy0_rst_n[0]}]
set_property SLEW SLOW [get_ports {phy0_rst_n[0]}]
set_property DRIVE 4 [get_ports {phy0_rst_n[0]}]
```
