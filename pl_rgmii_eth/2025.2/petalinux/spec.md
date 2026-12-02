# PL 1G RGMII Ethernet on VEK280: PetaLinux specification

This is the spec for the PetaLinux stage of the PL 1G RGMII Ethernet project on VEK280. It
builds a bootable SD card image for the hardware that [`../vivado/spec.md`](../vivado/spec.md)
describes. The image uses the system device tree (SDT) flow. In the running Linux system, the
AXI 1G/2.5G Ethernet Subsystem (`axi_ethernet_0`) is a network interface that drives the
board's PL Ethernet PHY (PHY0, an ADIN1300 at MDIO address 2).

## Inputs

| Input | Description |
|---|---|
| Hardware platform | `pl_1g_eth.xsa`, the fixed XSA that the Vivado stage exports. It must include the device image (PDI) |
| VEK280 BSP | The AMD PetaLinux BSP for the VEK280 board, for the same release as Vivado and PetaLinux, for example `xilinx-vek280-v2025.2-11160223.bsp` |
| Device tree overlay | The `system-user.dtsi` text in [Device tree](#device-tree) |

## Questions for the user

Before you start, ask the user for the following items, and wait for the answers:

- The PetaLinux release, for example `2025.2`. It must be the same release as the Vivado
  release that built the XSA.
- The full path of the PetaLinux `settings.sh` script for that release.
- The full path of the Vivado `settings64.sh` script for that release. The `sdtgen` tool
  comes with Vivado and Vitis.
- The full path of the VEK280 BSP file, for example
  `/path/to/xilinx-vek280-v2025.2-11160223.bsp`.
- The full path of the XSA file.

Don't search the disk for a BSP or an XSA, and don't download a BSP. If a file that the user
names doesn't exist, stop and tell the user.

## Host requirements

- A Linux host that the PetaLinux release supports.
- Run the PetaLinux commands as a normal user, not as root.
- Run `sdtgen` and the PetaLinux commands in two separate shells: one with the Vivado
  settings and one with the PetaLinux settings. Don't source both scripts in one shell.

## Project settings

| Setting | Value |
|---|---|
| Work folder | `petalinux_<rel>`, in the folder of this file, where `<rel>` is the release with `_` in place of `.`, for example `petalinux_2025_2` |
| SDT folder | `petalinux_<rel>/sdt` |
| PetaLinux project name | `petalinux_sdt`, created in the work folder |
| Project template | The VEK280 BSP, with `petalinux-create -s <bsp>` |
| Hardware description | The SDT folder, with `petalinux-config --get-hw-description` |
| Yocto machine, serial console, root file system type | BSP defaults. Don't change them |
| Root file system packages | BSP defaults, plus `packagegroup-networking-stack` |
| Device tree | `project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi` replaced with the text in [Device tree](#device-tree) |
| Boot image | `BOOT.BIN` with the PLM, the PSM firmware, U-Boot, and the device tree |
| SD card image | `petalinux-sdimage.wic` |

## Build steps

Run the steps in this order. Read the output of each step, and stop at the first error.

1. Create the work folder `petalinux_<rel>`.
2. In the shell with the Vivado settings, generate the SDT from the XSA:

   ```bash
   cd petalinux_<rel>
   sdtgen -xsa <xsa> -dir sdt -debug enable
   ```

   Replace `<xsa>` with the path of the XSA file.

3. In the shell with the PetaLinux settings, create the project from the BSP:

   ```bash
   cd petalinux_<rel>
   petalinux-create -t project -s <bsp> --force -n petalinux_sdt
   cd petalinux_sdt
   ```

   Replace `<bsp>` with the path of the BSP file.

4. Import the hardware description from the SDT:

   ```bash
   petalinux-config --get-hw-description=../sdt --silentconfig
   ```

5. Add the networking stack to the root file system:

   ```bash
   sed -i 's/^# CONFIG_packagegroup-networking-stack is not set$/CONFIG_packagegroup-networking-stack=y/' \
     project-spec/configs/rootfs_config
   petalinux-config --silentconfig
   ```

6. Replace `project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi` with the
   text in [Device tree](#device-tree).
7. Build the project:

   ```bash
   petalinux-build
   ```

8. Package the boot image:

   ```bash
   petalinux-package --boot --plm --psmfw --u-boot --dtb --force
   ```

9. Package the SD card image:

   ```bash
   petalinux-package --wic --force
   ```

If a command or an option isn't accepted by the PetaLinux release, look it up in the
PetaLinux reference guide (UG1144) for that release, and use the equivalent. Report each
change.

## Device tree

The SDT that `sdtgen` generates has nodes `axi_ethernet_0` (at `0xa4000000`) and
`axi_dma_0` (at `0xa4040000`), with `phy-mode = "rgmii"` and no board PHY. The overlay
adds the board PHY and changes the PHY mode. Use this text for `system-user.dtsi`:

```dts
/include/ "system-conf.dtsi"
/ {

reserved-memory {
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        pl_ddr: buffer@0
        {
        no-map;
        reg = <0x08 0x00 0x00 0x80000000>;
        };

        lpddr_memory: buffer@1
        {
        no-map;
        reg = <0x500 0x00 0x02 0x00>;
        };

};


};

&amba {
        zyxclmm_drm {
                compatible = "xlnx,zocl-versal";
        };
};

&axi_ethernet_0 {
        phy-handle = <&phy2>;
        phy-mode = "rgmii-id";
        axi_ethernet_0_mdio: mdio {
        #address-cells = <1>;
        #size-cells = <0>;
        phy2: phy@2 {
                reg = <0x2>;
                adi,rx-internal-delay-ps = <2000>;
                adi,tx-internal-delay-ps = <2000>;
                adi,fifo-depth-bits = <8>;
                };
        };

};
```

| Node or property | Value | Purpose |
|---|---|---|
| `reserved-memory`, `zyxclmm_drm` | From the VEK280 BSP | Keep the BSP memory reservations and the `zocl` node |
| `&axi_ethernet_0` `phy-handle` | `<&phy2>` | Points the MAC to the board PHY |
| `&axi_ethernet_0` `phy-mode` | `rgmii-id` | The PHY adds the RGMII clock delays on receive and transmit |
| `mdio` / `phy@2` `reg` | `0x2` | The board PHY is at MDIO address 2 |
| `adi,rx-internal-delay-ps`, `adi,tx-internal-delay-ps` | 2000 | RGMII clock delays in the ADIN1300 |
| `adi,fifo-depth-bits` | 8 | ADIN1300 FIFO depth |

The `phy-mode` must be `rgmii-id`. The ADIN1300 driver applies the internal delay
properties only in the `rgmii-id`, `rgmii-rxid`, and `rgmii-txid` modes. With the generated
`rgmii`, the link comes up and transmit works, but the MAC drops the received frames.

The `PHYADDR` parameter of the Ethernet IP is the address of the IP's internal PCS/PMA
block, not of the board PHY. Don't use it in the device tree.

## Outputs

The build writes the following files to `petalinux_<rel>/petalinux_sdt/images/linux`:

| File | Content |
|---|---|
| `BOOT.BIN` | Boot image: PDI, PLM, PSM firmware, device tree, and U-Boot |
| `boot.scr` | U-Boot boot script |
| `image.ub` | FIT image with the Linux kernel |
| `system.dtb` | Device tree |
| `rootfs.ext4` | Root file system |
| `petalinux-sdimage.wic` | SD card image with the boot and root partitions |

## Pass conditions

Don't report the build as complete until every check passes.

| Area | Check |
|---|---|
| Inputs | The PetaLinux release, the Vivado release of the XSA, and the BSP release are the same |
| SDT | `petalinux_<rel>/sdt` has a `.pdi` file, and its `pl.dtsi` file has the `axi_ethernet_0` and `axi_dma_0` nodes |
| Root file system | `project-spec/configs/rootfs_config` has `CONFIG_packagegroup-networking-stack=y` |
| Device tree source | `project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi` matches the text in [Device tree](#device-tree) |
| Build | `petalinux-build` and both `petalinux-package` commands end with no errors |
| Device tree binary | In `images/linux/system.dtb`, decompiled with `dtc -I dtb -O dts`, the node `ethernet@a4000000` has `phy-mode = "rgmii-id"` and a `phy-handle` to `phy@2` with `reg = <0x02>` and both 2000 ps delays |
| Outputs | Every file in [Outputs](#outputs) exists |
