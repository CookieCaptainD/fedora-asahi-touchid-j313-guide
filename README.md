# Fedora Asahi Remix: Touch ID (SEP) on MacBook Air M1 (J313/T8103)

Working proof-of-concept guide for enabling the **built-in Touch ID** reader on a MacBook Air M1 (`MacBookAir10,1`, `j313`, `t8103`) running **Fedora Asahi Remix** (KDE), using the Aurora SEP stack.

> Status: community-tested on one J313 machine (Fedora Asahi Remix 45 KDE, Wayland). Not official Asahi/Fedora support. Touch ID on Apple Silicon is SEP-managed and still WIP/TBA upstream.

## What works

- `apple_sep` exposes `/dev/sep-bio`
- `fprintd-enroll` / `fprintd-verify`
- KDE lock screen unlock (via fprintd/PAM)
- `sudo`/polkit auth (after enabling fingerprint PAM feature)

## Warnings (read first)

- **Back up before touching bootloader**: keep a copy of `/usr/lib64/m1n1/m1n1.bin` and `/boot/efi/m1n1/boot.bin`. You need a fallback boot path.
- **SEP/xART is sensitive**. This uses the Aurora `apple_sep` flow (`xart_writes=1 provision_keybag=1` via the Aurora loader). Understand the risk before proceeding.
- **Calibration is per-device and private**. `mesacal-j313.bin` must be extracted from *your* local iBoot System Container and must **not** be shared.
- **Do not share SEP/keybag state** (`/var/lib/aurora-sep-*`, host-state files).
- This guide installs an **alternate kernel** and replaces m1n1 with `m1n1-aurora`. Keep the stock Fedora kernel installed as fallback.

## Hardware / software tested

- MacBook Air M1 2020 (`MacBookAir10,1`, Apple `j313` / `t8103`)
- Fedora Asahi Remix 45 (KDE Plasma, Wayland)
- Stock kernel present: `7.3.4-401.asahi.fc45.aarch64+16k`
- Aurora kernel (working): `7.1.12-2-20261017.20-sep-ARCH` (16k, aarch64) from `omacom/linux-aurora` release `aurora-2026.10.17.20`
- Aurora m1n1: `m1n1-aurora-1.6.1.aurora17-5`

## Components

1. **m1n1-aurora** (SEP manifest/UUID handling patches)
2. **Aurora SEP kernel** (`apple_sep`/SBIO/mesa; J313 DTB includes SEP + `mesacal-j313.bin`)
3. **libfprint with Aurora `aurora` driver** (talks to `/dev/sep-bio`) + fprintd
4. **Local calibration blob** extracted from iBoot System Container
5. **PAM/fingerprint integration** (`authselect` on Fedora)

## 1) Extract per-device Mesa calibration (local only)

```bash
# download the extractor from aurora-silicon/linux (feat/sep)
curl -L -o /tmp/extract-mesa-calibration.py \
  https://raw.githubusercontent.com/aurora-silicon/linux/feat/sep/tools/aurora-sep/extract-mesa-calibration.py

sudo python3 /tmp/extract-mesa-calibration.py -o /tmp/mesacal-j313.bin
sudo install -D -m 0644 /tmp/mesacal-j313.bin /usr/lib/firmware/apple/mesacal-j313.bin
```

## 2) Build libfprint-aurora (Fedora 45)

Use the Fedora spec/patches from `aurora-silicon/aurora-sep-userspace`:

```bash
sudo dnf install -y rpm-build rpmdevtools meson ninja-build gcc gcc-c++ git openssl-devel \
  'pkgconfig(glib-2.0)' 'pkgconfig(gio-2.0)' 'pkgconfig(gusb)' 'pkgconfig(nss)' \
  'pkgconfig(pixman-1)' gtk-doc libgudev-devel systemd systemd-rpm-macros \
  gobject-introspection-devel python3-cairo python3-gobject cairo-devel umockdev selinux-policy-devel bzip2

git clone --depth 1 https://github.com/aurora-silicon/aurora-sep-userspace.git /tmp/aurora-sep-userspace
curl -L -o /tmp/libfprint-v1.94.100.tar.gz \
  https://gitlab.freedesktop.org/libfprint/libfprint/-/archive/v1.94.100/libfprint-v1.94.100.tar.gz

TOP=/tmp/rpmbuild
mkdir -p "$TOP"/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
cp /tmp/aurora-sep-userspace/libfprint/* "$TOP/SOURCES/"
cp /tmp/aurora-sep-userspace/libfprint/libfprint.spec "$TOP/SPECS/"
cp /tmp/libfprint-v1.94.100.tar.gz "$TOP/SOURCES/"
rpmbuild -bb --define "_topdir $TOP" "$TOP/SPECS/libfprint.spec"

sudo dnf install -y \
  "$TOP"/RPMS/aarch64/libfprint-1.94.100-*.fc45.aurora*.aarch64.rpm \
  "$TOP"/RPMS/noarch/libfprint-selinux-1.94.100-*.fc45.aurora*.noarch.rpm
```

## 3) Install Aurora kernel (alternate, keep stock kernel)

Download the prebuilt 16k kernel from `omacom/linux-aurora` (or build your own from `aurora-silicon/linux`):

```bash
cd /tmp
curl -L -o linux-aurora.pkg.tar.zst \
  https://github.com/omacom/linux-aurora/releases/download/aurora-2026.10.17.20/linux-aurora-7.1.12.aurora2-20261017.20-aarch64.pkg.tar.zst
mkdir -p stage && tar --zstd -xf linux-aurora.pkg.tar.zst -C stage

KVER=7.1.12-2-20261017.20-sep-ARCH
SRC=/tmp/stage/usr/lib/modules/$KVER
sudo cp -a "$SRC" /usr/lib/modules/
sudo mkdir -p /boot/dtb-$KVER/apple
sudo cp "$SRC"/dtbs/t*.dtb /boot/dtb-$KVER/apple/
sudo cp "$SRC"/vmlinuz /boot/vmlinuz-$KVER
sudo cp /tmp/stage/usr/lib/modprobe.d/linux-aurora-phram.conf /usr/lib/modprobe.d/
sudo dracut --force /boot/initramfs-$KVER.img $KVER
sudo kernel-install add $KVER /boot/vmlinuz-$KVER
```

## 4) Install aurora-touchid service bits + loader

```bash
curl -L -o /tmp/aurora-touchid.pkg.tar.zst \
  https://github.com/omacom/linux-aurora/releases/download/aurora-2026.10.17.20/aurora-touchid-20261003-2-any.pkg.tar.zst
mkdir -p /tmp/touchid && tar --zstd -xf /tmp/aurora-touchid.pkg.tar.zst -C /tmp/touchid

sudo install -D -m 0644 /tmp/touchid/usr/lib/systemd/system/apple-sep.path /usr/lib/systemd/system/apple-sep.path
sudo install -D -m 0644 /tmp/touchid/usr/lib/systemd/system/fprintd.service.d/aurora.conf /usr/lib/systemd/system/fprintd.service.d/aurora.conf
sudo install -D -m 0755 /tmp/touchid/usr/lib/systemd/system-sleep/aurora-touchid /usr/lib/systemd/system-sleep/aurora-touchid

# loader from aurora-silicon/linux (modprobe apple_sep xart_writes=1 provision_keybag=1 + waits)
curl -L -o /tmp/load-driver \
  https://raw.githubusercontent.com/aurora-silicon/linux/feat/sep/tools/aurora-sep/load-driver
sudo install -D -m 0755 /tmp/load-driver /usr/lib/aurora-sep/load-driver

sudo tee /usr/lib/systemd/system/apple-sep.service >/dev/null <<'UNIT'
[Unit]
Description=Apple SEP and Touch ID
ConditionPathExists=/dev/disk/by-partlabel/iBootSystemContainer

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/lib/aurora-sep/load-driver

[Install]
WantedBy=multi-user.target
UNIT
sudo systemctl daemon-reload
sudo systemctl enable apple-sep.path
```

## 5) Install m1n1-aurora and rebuild boot.bin (RISKY - backup first)

```bash
curl -L -o /tmp/m1n1-aurora.pkg.tar.zst \
  https://github.com/omacom/linux-aurora/releases/download/aurora-2026.10.17.20/m1n1-aurora-1.6.1.aurora17-5-aarch64.pkg.tar.zst
mkdir -p /tmp/m1n1 && tar --zstd -xf /tmp/m1n1-aurora.pkg.tar.zst -C /tmp/m1n1

# backups
sudo cp -a /usr/lib64/m1n1/m1n1.bin /usr/lib64/m1n1/m1n1.bin.fedora-backup
sudo cp -a /boot/efi/m1n1/boot.bin /boot/efi/m1n1/boot.bin.fedora-backup.$(date +%Y%m%d%H%M%S)

# install aurora m1n1
sudo install -m 0644 /tmp/m1n1/usr/lib/asahi-boot/m1n1.bin /usr/lib64/m1n1/m1n1.bin

# rebuild boot.bin with aurora DTBs (contain SEP/mesa for j313)
sudo DTBS=/boot/dtb-7.1.12-2-20261017.20-sep-ARCH update-m1n1
```

> Note: on Fedora Asahi the m1n1 path is `/usr/lib64/m1n1/m1n1.bin` and U-Boot/DTBS config comes from `/etc/sysconfig/update-m1n1`.

## 6) Reboot into the Aurora kernel

- Reboot and select the `7.1.12-2-20261017.20-sep-ARCH` entry in GRUB (keep stock Fedora kernel as fallback).
- Verify:

```bash
uname -r
ls -l /dev/sep-bio
systemctl status apple-sep.service --no-pager
journalctl -b -u apple-sep.service --no-pager | tail -80
```

## 7) Enable fingerprint in Fedora/KDE and enroll

```bash
sudo authselect enable-feature with-fingerprint
sudo authselect apply-changes
fprintd-enroll $USER
fprintd-verify $USER
```

Then test KDE lock screen (`Super+L`). SDDM behavior may vary; kscreenlocker is the main target.

## Rollback

- **libfprint:** `sudo dnf reinstall libfprint`
- **m1n1/boot.bin:**
  ```bash
  sudo cp -a /usr/lib64/m1n1/m1n1.bin.fedora-backup /usr/lib64/m1n1/m1n1.bin
  sudo cp -a /boot/efi/m1n1/boot.bin.fedora-backup.<timestamp> /boot/efi/m1n1/boot.bin
  # or rebuild with stock DTBs:
  sudo DTBS=/boot/dtb update-m1n1
  ```
- **Kernel:** boot the stock Fedora kernel from GRUB.

## References

- Aurora SEP Linux branch: https://github.com/aurora-silicon/linux/tree/feat/sep
- Aurora SEP userspace (Fedora libfprint patches): https://github.com/aurora-silicon/aurora-sep-userspace
- Omarchy/Arch packaging (linux-aurora): https://github.com/omacom/linux-aurora
- J313 (T8103) bring-up evidence: https://github.com/aurora-silicon/linux/issues/2765
- T6020 bring-up notes (JJRPF): https://gist.github.com/JJRPF/2b34f7f369d0887352c0218bea33ed7c
- Asahi feature status (TouchID TBA): https://asahilinux.org/docs/platform/feature-support/m1
- Asahi SEP reverse engineering: https://asahilinux.org/docs/hw/soc/sep
