Lesson 2 — U-Boot Build for Raspberry Pi 4B

1. Objective
Build U-Boot from source for the Raspberry Pi 4B, prepare the required Raspberry Pi boot files, and verify U-Boot execution using QEMU.

2. Target Configuration
Item	Configuration
Board	Raspberry Pi 4 Model B
Architecture	AArch64
U-Boot version	v2024.10
Defconfig	rpi_arm64_defconfig
Cross compiler	aarch64-linux-gnu-gcc
QEMU version	9.2.4
QEMU machine	raspi4b
Serial baud rate	115200

3. Repository Contents
artifacts/u-boot.bin — compiled U-Boot binary.
artifacts/bcm2711-rpi-4-b.dtb — device tree used during QEMU testing.
artifacts/.config — generated U-Boot configuration.
artifacts/defconfig — saved minimal configuration.
artifacts/start4.elf — Raspberry Pi 4 firmware.
artifacts/fixup4.dat — Raspberry Pi firmware configuration data.
artifacts/overlays/disable-bt.dtbo — Bluetooth device-tree overlay.
config.txt — Raspberry Pi boot configuration.
uboot-build-verification.log — incremental build verification.
uboot-console.log — captured QEMU/U-Boot console session.
qemu-diagnostics.log — QEMU diagnostic messages.
commands.txt — build and test commands.
test-results.md — test results and limitations.
memory-investigation.md — QEMU memory investigation.

4. Build Procedure
U-Boot source was obtained from the official U-Boot GitHub mirror using release tag v2024.10.
The selected configuration was:
rpi_arm64_defconfig
Build commands:
export ARCH=arm
export CROSS_COMPILE=aarch64-linux-gnu-

make O=build rpi_arm64_defconfig
make O=build -j$(nproc)

The build generated the U-Boot executable, raw binary and Raspberry Pi 4 device tree.

5. Boot Configuration
The prepared config.txt contains:
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt

A 256 MiB FAT32 boot image was prepared with the U-Boot binary, device tree, Raspberry Pi firmware files, configuration file and overlay.

6. QEMU Verification
U-Boot was executed using QEMU's Raspberry Pi 4B machine model.
The binary and device tree were supplied directly to QEMU using -kernel and -dtb.
The captured console transcript demonstrates:
U-Boot startup and Raspberry Pi 4B identification.
MMC controller detection.
SD-card information and partition-table access.
FAT filesystem directory listing.
Access to disable-bt.dtbo.
See uboot-console.log and test-results.md.

7. Testing Limitations
No physical Raspberry Pi 4B was available. Physical VideoCore firmware boot, SD-card boot and serial-console operation on real hardware were therefore not tested.
QEMU directly loaded U-Boot using its kernel-loading mechanism. This bypasses the physical Raspberry Pi VideoCore firmware loading sequence.
U-Boot reported 960 MiB of DRAM during emulation. The QEMU 9.2.4 source was investigated to identify the device-tree memory-region issue. Details are documented in memory-investigation.md.

8. Reproducibility
Build and test commands are documented in commands.txt.
The included binaries, configuration files and logs provide evidence of the build and emulated execution.
