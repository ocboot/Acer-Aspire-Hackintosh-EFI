# Acer Aspire — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-11-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Acer Aspire** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Acer Aspire A315-54** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-A315-54-EFI.7z) · [Details](https://ocboot.com/acer-aspire-a315-54-efi/) |
| **Acer Aspire A317-51K** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-A317-51K-EFI.7z) · [Details](https://ocboot.com/acer-aspire-a317-51k-efi/) |
| **Acer Aspire E5-571G-471G-V3-572G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-E5-571G-471G-V3-572G-EFI.7z) · [Details](https://ocboot.com/acer-aspire-e5-571g-471g-v3-572g-efi/) |
| **Acer Aspire E5-572G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-E5-572G-EFI.7z) · [Details](https://ocboot.com/acer-aspire-e5-572g-efi/) |
| **Acer Aspire E5-575G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-E5-575G-EFI.7z) · [Details](https://ocboot.com/acer-aspire-e5-575g-efi/) |
| **Acer Aspire S7-391** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-S7-391-EFI.7z) · [Details](https://ocboot.com/acer-s7-391-efi/) |
| **Acer Aspire S7-392** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-S7-392-EFI.7z) · [Details](https://ocboot.com/acer-aspire-s7-392-efi/) |
| **Acer Aspire V3-571G-471G-E1-471G-421-431-531-TravelMate-P243** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-V3-571G-471G-E1-471G-421-431-531-TravelMate-P243-EFI.7z) · [Details](https://ocboot.com/acer-aspire-v3-e1-travelmate-p243-efi/) |
| **Acer Aspire V5-471G-571G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-V5-471G-571G-EFI.7z) · [Details](https://ocboot.com/acer-aspire-v5-471g-571g-efi/) |
| **Acer Aspire V5-473G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-V5-473G-EFI.7z) · [Details](https://ocboot.com/acer-aspire-v5-473g-efi/) |
| **Acer Aspire VN7-591G-791G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases/download/latest/Acer-Aspire-VN7-591G-791G-EFI.7z) · [Details](https://ocboot.com/acer-aspire-vn7-591g-791g-efi/) |

## Model Notes & BIOS Settings

### Acer Aspire A315-54

Potentially compatible with:

A315-54G

A515-54 / A515-54G

Extensa EX215-51 / EX215-51G

### Acer Aspire A317-51K

Possibly compatible:

A317-51 / A317-51G

A315-51 / A315-51G

### Acer Aspire E5-571G-471G-V3-572G

If you experience screen glitches after booting into macOS, close the lid and open it again, then change the resolution to 1600x900 — it will not glitch on subsequent boots!

The stock Wi-Fi card is unsupported; replace it with an Intel or Broadcom wireless card.

Maximum supported macOS for 5th Gen is Monterey 12.

Possibly compatible:

E5-571

E5-471 / E5-471G

TravelMate P256-M / P256-MG

### Acer Aspire E5-572G

Possibly compatible:

E5-572

V3-572 / V3-572G

### Acer Aspire E5-575G

Possibly compatible:

E5-575 / E5-575T / E5-575TG

F5-573 / F5-573G

TravelMate P259-M / P259-MG

### Acer Aspire S7-392

2K display: the screen glitches upon booting into macOS; close and reopen the lid to restore it, then set the resolution to 1600x900 to resolve the issue.

Trackpad works properly; webcam works.

The stock BCM Broadcom wireless card is not supported.

Compatible: full Aspire S7-392 lineup (including i5-4200U, i7-4500U, i7-4510U; works on both FHD 1080P and WQHD 2K displays).

### Acer Aspire V3-571G-471G-E1-471G-421-431-531-TravelMate-P243

A very old laptop — 3rd Gen running Catalina 10.15.7. It originally had a mechanical HDD and could barely run the OS, so it was upgraded to an SSD.

Notes: the BIOS must be updated to the latest version; otherwise it lacks UEFI support and cannot be installed.

The stock wireless card is unsupported; only Ethernet works.

Overall, this is mainly just for experiencing Hackintosh, as the specs on this laptop are quite low.

Possibly compatible:

E1-571

Aspire V3-571 / V3-571G

Gateway NV56R / Packard Bell TE11HC

E1-471 / E1-471G

TravelMate 2490 / Gateway NV47H

E1-431 (compatible after upgrading to a 3rd Gen i3/i5 CPU)

V3-471 / V3-471G

### Acer Aspire V5-471G-571G

For a 3rd Gen laptop, Catalina is already the practical limit — no need to upgrade to Big Sur or newer given the 3rd Gen CPU.

Possibly compatible:

V5-471

V5-571 / V5-571G

### Acer Aspire V5-473G

Supports i5-4200U, i5-4210U, i7-4500U, i7-4510U, and i3-4010U variants.

Possibly compatible:

V5-473

V5-573 / V5-573G

HD 1366x768 display.

The stock wireless card is unsupported; replacing it with an Intel or Broadcom wireless card is recommended, or use a USB Wi-Fi adapter.

USB port mapping is already configured; no manual mapping is needed.

### Acer Aspire VN7-591G-791G

Possibly compatible:

Aspire VN7-791G

VN7-591

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Acer-Aspire-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
