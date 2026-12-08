# AkiraYotsu-NH Kernel — Samsung Galaxy A05 (SM-A055F / a05m)
**Custom GKI 2.0 Kernel `6.6.89` for One UI 7.0 (Android 15) • Binary 17 (`Kb17`) • Built-in KernelSU-Next + Kali NetHunter FULL Arsenal**

This repository provides the automated Kleaf/Bazel build workflow and prebuilt custom kernel releases specifically engineered for the **Samsung Galaxy A05 (`SM-A055F`, `SM-A055F/DS`, `SM-A055M` — codename `a05m`)** powered by MediaTek Helio G85 (`mt6768`) running **Bootloader Binary 17 (`B17` / `Kb17`)**.

[![XDA Thread](https://img.shields.io/badge/XDA_Forums-Official_Thread-orange?style=flat-square&logo=xdadevelopers)](https://xdaforums.com/t/kernel-a055f-m-oneui-7-b17-akirayotsu-nh-v1-0-linux-6-6-89-kernelsu-next-kali-nethunter-full.4811985/)

> **Region Compatibility:** **Region-Free / Global!** Tested on `XID`, and fully compatible with **all CSC regions worldwide** (`INS`, `XXV`, `THL`, `EUX`, `SER`, `EGY`, `ZTO`, etc.) as long as the device is on **Android 15 (One UI 7.0) Binary 17 (`B17`)**.

---

## Kernel Specifications

| Parameter | Details |
| :--- | :--- |
| **Target Device** | Samsung Galaxy A05 (`SM-A055F` / `SM-A055F/DS` / `SM-A055M` — `a05m`) |
| **SoC / Architecture** | MediaTek Helio G85 (`MT6768`) • `arm64` (GKI 2.0) |
| **OS & Firmware Base** | Android 15 (One UI 7.0) • Base `A055FXXSHDZF1` (`6.6.89-android15-8`) |
| **Kernel Release String** | `6.6.89-android15-8-AkiraYotsu-NH` |
| **Bootloader Bit** | **Binary 17 (`RP SWREV: B17 ... Kb17`)** — Passes Kernel Anti-Rollback Bit 17 |
| **Root Solution** | **KernelSU-Next `v3.4.2` (`33355`)** Built-in (`CONFIG_KSU=y`, Tracepoint Hook) |
| **KMI / Vendor Protection** | **Universal KMI Shield** (100% compatible with all 276 stock `/vendor_dlkm` & `/system_dlkm` modules — Stock Wi-Fi, Bluetooth, RIL/4G, and Touch work out of the box) |

---

## Key Features (Kali NetHunter FULL Arsenal)

* **Built-in KernelSU-Next (`v3.4.2`):** Kernel-based stealth root active out of the box without patching `init_boot`. Full support for Metamodules (`Hybrid Mount` / `OverlayFS`) and `Zygisk Next`.
* **KMI-Safe System V IPC (`CONFIG_SYSVIPC=y`):** Relocated safely to the tail of `struct task_struct` to preserve zero-byte offset compatibility with MediaTek's proprietary `scheduler.ko`, `task_turbo.ko`, and `eas_ext.ko` while enabling PostgreSQL & Metasploit inside Kali chroot.
* **USB Arsenal & BadUSB HID:** Native support for `CONFIG_USB_CONFIGFS_F_HID=y`, `RNDIS`, `ECM`, `NCM`, `Mass Storage`, `HIDRAW`, and `USB_HIDDEV` for NetHunter USB Gadget & HID keyboard/mouse attacks.
  * **Known Note / Workaround:** Although the kernel HID driver is active (`configured`), Samsung's native `usbd` daemon on One UI 7 automatically overrides ConfigFS and exposes the HID node at `/dev/hidg2` (instead of `/dev/hidg0`/`/dev/hidg1` expected by the NetHunter app). To use BadUSB HID, stop the daemon (`su -c "stop usbd"`) and symlink the node (`su -c "ln -sf /dev/hidg2 /dev/hidg0"`).
* **External Wi-Fi Monitor Mode & Packet Injection (`.ko` Modules):**
  * **MediaTek / Ralink:** `mt7601u`, `rt2500usb`, `rt73usb`, `rt2800usb` (RT33xx/RT35xx/RT3573/RT53xx/RT55xx).
  * **Atheros:** `ath9k_htc`, `carl9170`.
  * **Realtek:** `rtl8187`, `rtl8192cu`, `rtl8xxxu`, `rtw88` (`8821cu`, `8822bu`, `8822cu`).
  * **Zydas:** `zd1211rw`.
* **Bluetooth Arsenal (`.ko` Modules):** External USB Bluetooth HCI adapter support (`btusb`, `btrtl`, `btintel`, `hci_vhci`, `rfcomm`).
* **USB-Serial & External NFC Arsenal (`.ko` Modules):** Includes `cdc-acm`, `ch341`, `cp210x`, `ftdi_sio`, `pl2303`, and `ark3116` for external OTG hardware (Proxmark3, PN532, Chameleon, Arduino/ESP).

---

## ⚠️ Mandatory Prerequisites (READ BEFORE FLASHING!)

1. **Binary 17 (`B17`) Firmware Required:** Your device must be on Android 15 (One UI 7.0) Binary 17 firmware (e.g., `DZF1` or equivalent `B17` builds, any region).
2. **Unlocked Bootloader & Clean KG Status:** `OEM LOCK: OFF (U)` and `KG STATUS: COMPLETED (00)` / Normal.
3. **AVB / VBMeta MUST Be Disabled:** Your `vbmeta` partition must be patched (`vbmeta_disabled`, flags byte 123 = `0x03`). Flashing a custom `boot.img` with active AVB verification will trigger a boot block.
4. **Stock Clean `init_boot` Required (NO Magisk!):** If you are migrating from Magisk rooted via `init_boot`, you **MUST restore `init_boot` to stock clean** before or during flashing to avoid root conflicts with built-in KernelSU-Next.
5. **Always Backup:** Back up your stock `boot` (32 MB) and `init_boot` (8 MB) images before flashing.

---

## Installation Guide

### Method A: Odin / Heimdall / Brokkr (Download Mode)
1. Download `AkiraYotsu-NH-A055F-B17-boot.tar` (or pack `boot.img` of exact `33,554,432` bytes into a USTAR `.tar` archive):
   ```bash
   tar -H ustar -cf AkiraYotsu-NH-A055F-B17-boot.tar boot.img
   ```
2. Ensure `vbmeta` is disabled and `init_boot` is stock clean (unrooted).
3. Boot into **Download Mode** and flash the `.tar` file in the **AP** slot.
4. Once booted, install **KernelSU-Next Manager `v3.4.2`**.

### Method B: Termux / Root Shell (Migrating from Existing Root)
1. Restore your `init_boot` to clean stock (`8,388,608` bytes) and flash the new `boot.img` (`33,554,432` bytes):
   ```bash
   su -c "dd if=/sdcard/boot.img of=/dev/block/by-name/boot bs=4096"
   su -c "dd if=/sdcard/init_boot_stock_clean.img of=/dev/block/by-name/init_boot bs=4096"
   su -c "sync && sync && sleep 2 && svc power reboot"
   ```
2. Uninstall the old Magisk app after rebooting and manage root via **KernelSU-Next Manager `v3.4.2`**.

---

## Loading External NetHunter Modules (`.ko`)

Extract the bundled `NetHunter-Modules-6.6.89-AkiraYotsu.zip` to a local directory (e.g., `/data/local/nhmodules/`) and load drivers on demand when connecting external OTG hardware:

```bash
# Example 1: Load CH341 USB-Serial driver (PN532 / External NFC / Serial)
su -c "insmod /data/local/nhmodules/ch341.ko"

# Example 2: Load MediaTek MT7601U External USB Wi-Fi adapter
su -c "insmod /data/local/nhmodules/mt7601u.ko"

# Example 3: Load External USB Bluetooth HCI dongle
su -c "insmod /data/local/nhmodules/btintel.ko 2>/dev/null; insmod /data/local/nhmodules/btrtl.ko 2>/dev/null; insmod /data/local/nhmodules/btusb.ko"
```

---

## Building From Source (GitHub Actions)

1. Fork this repository to your GitHub account.
2. Navigate to the **Actions** tab -> select the build workflow -> click **Run workflow**.
3. Download the compiled **RAW `Image`** and **`.ko` modules** from the generated workflow **Artifacts**.

> **Manual Repack Note (`magiskboot`):** Samsung A05 uses Android Boot Header v4 with `KERNEL_FMT = [gzip]` and **`RAMDISK_SZ = [0]`**. Always remove any `ramdisk.cpio` file before repacking and feed the uncompressed **RAW `Image`** (never `Image.gz`, to avoid double-gzip bootloops).

---

## License & Credits

Released under the **GNU General Public License v2.0 (GPL-2.0)**.
* **Maintainer:** [@AkiraYotsu](https://github.com)
* **Credits & Upstream:** Samsung Open Source Release Center (`SM-A055F`), Linux Stable `6.6.89`, `rsuntk` (`android_kernel_samsung_a05m-6.6`), `Theman-Fromfar` (initial `a05m` Kleaf tree), and the **KernelSU-Next** developers (`rifsxd` / `tiann`).

> **Disclaimer:** Flashing custom kernels carries inherent risks. Proceed at your own responsibility (*Do With Your Own Risk*).
