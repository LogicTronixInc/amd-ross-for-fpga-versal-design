# Vivado stage

This folder has the spec for the Vivado stage of the PL 1G RGMII Ethernet project on the
VEK280 board. An AI agent builds the Vivado project from this spec, generates the device
image (PDI), and exports the hardware platform (XSA) that the PetaLinux stage uses.

## Folder contents

| File | Content |
|---|---|
| [`spec.md`](spec.md) | Technical spec: board and part, project settings, synthesis settings, block diagram, IP list, external ports, IP settings, connections, address map, and constraints |
| [`constraints/pl_eth_vek280.xdc`](constraints/pl_eth_vek280.xdc) | Pin constraints for PHY0, an ADIN1300 at MDIO address 2 |

The spec doesn't pin IP or board-part versions. The agent uses the versions that the Vivado
release provides.

## Hardware design

The block design connects the board's PL Ethernet PHY to the Versal processing system
through the AXI 1G/2.5G Ethernet Subsystem in RGMII mode and an AXI DMA. It has seven IP
instances:

| Instance | IP | Purpose |
|---|---|---|
| `versal_cips_0` | Control, Interfaces and Processing System (CIPS) | Processing system, 100 MHz PL clock and reset, interrupts |
| `axi_noc_0` | AXI NoC | NoC and one LPDDR4 memory controller |
| `clk_wizard_0` | Clocking Wizard | 125 MHz and 333.333 MHz Ethernet clocks |
| `smc_ctrl` | SmartConnect | AXI4-Lite control path from the PS |
| `axi_ethernet_0` | AXI 1G/2.5G Ethernet Subsystem | 1G Ethernet MAC with RGMII to the board PHY |
| `axi_dma_0` | AXI DMA | Scatter-gather DMA for Ethernet frames |
| `proc_sys_reset_pl_ref_clk` | Processor System Reset | Resets in the 100 MHz domain |

The PS reaches the register blocks at the following addresses:

| Block | Address | Size |
|---|---|---|
| `axi_ethernet_0` | `0xA4000000` | 256 KB |
| `axi_dma_0` | `0xA4040000` | 64 KB |

The design drives four PL-to-PS interrupts: DMA MM2S on `pl_ps_irq0`, DMA S2MM on
`pl_ps_irq1`, the MAC interrupt on `pl_ps_irq2`, and the Ethernet subsystem interrupt on
`pl_ps_irq3`.

The synthesis run sets global retiming off. With the Vivado default, retiming renames the
static configuration registers of the Ethernet MAC, the false-path constraints of the IP no
longer match them, and the design fails setup timing between `clk_pl_0` and the Ethernet
clocks. For details, see the *Synthesis settings* section of `spec.md`.

## Build flow

The *Vivado* section of [`../project.md`](../project.md) tells the agent how to use this
spec. In summary, the agent does the following:

1. Asks you for the Vivado release, the path of its `settings64.sh` script, and the Vivado
   mode, GUI or Tcl.
2. Starts one Vivado session through the Vivado MCP server.
3. Builds the block design, synthesizes and implements it, and runs `write_device_image`.
4. Checks the result against the spec and the timing reports.
5. Exports the XSA, and reports the results to you.

## Outputs

The agent creates the project in the `vivado_<rel>` folder, where `<rel>` is the release
with `_` in place of `.`, for example `vivado_2025_2`:

| File | Content |
|---|---|
| `vivado_<rel>/pl_1g_rgmii_eth.xpr` | Vivado project |
| `vivado_<rel>/pl_1g_rgmii_eth.runs/impl_1/pl_1g_eth_wrapper.pdi` | Device image |
| `vivado_<rel>/pl_1g_eth.xsa` | Hardware platform with the device image, the input of the PetaLinux stage |

## Checks

The agent doesn't report the build as complete until every check passes. The checks read
each value back from Vivado and cover the following areas:

- Board part and device part.
- IP list and every IP setting in `spec.md`, including the CIPS `PS_PMC_CONFIG` keys.
- Interface, clock, reset, and interrupt connections, and the pins that stay unconnected.
- The 20 address segments: 18 DDR segments and 2 register segments.
- Block-design validation.
- Pin locations and I/O standards in `report_io`.
- Global retiming off, and no retimed MAC configuration registers.
- Setup and hold timing met on the routed design.
- No TIMING-6 or TIMING-7 methodology violations.
- The PDI file and a clean `write_device_image` step.

For the results of the test builds with three models, see the *Test results* section of
[`../README.md`](../README.md).
