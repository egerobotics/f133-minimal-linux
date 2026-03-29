# MangoPi MQ (Allwinner F133) - Minimal Fast-Boot Linux Image

A minimal, fast-booting Linux image for the MangoPi MQ board powered by the Allwinner F133 (RISC-V C906).

## Features

- **SoC:** Allwinner F133 / D1s (XuanTie C906 RISC-V 64-bit @ 1GHz)
- **Kernel:** Linux 5.4.61 (Allwinner BSP)
- **Root FS:** BusyBox 1.36.1 (statically linked, initramfs)
- **Image size:** 27 MB (raw), ~4 MB (gzip)
- **RAM usage:** ~7.5 MB after boot
- **Boot time:** ~1 second (U-Boot to shell)

## Components

| Component | Size | Description |
|-----------|------|-------------|
| boot0 (SPL) | 64 KB | First-stage loader after Allwinner BROM |
| OpenSBI + U-Boot | 1.1 MB | RISC-V supervisor + bootloader |
| Linux Kernel | 7.3 MB | Built-in initramfs, board config |
| BusyBox | 1.6 MB | Static RISC-V binary, 200+ commands |

## Flashing to SD Card

```bash
# Linux
sudo dd if=output/f133_minimal.img of=/dev/sdX bs=1M status=progress
sync

# Windows
# Use Win32DiskImager or balenaEtcher
```

## Connection

- **UART:** ttyS0, 115200 baud, 8N1
- **Pins:** PE2 (TX), PE3 (RX)
- **Login:** root (no password)

## SD Card Layout

```
Sector 0-1     : GPT (protective MBR + header)
Sector 2-15    : GPT partition entries (56 entries)
Sector 16      : boot0 (SPL)
Sector 32800   : boot_package (OpenSBI + U-Boot + DTB)
Sector 36864   : env partition (U-Boot environment)
Sector 37872   : boot partition (kernel + initramfs)
```

## Building

### Prerequisites

- Allwinner Tina-Linux SDK
- T-Head RISC-V GCC 8.1 toolchain (included in SDK)
- Host tools: `make`, `gcc`, `python`, `sgdisk`, `mkimage`, `dtc`

### Steps

```bash
# 1. Build BusyBox (static, RISC-V)
cd busybox-1.36.1
make defconfig ARCH=riscv CROSS_COMPILE=$CROSS_COMPILE
sed -i 's/# CONFIG_STATIC is not set/CONFIG_STATIC=y/' .config
make -j$(nproc)

# 2. Create initramfs
cd rootfs && find . | cpio -o -H newc | gzip > ../build/initramfs.cpio.gz

# 3. Build kernel (board config + initramfs)
cp device/config/chips/f133/configs/mq_r/linux-5.4/config-5.4 .config
# Enable CONFIG_BLK_DEV_INITRD=y and set INITRAMFS_SOURCE
make olddefconfig && make -j$(nproc) Image dtbs

# 4. Create boot.img (Android boot format, raw Image)
mkbootimg --kernel Image --board f133-mq_r ...

# 5. Create SD card image
sgdisk --resize-table=56 -n 1:36864:37367 -c 1:"env" ...
dd if=boot0 of=image seek=16
dd if=boot_package of=image seek=32800
dd if=boot.img of=image seek=37872
```

## Notes

- GPT uses 56 entries (sectors 2-15), avoiding overlap with boot0 (sector 16+)
- `sunxi_flash` uses `phyread` for SD card (no logical offset added)
- Kernel has built-in initramfs, no separate rootfs partition needed
- U-Boot loads environment from the env partition

## License

MIT License - see [LICENSE](LICENSE) for details.

Linux kernel is GPL-2.0, BusyBox is GPL-2.0, U-Boot is GPL-2.0.
