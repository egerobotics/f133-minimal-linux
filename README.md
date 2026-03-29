# MangoPi MQ (Allwinner F133) - Minimal Fast-Boot Linux Image

Allwinner F133 (RISC-V C906) tabanli MangoPi MQ karti icin minimal, hizli acilan Linux imaji.

## Ozellikler

- **SoC:** Allwinner F133 / D1s (XuanTie C906 RISC-V 64-bit @ 1GHz)
- **Kernel:** Linux 5.4.61 (Allwinner BSP)
- **Root FS:** BusyBox 1.36.1 (statik derleme, initramfs)
- **Imaj boyutu:** 27 MB (raw), ~4 MB (gzip)
- **RAM kullanimi:** ~7.5 MB (boot sonrasi)
- **Boot suresi:** ~1 saniye (U-Boot -> kernel)

## Bilesenler

| Bilesen | Boyut | Aciklama |
|---------|-------|----------|
| boot0 (SPL) | 64 KB | Allwinner BROM sonrasi ilk yukleyici |
| OpenSBI + U-Boot | 1.1 MB | RISC-V supervisor + bootloader |
| Linux Kernel | 7.3 MB | initramfs gomulu, board config |
| BusyBox | 1.6 MB | Statik RISC-V binary, 200+ komut |

## SD Kart Yazma

```bash
# Linux
sudo dd if=output/f133_minimal.img of=/dev/sdX bs=1M status=progress
sync

# Windows
# Win32DiskImager veya balenaEtcher kullanin
```

## Baglanti

- **UART:** ttyS0, 115200 baud, 8N1
- **Pin:** PE2 (TX), PE3 (RX)
- **Login:** root (parola yok)

## SD Kart Layout

```
Sektor 0-1     : GPT (protective MBR + header)
Sektor 2-15    : GPT partition entries (56 entry)
Sektor 16      : boot0 (SPL)
Sektor 32800   : boot_package (OpenSBI + U-Boot + DTB)
Sektor 36864   : env partition (U-Boot environment)
Sektor 37872   : boot partition (kernel + initramfs)
```

## Derleme

### Gereksinimler

- Allwinner Tina-Linux SDK (`/home/test/LC/Tina-Linux`)
- T-Head RISC-V GCC 8.1 toolchain (SDK icinde)
- Host araclari: `make`, `gcc`, `python`, `sgdisk`, `mkimage`, `dtc`

### Adimlar

```bash
# 1. BusyBox derle (statik, RISC-V)
cd busybox-1.36.1
make defconfig ARCH=riscv CROSS_COMPILE=$CROSS_COMPILE
sed -i 's/# CONFIG_STATIC is not set/CONFIG_STATIC=y/' .config
make -j$(nproc)

# 2. initramfs olustur
cd rootfs && find . | cpio -o -H newc | gzip > ../build/initramfs.cpio.gz

# 3. Kernel derle (board config + initramfs)
cp device/config/chips/f133/configs/mq_r/linux-5.4/config-5.4 .config
# CONFIG_BLK_DEV_INITRD=y ve INITRAMFS_SOURCE ekle
make olddefconfig && make -j$(nproc) Image dtbs

# 4. boot.img olustur (Android boot format, raw Image)
mkbootimg --kernel Image --board f133-mq_r ...

# 5. SD kart imaji olustur
sgdisk --resize-table=56 -n 1:36864:37367 -c 1:"env" ...
dd if=boot0 of=image seek=16
dd if=boot_package of=image seek=32800
dd if=boot.img of=image seek=37872
```

## Notlar

- GPT 56 entry kullanir (sektor 2-15), boot0 ile cakismaz (sektor 16+)
- `sunxi_flash` SD kart icin `phyread` kullanir (logical offset eklemez)
- Kernel initramfs gomulu oldugu icin rootfs partition'a ihtiyac yoktur
- U-Boot env partition'dan environment yukler

## Lisans

MIT License - detaylar icin [LICENSE](LICENSE) dosyasina bakin.

Linux kernel GPL-2.0, BusyBox GPL-2.0, U-Boot GPL-2.0 lisansi altindadir.
