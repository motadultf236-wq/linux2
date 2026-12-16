# kMOARCHY — Linux Kernel Modifications

kMOARCHY is a developing operating system project based on the Linux kernel.

This project maintains Linux kernel functionality while introducing kMOARCHY-specific branding, naming conventions, and system integration changes.

## Project Changes

### Kernel Branding

Selected kernel messages and identification strings have been updated to use the kMOARCHY identity.

### procfs

The procfs filesystem is being adapted to expose kMOARCHY-specific system information while retaining standard Linux process and kernel interfaces.

### devtmpfs and Device Naming

Selected device naming conventions have been customized for kMOARCHY.

Examples:

- `/dev/devsda1`
- `/dev/devsda2`

### Standard Descriptor Aliases

kMOARCHY introduces the following intended descriptor aliases:

- `/dev/kmostdin`
- `/dev/kmostdout`
- `/dev/kmostderr`

These correspond to standard input, standard output, and standard error.

The conventional `/dev/console` interface is retained for compatibility.

## Rust Integration

Rust integration is planned as part of the ongoing kernel development. Future Rust components may provide kMOARCHY-specific kernel functionality and drivers.

## Development Status

kMOARCHY is under active development. Its modifications are experimental and may change as kernel integration and testing progress.

## Upstream Relationship

kMOARCHY is based on the Linux kernel and includes project-specific modifications. It is not an official Linux kernel release or an official upstream project.
