# Cross-Compiled C Application and Shared Library

## Toolchain
-Host: Ubuntu 22.04 x86_64
-Target: AArch64 Linux
-Compiler: aarch64-linux-gnu-gcc
-Build system: GNU Make

## Build command

```bash
make clean
make CROSS_COMPILE=aarch64-linux-gnu-
```

## Compiler options
- -fPIC: Generates position-independent code for the shared library.
- -shared: Creates the shared library.
- -L.: Searches the current directory for the library.
- -lmessage: Links the application against libmessage.so.

## Runtime library loading

The executable uses $ORIGIN as its RUNPATH.

$ORIGIN refers to the directory containing the executable. Therefore, hello can locate libmessage.so when both files are stored in the same directory.

## Dynamic linking verification

- hello contains a NEEDED entry for libmessage.so.
- print_message is undefined in hello.
- print_message is defined in libmessage.so.
- The C output routine is supplied by libc.so.6.

## Execution

Running on ARM64 hardware was not attempted.

## Problems solved

The initial build generated x86-64 binaries because GNU Make selected the host compiler (cc). This was corrected by explicitly assigning the cross-compiler through:

CC := $(CROSS_COMPILE)gcc

Both output artifacts were subsequently verified as AArch64 binaries.
