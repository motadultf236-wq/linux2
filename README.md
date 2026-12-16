# kMOARCHY Linux

**A developing operating system based on the Linux kernel.**

kMOARCHY is an independent operating system project that maintains Linux kernel functionality while introducing kMOARCHY-specific branding, naming conventions, and system integration changes.

```text
==================================
          kMOARCHY LINUX
          VERSION 0.1
==================================
```

## About

kMOARCHY is being developed around a modified Linux kernel and a Debian Bookworm-based userspace.

The project aims to create an independently branded Linux operating system, with its own kernel modifications, startup environment, system utilities, and future development roadmap.

## Current Features

- Custom kMOARCHY kernel branding.
- Modified Linux kernel source.
- Custom kernel identification strings.
- Customized device naming conventions.
- Experimental procfs integration.
- Intended standard descriptor aliases.
- Custom initramfs.
- Custom `/init` startup script.
- Debian Bookworm userspace.
- Bash root shell.
- GRUB bootloader.
- Bootable x86_64 ISO image.
- Project-specific kernel documentation.

## Kernel Modifications

kMOARCHY introduces project-specific changes while retaining standard Linux kernel functionality.

### Kernel Branding

Selected kernel messages and identification strings have been updated to use the kMOARCHY identity.

### procfs

The procfs filesystem is being adapted to expose kMOARCHY-specific system information while retaining standard Linux process and kernel interfaces.

### devtmpfs and Device Naming

Selected device naming conventions have been customized for kMOARCHY.

Examples:

```text
/dev/devsda1
/dev/devsda2
```

### Standard Descriptor Aliases

kMOARCHY introduces the following intended descriptor aliases:

```text
/dev/kmostdin
/dev/kmostdout
/dev/kmostderr
```

These correspond to standard input, standard output, and standard error.

The conventional `/dev/console` interface is retained for compatibility.

These aliases are experimental and require runtime verification.

### Rust Integration

Rust integration is planned as part of ongoing kernel development. Future Rust components may provide kMOARCHY-specific kernel functionality and drivers.

## Kernel Documentation

The project maintains its own kernel documentation:

[`linux/Documentation/process/kmoarchy.rst`](linux/Documentation/process/kmoarchy.rst)

This document describes kMOARCHY-specific kernel modifications, including:

- Kernel branding.
- procfs integration.
- devtmpfs and device naming.
- Standard descriptor aliases.
- Rust integration plans.
- Development status.
- Relationship with upstream Linux.

Read the documentation from the repository root:

```bash
cat linux/Documentation/process/kmoarchy.rst
```

## Project Structure

```text
linux2/
├── linux/
│   ├── Documentation/
│   │   └── process/
│   │       └── kmoarchy.rst
│   ├── arch/
│   ├── drivers/
│   ├── fs/
│   ├── init/
│   ├── kernel/
│   └── ...
│
├── kmoarchylinuz
├── kmoarchy-initramfs.cpio.gz
├── iso-root/
│   └── boot/
│       ├── kmoarchylinuz
│       ├── kmoarchy-initramfs.cpio.gz
│       └── grub/
│           └── grub.cfg
│
└── moarchy-x86_64.iso
```

## Architecture

| Component | Description |
|---|---|
| Target architecture | x86_64 |
| Kernel | Modified Linux |
| Userspace | Debian Bookworm |
| Init | Custom `/init` shell script |
| Shell | Bash |
| Bootloader | GRUB |
| Initial filesystem | Custom initramfs |
| Image format | Bootable ISO |

## Building the Kernel

From the repository root:

```bash
cd linux

make -j2 LOCALVERSION=-kmoarchy bzImage modules

cp arch/x86/boot/bzImage ../kmoarchylinuz
```

## Testing with QEMU

From the repository root:

```bash
qemu-system-x86_64 \
  -machine accel=tcg \
  -m 2048 \
  -smp 1 \
  -kernel kmoarchylinuz \
  -initrd kmoarchy-initramfs.cpio.gz \
  -append "console=ttyS0,115200n8 rdinit=/init" \
  -display none \
  -serial stdio \
  -monitor none \
  -no-reboot
```

A successful boot should display the kMOARCHY startup banner and launch the Bash shell.

## Development Status

**Version 0.1 — Active Development**

The custom kernel has successfully:

- Booted under QEMU.
- Initialized its kernel subsystems.
- Unpacked the initramfs.
- Executed the custom `/init` script.
- Displayed the kMOARCHY startup banner.
- Launched the Bash root shell.

Further kernel integration and runtime testing are ongoing.

## Roadmap

- [ ] Improve interactive terminal and job-control support.
- [ ] Verify standard descriptor aliases.
- [ ] Complete procfs customization.
- [ ] Expand kMOARCHY-specific kernel integration.
- [ ] Develop system utilities.
- [ ] Improve hardware support.
- [ ] Integrate Rust components.
- [ ] Develop a desktop environment.
- [ ] Establish independent package management.
- [ ] Improve installation and system configuration.

## Upstream Relationship

kMOARCHY is based on the Linux kernel and includes project-specific modifications.

It is not an official Linux kernel release or an official upstream project.

Linux kernel components retain their respective licensing requirements. kMOARCHY-specific contributions should include appropriate license information.

## Project Philosophy

kMOARCHY aims to preserve the functionality and foundations of Linux while developing its own operating system identity and system integration.

**kMOARCHY Linux — Built from the kernel up.**
**Created by:** Motasim Cherrati  
**Project:** kMOARCHY Linux  
**Role:** Founder & Lead Developer.

