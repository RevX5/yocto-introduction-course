QEMU Raspberry Pi 4B Memory Investigation
1. Observation
QEMU was launched with:
-machine raspi4b -m 2G

However, U-Boot reported:
DRAM: 960 MiB

The active device tree contained:
memory@0 {
    device_type = "memory";
    reg = <0x00000000 0x00000000 0x3c000000>;
};

The memory region size is:
0x3c000000 = 960 MiB

2. QEMU Source Investigation
The QEMU 9.2.4 source was inspected.
Board RAM size
File: hw/arm/raspi.c
The total board RAM is calculated using:
uint64_t ram_size = board_ram_size(board_rev);

For the emulated Raspberry Pi 4B revision, the board has 2 GiB of RAM.
Bootloader-visible RAM size
The bootloader RAM size is calculated using:
boot_ram_size = MIN(vcram_base,
                    UPPER_RAM_BASE - vcram_size);

The upper memory boundary is defined as:
#define UPPER_RAM_BASE 0x40000000

This boundary is 1 GiB.
Boot information assignment
The setup_boot() function assigns:
s->binfo.ram_size = ram_size;

The caller passes boot_ram_size as the function argument.
Device-tree modification
File: hw/arm/raspi4b.c
The device-tree modification code contains:
ram_size = board_ram_size(info->board_id);

if (info->ram_size > UPPER_RAM_BASE) {
    raspi_add_memory_node(fdt, UPPER_RAM_BASE,
                          ram_size - UPPER_RAM_BASE);
}

The condition checks info->ram_size, which represents the bootloader-visible RAM size, instead of the total board RAM size held in ram_size.
With the observed 960 MiB bootloader-visible RAM size:
960 MiB < 1 GiB

The condition evaluates to false, and the upper memory node is not added.

3. Conclusion
The inspected QEMU 9.2.4 implementation explains why the emulated U-Boot device tree exposes only the lower memory region.
The source-level issue is the use of info->ram_size in the upper-memory condition instead of the total board ram_size.
This finding is consistent with the observed U-Boot memory report and the inspected device tree.

4. Scope and Limitations
This is an emulator-side issue, not evidence of a defect in the U-Boot build.
No QEMU source patch was applied.
No patched QEMU build was tested.
Physical Raspberry Pi memory configuration was not tested.
The original QEMU 9.2.4 build was preserved unchanged.

5. Reproduction Evidence
Relevant observations are recorded in:
uboot-console.log
QEMU source file hw/arm/raspi.c
QEMU source file hw/arm/raspi4b.c
The source-level investigation was performed against QEMU 9.2.4.
