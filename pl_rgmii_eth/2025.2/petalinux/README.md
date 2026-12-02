# PetaLinux stage

This folder has the spec for the PetaLinux stage of the PL 1G RGMII Ethernet project on the
VEK280 board. An AI agent builds a bootable SD card image from the XSA that the Vivado stage
exports. In the running Linux system, the AXI 1G/2.5G Ethernet Subsystem is a network
interface that drives the board's PL Ethernet PHY.

## Folder contents

| File | Content |
|---|---|
| [`spec.md`](spec.md) | PetaLinux spec: inputs, questions for the user, host requirements, project settings, build steps, device tree, outputs, and pass conditions |

## Inputs

| Input | Description |
|---|---|
| XSA | `pl_1g_eth.xsa`, the fixed hardware platform with the device image, from the Vivado stage |
| VEK280 BSP | The AMD PetaLinux BSP for the VEK280 board, for the same release as Vivado and PetaLinux, for example `xilinx-vek280-v2025.2-11160223.bsp` |

The BSP isn't in this repository. Download it from AMD for your PetaLinux release.

## Prerequisites

- PetaLinux for the same release as Vivado, on a Linux host that the release supports.
- Vivado for the same release, for the `sdtgen` tool.
- The VEK280 BSP file for that release.

## Build flow

The *PetaLinux* section of [`../project.md`](../project.md) tells the agent how to use this
spec. After it exports the XSA, the agent asks you whether to build the SD card image from
it. If you agree, the agent does the following:

1. Asks you for the PetaLinux release, the paths of the PetaLinux `settings.sh` and Vivado
   `settings64.sh` scripts, and the path of the BSP file.
2. Generates the system device tree (SDT) from the XSA with `sdtgen`.
3. Creates the PetaLinux project from the BSP, and imports the SDT as the hardware
   description.
4. Adds `packagegroup-networking-stack` to the root file system.
5. Replaces `system-user.dtsi` with the device tree overlay from `spec.md`.
6. Runs `petalinux-build`, then packages `BOOT.BIN` and the SD card image.
7. Checks the result against the pass conditions in `spec.md`, and reports the results to
   you.

## Device tree

The SDT that `sdtgen` generates sets `phy-mode = "rgmii"` on the Ethernet node and has no
board PHY. The overlay in `spec.md` makes the following changes:

- Sets `phy-mode = "rgmii-id"`. The ADIN1300 driver applies the RGMII internal delays only
  in the `rgmii-id`, `rgmii-rxid`, and `rgmii-txid` modes. With plain `rgmii`, the link
  comes up and transmit works, but the MAC drops the received frames.
- Adds the board PHY at MDIO address 2, with 2000 ps receive and transmit delays.
- Keeps the reserved-memory and `zocl` nodes from the VEK280 BSP.

## Outputs

The agent builds the project in the `petalinux_<rel>` folder, for example
`petalinux_2025_2`. The build writes these files to
`petalinux_<rel>/petalinux_sdt/images/linux`:

| File | Content |
|---|---|
| `BOOT.BIN` | Boot image: PDI, PLM, PSM firmware, device tree, and U-Boot |
| `boot.scr` | U-Boot boot script |
| `image.ub` | FIT image with the Linux kernel |
| `system.dtb` | Device tree |
| `rootfs.ext4` | Root file system |
| `petalinux-sdimage.wic` | SD card image with the boot and root partitions |

To boot the board, write `petalinux-sdimage.wic` to an SD card.

## Status

The spec follows a PetaLinux 2025.2 build that boots on the VEK280 board and passes
traffic on the PL Ethernet port. An agent build from this spec hasn't been tested yet.
