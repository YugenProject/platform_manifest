# Project Yugen manifest

Android 17 QPR2 development manifest, branch `17.2`.

## Source model

- AOSP base: `android17-qpr2-release`
- Compatibility base: LineageOS `lineage-24.0`
- Yugen compatibility branch: `17.2`
- Pixelify-AOSP is used only as architectural reference, not as a repository upstream.

The manifest starts from the AOSP QPR2 project list and adds Yugen build, vendor, SELinux, Lineage SDK, HAL, extraction, and kernel-tooling layers. Device, kernel, proprietary-vendor, and SoC-specific repositories are intentionally left to per-device manifests.

**This is a development baseline, not a claim that the complete tree builds or supports a device yet. QPR2 migration and clean-build validation are still required.**

## Sync

```bash
repo init -u https://github.com/YugenProject/platform_manifest.git -b 17.2 --git-lfs --no-shallow
repo sync -c
```

The manifest and all Yugen compatibility forks retain their upstream Git history. Release builds should use a revision-locked snapshot manifest rather than mutable branch heads.

## Yugen repository mapping

| Repository | Checkout | Starting source |
| --- | --- | --- |
| `platform_manifest` | manifest | AOSP `android17-qpr2-release` |
| `platform_build` | `build/make` | AOSP `android17-qpr2-release` |
| `platform_build_soong` | `build/soong` | AOSP `android17-qpr2-release` |
| `platform_system_sepolicy` | `system/sepolicy` | AOSP `android17-qpr2-release` |
| `platform_vendor_custom` | `vendor/custom` | LineageOS `android_vendor_lineage` |
| `platform_hardware_lineage_compat` | `hardware/lineage/compat` | LineageOS |
| `platform_hardware_lineage_interfaces` | `hardware/lineage/interfaces` | LineageOS |
| `platform_device_custom_sepolicy` | `device/custom/sepolicy` | LineageOS `android_device_lineage_sepolicy` |

Unmodified dependencies remain on their AOSP or LineageOS upstreams.

## Device integration

A complete device build additionally needs its product makefile, device/common trees, kernel and module trees, proprietary vendor trees, firmware requirements, and SoC/OEM hardware dependencies. Do not use the common manifest alone as a device build recipe.
