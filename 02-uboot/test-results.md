Test Results — Lesson 2
1. U-Boot Build
Status: PASS
U-Boot v2024.10 built for AArch64.
Selected configuration: rpi_arm64_defconfig.
ELF executable identified as 64-bit ARM AArch64.
Raw U-Boot binary generated successfully.
Incremental rebuild completed successfully.
Note: uboot-build-verification.log records an incremental rebuild, not the original clean build transcript.

2. QEMU Execution
Status: PASS
QEMU version: 9.2.4.
Machine: raspi4b.
U-Boot prompt reached successfully.
Board identified as Raspberry Pi 4 Model B.
U-Boot version reported as 2024.10.

3. SD-Card Verification
Status: PASS
The following commands executed successfully:
mmc dev 0
mmc info
part list mmc 0
fatls mmc 0:1
fatls mmc 0:1 overlays
Observed SD-card information:
Property	Observed value
Capacity	256 MiB
Bus width	4-bit
Bus speed	50 MHz
Partition scheme	DOS/MBR
Partition type	0x0c (FAT32 LBA)

The FAT directory listing included:
u-boot.bin
start4.elf
fixup4.dat
config.txt
bcm2711-rpi-4-b.dtb
overlays/disable-bt.dtbo

During automatic boot scanning, U-Boot printed MMC: no card present. However, manually selecting MMC device 0 succeeded, and subsequent mmc info, partition listing and FAT directory listing commands worked. Therefore, SD-card access was verified manually; automatic boot scanning did not complete successfully.

4. Memory Observation
U-Boot reported:
DRAM: 960 MiB

The active device tree contained one memory region:
Start address: 0x00000000
Size: 0x3c000000 (960 MiB)
The discrepancy between QEMU's configured 2 GiB and U-Boot's reported memory was investigated. See memory-investigation.md.

5. Emulator Limitations and Warnings
QEMU reported that several Raspberry Pi 4 peripherals were disabled or incompletely implemented, including PCIe, RNG, thermal monitoring and GENET.
The console also reported:
No saved uboot.env file.
No EFI system partition or bootable EFI image.
No detected Ethernet device.
No USB storage device.
These observations did not prevent successful U-Boot execution or SD-card FAT filesystem access.

6. Physical Hardware Verification
Status: NOT TESTED
No physical Raspberry Pi 4B was available.
The QEMU test directly loaded U-Boot using -kernel. It did not verify the physical VideoCore firmware-to-U-Boot boot sequence.

7. Evidence Files
uboot-build-verification.log
uboot-console.log
qemu-diagnostics.log
