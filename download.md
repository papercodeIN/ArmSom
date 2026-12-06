# 📥 ArmSoM — Download Center

One page for every ArmSoM download: OS images and development tools. GitHub-hosted files are **direct release assets** — no `git clone`, no LFS, one click to download.

**Status legend**

| Icon | Meaning |
|---|---|
| ✅ | **Working** — tested and booted |
| ❌ | **Not working** — tested, did not boot / did not work |
| ⚪ | **Untested** — not yet tested by us |

> **Split archives:** Sige1 images are published as numbered `.zip.001`, `.zip.002`, … parts. Download **all parts of one image into the same folder**, then open/extract `.001` with [7-Zip](https://www.7-zip.org/) — it joins the parts automatically. On Linux/macOS: `cat image.zip.0* > image.zip && unzip image.zip`. Every part is ~99 MiB, well under GitHub's 2 GiB per-asset limit.

## Quick links

| Board | Release page |
|---|---|
| ArmSoM Sige1 | [os-sige1](https://github.com/papercodeIN/ArmSom/releases/tag/os-sige1) |
| ArmSoM Forge1 | [os-forge1](https://github.com/papercodeIN/ArmSom/releases/tag/os-forge1) |
| Software & flashing tools | [software-tools](https://github.com/papercodeIN/ArmSom/releases/tag/software-tools) |

---

## ArmSoM Sige1

RK3528 · eMMC / microSD images.

### Android 9 (eMMC) — 2024-06-25

**520 MiB · 6 parts · ⚪ Untested** · [SHA-256 checksums](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/SHA256SUMS.txt)

| Parts | Download |
|---|---|
| `.001` – `.006` | [Part 1](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-emmc-android9-box-20240625.zip.001) · [Part 2](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-emmc-android9-box-20240625.zip.002) · [Part 3](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-emmc-android9-box-20240625.zip.003) · [Part 4](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-emmc-android9-box-20240625.zip.004) · [Part 5](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-emmc-android9-box-20240625.zip.005) · [Part 6](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-emmc-android9-box-20240625.zip.006) |

> **Note:** the old repository also had a `20240701` Android folder, but every file in it was a 2-byte placeholder — no actual image data existed, so it is not published here.

### Armbian 25.8.0-trunk.411 — Bookworm minimal

**240 MiB · 3 parts · ⚪ Untested** · [SHA-256 checksums](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/SHA256SUMS.txt)

| Parts | Download |
|---|---|
| `.001` – `.003` | [Part 1](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/Armbian_community_25.8.0-trunk.411_Armsom-sige1_bookworm_vendor_6.1.115_minimal.img.zip.001) · [Part 2](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/Armbian_community_25.8.0-trunk.411_Armsom-sige1_bookworm_vendor_6.1.115_minimal.img.zip.002) · [Part 3](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/Armbian_community_25.8.0-trunk.411_Armsom-sige1_bookworm_vendor_6.1.115_minimal.img.zip.003) |

### Debian 11 Bullseye XFCE — 2024-12-09

**858 MiB packed · 9 parts · ⚪ Untested** · [SHA-256 checksums](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/SHA256SUMS.txt)

The unpacked `.img` is ~3.12 GiB; the split archive is ~858 MiB.

| Parts | Download |
|---|---|
| `.001` – `.009` | [Part 1](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.001) · [Part 2](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.002) · [Part 3](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.003) · [Part 4](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.004) · [Part 5](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.005) · [Part 6](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.006) · [Part 7](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.007) · [Part 8](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.008) · [Part 9](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/armsom-sige1-debian-bullseye-xfce4-arm64-20241209.zip.009) |

### QWRT R24.09.06 — squashfs sysupgrade

**118 MiB · 2 parts · ⚪ Untested** · [SHA-256 checksums](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/SHA256SUMS.txt)

| Parts | Download |
|---|---|
| `.001` – `.002` | [Part 1](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/QWRT-R24.09.06-rockchip-rk35xx-armsom_sige1-squashfs-sysupgrade.img.zip.001) · [Part 2](https://github.com/papercodeIN/ArmSom/releases/download/os-sige1/QWRT-R24.09.06-rockchip-rk35xx-armsom_sige1-squashfs-sysupgrade.img.zip.002) |

---

## ArmSoM Forge1

RK3506J · Buildroot + LVGL.

| Image | Type | Size | Status | Download |
|---|---|---|---|---|
| `armsom-forge1-buildroot-lvgl-20250515.img` | Buildroot + LVGL | 68.3 MiB | ⚪ Untested | [Download](https://github.com/papercodeIN/ArmSom/releases/download/os-forge1/armsom-forge1-buildroot-lvgl-20250515.img) |

**Verify:** [SHA-256 checksums](https://github.com/papercodeIN/ArmSom/releases/download/os-forge1/SHA256SUMS.txt). Write the `.img` to NAND or a microSD card with the Rockchip tools below.

---

## 🛠 Software & Flashing Tools

Windows tools used to flash ArmSoM / Rockchip boards.

| Tool | Purpose | Size | Download | SHA-256 |
|---|---|---|---|---|
| FactoryTool | Rockchip FactoryTool v1.81 — batch / production flashing | 1.7 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/FactoryTool_v1.81.zip) | `b24f5afc…6efebb` |
| Linux_Upgrade_Tool | Rockchip firmware upgrade tool for Linux v2.22 | 2.8 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/Linux_Upgrade_Tool_v2.22.zip) | `6b42875b…647051` |
| DriverAssitant | Rockchip USB driver assistant v5.12 — install before using RKDevTool | 9.4 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/DriverAssitant_v5.12.zip) | `81a22fe3…897c50` |
| RKDevInfoWriteTool | Write vendor / serial-number info to Rockchip devices v1.3.0.7 | 3.0 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/RKDevInfoWriteTool-1.3.0.7z) | `5aa5dca3…3bbcce` |
| RKDevTool | Rockchip RKDevTool — USB / eMMC / NAND flashing | 13.0 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/RKDevTool.rar) | `70c0b5e2…90a928` |
| SDCardFormatter | SD Association SD card formatter v5 | 6.1 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/SDCardFormatterv5_WinEN.zip) | `df188436…edc374` |
| SDDiskTool v1.76 | Rockchip SD card boot-disk creation tool | 0.32 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/SDDiskTool_v1.76.zip) | `b28d8e46…a95806` |
| SDDiskTool v1.78 | Rockchip SD card boot-disk creation tool | 0.32 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/SDDiskTool_v1.78.zip) | `4b4a8349…549d08` |
| CH341SER | CH340 / CH341 USB-to-serial driver | 0.54 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/CH341SER.ZIP) | `f70ef90b…0e8355` |
| MobaXterm | Portable SSH / serial terminal v23.4 | 28.7 MiB | [Download](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/MobaXterm_Portable_v23.4.zip) | `662785c4…b795d6` |

**Verify all tools:** [SHA-256 checksums](https://github.com/papercodeIN/ArmSom/releases/download/software-tools/SHA256SUMS.txt)

---

## All releases

- [ArmSoM Sige1 — OS Images](https://github.com/papercodeIN/ArmSom/releases/tag/os-sige1)
- [ArmSoM Forge1 — OS Images](https://github.com/papercodeIN/ArmSom/releases/tag/os-forge1)
- [ArmSoM — Software & Flashing Tools](https://github.com/papercodeIN/ArmSom/releases/tag/software-tools)

---

<sub>All binaries live in GitHub Releases, not in the Git repository. Release assets are capped at 2 GiB each, so large images are split into ~99 MiB parts.</sub>
