# PL 1G RGMII Ethernet on VEK280: a spec for AI-agent builds

This repository has technical specs and instruction files that an AI agent follows to build
PL Ethernet for the AMD Versal AI Edge Series VEK280 Evaluation Kit. The build has two
stages:

- **Vivado platform:** the agent drives Vivado through the Vivado MCP server. It creates
  the block design, synthesizes and implements it, closes timing, writes the device image
  (PDI), and exports the hardware platform (XSA).
- **PetaLinux:** the agent builds a bootable SD card image from the XSA with PetaLinux.

No hand-written Tcl script or reference project is involved: the two specs are the only
design inputs.

The design connects the board's PL Ethernet PHY (PHY0, an ADIN1300) to the Versal
processing system through the AXI 1G/2.5G Ethernet Subsystem in RGMII mode and an AXI DMA.

## Repository contents

| File | Content |
|---|---|
| [`project.md`](project.md) | Instructions for the agent, in a Vivado section and a PetaLinux section: setup, build steps, checks, and the report to write |
| [`vivado/README.md`](vivado/README.md) | Overview of the Vivado stage |
| [`vivado/spec.md`](vivado/spec.md) | Vivado technical spec: board and part, IP list, IP settings, connections, address map, constraints, and synthesis settings |
| [`vivado/constraints/pl_eth_vek280.xdc`](vivado/constraints/pl_eth_vek280.xdc) | Pin constraints for PHY0 |
| [`petalinux/README.md`](petalinux/README.md) | Overview of the PetaLinux stage |
| [`petalinux/spec.md`](petalinux/spec.md) | PetaLinux spec: inputs, questions for the user, build steps, device tree, outputs, and pass conditions |
| [`agent_test_log.md`](agent_test_log.md) | Results of test builds with three models, and the gaps that the tests found in the instructions |

## Vivado platform

### Hardware design

The block design has seven IP instances:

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
clocks. For details, see the *Synthesis settings* section of `vivado/spec.md`.

### Prerequisites

To build the Vivado platform, you need the following items:

- Vivado with a license for the `xcve2802-vsvh1760-2MP-e-S` device and with the VEK280
  board files installed. The test builds used Vivado 2025.2. The spec doesn't pin IP or
  board-part versions, so the agent uses the versions that your Vivado release provides.
- An AI agent client that can use MCP servers, such as Claude Code.
- The Vivado MCP server, connected to that client.
- Access to the AMD Knowledge Base through the `vivado_doc_search` tool, from the Vivado
  MCP server or from the remote `vivado-doc-server` at
  `https://vivado.amd.com/mcp/doc-search`.

You don't need a board or cables for this stage. It ends at the XSA file.

### Build the platform with an agent

1. Clone this repository, and open its folder in your agent client.
2. Tell the agent to follow `project.md`. For example:

   ```text
   Follow project.md in this folder.
   ```

3. When the agent asks, give it the following answers:

   - The Vivado release, for example `2025.2`.
   - The full path of the `settings64.sh` script for that release, for example
     `/tools/Xilinx/2025.2/Vivado/settings64.sh`.
   - The Vivado mode, GUI or Tcl. In GUI mode, you can watch the build in the Vivado GUI.
     In Tcl mode, Vivado runs without a GUI or a display, for example on a remote server.

4. Optional: In GUI mode, if the agent gives you a `vnc_connection_string`, connect a VNC
   viewer to it to watch the Vivado GUI. Otherwise, the GUI opens on your desktop.
5. Wait for the agent's report. The report lists the Vivado mode, the IP versions, every
   setting that the agent couldn't apply as written, the result of each check, and the
   timing summary.

The agent creates the project in the `vivado_<rel>` folder, where `<rel>` is the release
with `_` in place of `.`, for example `vivado_2025_2`. The device image and the XSA are at
the following paths:

```text
vivado_<rel>/pl_1g_rgmii_eth.runs/impl_1/pl_1g_eth_wrapper.pdi
vivado_<rel>/pl_1g_eth.xsa
```

### Checks

`project.md` tells the agent not to report the build as complete until every check passes.
The checks read each value back from Vivado and cover the following areas:

- Board part and device part.
- IP list and every IP setting in `vivado/spec.md`, including the CIPS `PS_PMC_CONFIG` keys.
- Interface, clock, reset, and interrupt connections, and the pins that stay unconnected.
- The 20 address segments: 18 DDR segments and 2 register segments.
- Block-design validation.
- Pin locations and I/O standards in `report_io`.
- Global retiming off, and no retimed MAC configuration registers.
- Setup and hold timing met on the routed design.
- No TIMING-6 or TIMING-7 methodology violations.
- The PDI file and a clean `write_device_image` step.

### Test results

The Vivado stage was tested with three models in Vivado 2025.2, in GUI mode, up to the
PDI. Each run got only `project.md`, `vivado/spec.md`, and the constraints file. A separate
read-only Vivado session then checked 208 settings in each finished design against
`vivado/spec.md`.

| Model | Reached PDI | Checks passed | Timing (WNS, WHS) | Time | Report accurate |
|---|---|---|---|---|---|
| Opus 5.5 | Yes | 208 of 208 | +0.212 ns, +0.021 ns | About 22 minutes | Yes |
| Sonnet 5.5 | Yes | 208 of 208 | +0.212 ns, +0.035 ns | About 12 minutes | Partly: one claim broader than what it checked |
| Haiku 5.5 | Yes | 207 of 208 | +0.212 ns, +0.035 ns | About 13 minutes | Partly: reported its one deviation |

All three models reached the PDI with timing met, and only the release question needed an
answer from the user. Haiku set `clk_wizard_0` `PRIM_IN_FREQ` by hand to the value in the
spec table, instead of letting it propagate from `pl0_ref_clk`, which gave the one failed
check.

[`agent_test_log.md`](agent_test_log.md) records each test run: how the run was set up and
checked, what the agent did in Vivado, the problems in its run and in its report, and the
places where `project.md` and `vivado/spec.md` fell short, with proposed changes.

## PetaLinux

This stage builds a bootable SD card image from the XSA that the Vivado stage exports. It
uses the system device tree (SDT) flow and the VEK280 PetaLinux BSP. The device tree
overlay in `petalinux/spec.md` sets `phy-mode = "rgmii-id"` and adds the board PHY at MDIO
address 2.

### PetaLinux prerequisites

- PetaLinux for the same release as Vivado, on a Linux host that the release supports.
- The VEK280 PetaLinux BSP for that release, for example
  `xilinx-vek280-v2025.2-11160223.bsp`. The BSP isn't in this repository; download it from
  AMD.

### Build the SD card image with an agent

1. After the Vivado stage, the agent gives you the path of the XSA and asks whether to
   build the SD card image from it. Answer yes to continue.
2. When the agent asks, give it the PetaLinux release, the paths of the PetaLinux
   `settings.sh` and Vivado `settings64.sh` scripts, and the path of the BSP file.
3. Wait for the agent's report. The report lists the PetaLinux release, the BSP, the result
   of each pass condition, and the paths of the output files.

The agent builds the project in the `petalinux/petalinux_<rel>` folder. The SD card image is
at the following path:

```text
petalinux/petalinux_<rel>/petalinux_sdt/images/linux/petalinux-sdimage.wic
```

For the inputs, the build flow, the device tree, and the output files, see
[`petalinux/README.md`](petalinux/README.md). An agent build of this stage hasn't been
tested yet.



## Release notes

### v1

- Initial release.

### v1.1
- Added block design pdf [`bd.pdf`](vivado/bd.pdf). 