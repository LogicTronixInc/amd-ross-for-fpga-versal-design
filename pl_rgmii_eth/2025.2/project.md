# Building a VEK280 PL Ethernet platform from technical specs

Follow this file to build the PL 1G RGMII Ethernet project for the VEK280 board.

## Goal

Build the project in two stages:

1. **Vivado:** build the Vivado project that `vivado/spec.md` describes, generate the
   device image, and export the hardware platform (XSA).
2. **PetaLinux:** build the PetaLinux SD card image that `petalinux/spec.md` describes,
   from the exported XSA.

The two spec files are the only design inputs.

## Input files

The following files are in the folder of this file:

| File | Content |
|---|---|
| `vivado/spec.md` | Vivado technical spec: board and part, IPs, IP settings, connections, address map, constraints, synthesis settings |
| `vivado/constraints/pl_eth_vek280.xdc` | Pin constraints for PHY0, referenced by `vivado/spec.md` |
| `petalinux/spec.md` | PetaLinux spec: inputs, project settings, build steps, device tree, outputs, pass conditions |

Use only these files. Don't read other specs, reference projects, earlier runs, or other
workspaces.

You don't need a board or cables. The task ends at the SD card image.

## Vivado

In this stage, discover the IP versions that the Vivado release provides, configure each
IP, make every connection, assign every address, add the constraints, set the synthesis
options, close timing, and export the XSA. Use the Vivado MCP server to run Vivado, and
search the AMD Knowledge Base with the `vivado_doc_search` tool to look up commands, IP
parameters, and error messages.

### Vivado prerequisites

- Vivado with a license that covers the `xcve2802-vsvh1760-2MP-e-S` device and with the
  VEK280 board files installed.
- The Vivado MCP server, and access to the AMD Knowledge Base through the
  `vivado_doc_search` tool.

### Vivado instructions

1. Before you start, ask the user for the following items, and wait for the answers:

   - The Vivado release to use, for example `2025.2`.
   - The full path of the Vivado `settings64.sh` script for that release, for example
     `/tools/Xilinx/2025.2/Vivado/settings64.sh`.
   - The Vivado mode: GUI mode or Tcl mode. In GUI mode, the user can watch the build in
     the Vivado GUI. In Tcl mode, Vivado runs without a GUI or a display.

2. Use that script to set up the Vivado environment.
3. Start Vivado through the Vivado MCP server in the mode that the user chose. Call
   `vivado_start` with `session_type=ipi` and the working directory set to the folder of
   this file, and set `gui_mode` as follows:

   - **GUI mode:** set `gui_mode=true`. The GUI opens on the user's desktop when one is
     available, and on a VNC display otherwise. If the response includes a
     `vnc_connection_string`, give it to the user.
   - **Tcl mode:** set `gui_mode=false`, or leave it out. Don't open the GUI later in the
     build.

4. Run every Vivado command of the build in that session with `vivado_execute`. Don't
   start a second Vivado session, and don't run Vivado in batch mode with
   `vivado -mode batch`. Tcl mode means a Vivado MCP session without a GUI, not batch
   mode.
5. Check that `version -short` in Vivado reports the release that the user named. If it
   doesn't, stop and tell the user.
6. Read `vivado/spec.md` completely.
7. Build the Vivado project that `vivado/spec.md` describes, for the VEK280 board, with
   that release. Create the project in the folder `vivado_<rel>`, next to this file, where
   `<rel>` is the release with `_` in place of `.`. Use the IP versions and the board-part
   version that this release provides.
8. Apply every IP setting, connection, address, constraint, and synthesis setting that the
   spec lists, and leave all other settings at their defaults. If a setting is unclear,
   look it up as [Documentation search](#documentation-search) describes.
9. Set `GLOBAL_RETIMING off` before you launch synthesis. With the Vivado default,
   `GLOBAL_RETIMING auto`, the design fails setup timing between `clk_pl_0` and the
   Ethernet clocks, and a different implementation strategy doesn't fix it.
   `vivado/spec.md` explains why.
10. Validate the block design, generate the wrapper and output products, then run
    synthesis and implementation through `write_device_image`.
11. Make sure that the design meets setup and hold timing. If it doesn't, report the
    failing paths and stop. Don't change the design or the constraints to make timing
    pass.
12. Run every check in [Verify the Vivado build](#verify-the-vivado-build).
13. In the Vivado session, export the hardware platform with the device image:

    ```tcl
    write_hw_platform -fixed -include_bit -force -file vivado_<rel>/pl_1g_eth.xsa
    ```

14. Save the project and send the report that [Vivado report](#vivado-report) describes.
    Leave the Vivado session open.

### Verify the Vivado build

Don't report the build as complete until every check passes. Read each value back from
Vivado; don't rely on the commands that you ran.

| Area | Check |
|---|---|
| Board and part | `get_property PART [current_project]` and `get_property BOARD_PART [current_project]` match the spec |
| IP list | The block design has the seven instances with the IPs that the spec lists, and no others |
| IP settings | Each `CONFIG.*` value in the IP settings tables reads back as the spec lists it, including the CIPS `PS_PMC_CONFIG` keys |
| Connections | Each interface, clock, reset, and interrupt net connects the pins that the spec lists. The design has 21 interface nets. The unconnected pins stay unconnected |
| Address map | `get_bd_addr_segs` shows 20 assigned segments, the 18 DDR segments and the 2 register segments, at the listed offsets and ranges |
| Block design | `validate_bd_design` reports no errors |
| Constraints | `vivado/constraints/pl_eth_vek280.xdc` is in `constrs_1`, and `report_io` on the routed design shows the pins and I/O standards that the spec lists |
| Synthesis setting | `get_property STEPS.SYNTH_DESIGN.ARGS.GLOBAL_RETIMING [get_runs synth_1]` returns `off` |
| Retimed registers | In the synthesized design, `get_cells -quiet -hier -filter {NAME =~ *managen/conf/*fret*}` returns no cells |
| Timing | `report_timing_summary` on the routed design reports WNS >= 0, TNS = 0, and WHS >= 0, with the text "All user specified timing constraints are met" |
| Methodology | `report_methodology` on the routed design reports no TIMING-6 or TIMING-7 violations |
| Device image | `vivado_<rel>/pl_1g_rgmii_eth.runs/impl_1/pl_1g_eth_wrapper.pdi` exists, and `impl_1/runme.log` shows that `write_device_image` completed with no errors |

### Vivado report

When you finish the Vivado stage, report the following items to the user:

- The Vivado release, the Vivado mode (GUI or Tcl), the board-part version, and the
  version of each IP.
- Each setting from the spec that you couldn't apply as written, and why.
- The result of each check in [Verify the Vivado build](#verify-the-vivado-build), with
  the evidence.
- The setup and hold timing summary of the routed design.
- The path of the project, the PDI file, and the XSA file.

## PetaLinux

In this stage, build the PetaLinux SD card image from the XSA that the Vivado stage
exports. Start this stage only after every check in
[Verify the Vivado build](#verify-the-vivado-build) passes and the XSA exists.

### PetaLinux prerequisites

- PetaLinux for the same release as Vivado, on a Linux host that the release supports.
- The VEK280 PetaLinux BSP for that release.

### PetaLinux instructions

1. Tell the user the path of the XSA file, and ask whether to use it to build the
   PetaLinux SD card image (`petalinux-sdimage.wic`) as `petalinux/spec.md` describes.
   Wait for the answer. If the user says no, stop here.
2. Read `petalinux/spec.md` completely.
3. Ask the user the questions that `petalinux/spec.md` lists, and wait for the answers.
   For the XSA path, use the XSA from the Vivado stage instead of asking.
4. Run the PetaLinux build steps in a shell, not through the Vivado MCP server, in the
   order that `petalinux/spec.md` gives. `petalinux-build` can run for a long time: run it
   so that your command timeout doesn't stop it, and read its output when it ends.
5. If a step fails, report the error and stop. Don't change the device tree, the root file
   system packages, or the BSP to make the build pass. If a command or an option is
   unclear, look it up in UG1144, as [PetaLinux documentation](#petalinux-documentation)
   describes.
6. Run every check in [Verify the PetaLinux build](#verify-the-petalinux-build).
7. Send the report that [PetaLinux report](#petalinux-report) describes.

### Verify the PetaLinux build

Run every check in the *Pass conditions* section of `petalinux/spec.md`. Don't report the
build as complete until every check passes. Read each result from the files and the
command output; don't rely on the commands that you ran.

### PetaLinux report

When you finish the PetaLinux stage, report the following items to the user:

- The PetaLinux release and the BSP file.
- Each step from `petalinux/spec.md` that you couldn't run as written, and why.
- The result of each pass condition, with the evidence.
- The path of the XSA file, the PetaLinux project, `BOOT.BIN`, and
  `petalinux-sdimage.wic`.

## Reference

### IP product guides

The following product guides document the IPs in this design. Use them for parameter
names, legal values, ports, and clocking and reset requirements.

| IP | Product guide |
|---|---|
| Control, Interface and Processing System (CIPS) | PG352: *Control Interfaces and Processing System LogiCORE IP Product Guide* |
| AXI NoC | PG313: *Versal Adaptive SoC Programmable Network on Chip and Integrated Memory Controller LogiCORE IP Product Guide* |
| Clocking Wizard | PG321: *Clocking Wizard for Versal Adaptive SoCs LogiCORE IP Product Guide* |
| SmartConnect | PG247: *SmartConnect LogiCORE IP Product Guide* |
| AXI 1G/2.5G Ethernet Subsystem | PG138: *AXI 1G/2.5G Ethernet Subsystem Product Guide* |
| Tri-Mode Ethernet MAC, inside the AXI 1G/2.5G Ethernet Subsystem | PG051: *Tri-Mode Ethernet MAC LogiCORE IP Product Guide* |
| AXI DMA | PG021: *AXI DMA LogiCORE IP Product Guide* |
| Processor System Reset | PG164: *Processor System Reset Module Product Guide* |

### PetaLinux documentation

For PetaLinux commands and options, use UG1144: *PetaLinux Tools Documentation Reference
Guide*, for the PetaLinux release that you use.

### Documentation search

When anything is unclear, search the AMD Knowledge Base before you act. The AMD Knowledge
Base is the AMD-hosted documentation search, and you query it with the `vivado_doc_search`
tool. Search it in these cases:

- A parameter name, legal value, or port in `vivado/spec.md` that you can't find on the
  IP, or that Vivado rejects.
- A Tcl command or option that you haven't used before.
- An error or critical warning from Vivado.
- Two sources that disagree, such as `vivado/spec.md` and the IP's default values.

Search by product guide number and topic, for example `PG138 RGMII shared logic`. For an
exact parameter or Tcl command name, use a low `alpha`, such as 0.3 to 0.5. Don't guess a
parameter name or value.

Two MCP servers provide the `vivado_doc_search` tool:

| MCP server | How to connect |
|---|---|
| `vivado-doc-server` | Remote server at `https://vivado.amd.com/mcp/doc-search` |
| Vivado MCP server | Built in; connects to the AMD Knowledge Base automatically |

Use `vivado-doc-server` when your client has it.
