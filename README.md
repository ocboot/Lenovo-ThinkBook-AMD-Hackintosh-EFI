# Lenovo ThinkBook AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo ThinkBook AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo ThinkBook 14 G3 ACL** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkBook-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkBook-14-G3-ACL-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkbook-14-g3-acl-efi/) |

## Model Notes & BIOS Settings

### Lenovo ThinkBook 14 G3 ACL

The default config is for Broadcom Wi-Fi cards. If you are using an Intel Wi-Fi card, please use `config-intel wifi.plist`.

This EFI supports macOS Sonoma and even Sequoia, though for smoothness and stability, sticking with macOS Ventura is recommended.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-ThinkBook-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
