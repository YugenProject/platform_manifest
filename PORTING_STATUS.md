# QPR2 porting status

## Implemented in the initial source scaffold

- AOSP `android17-qpr2-release` manifest base.
- Yugen-owned build/make, build/soong, system/sepolicy, vendor/custom, Lineage HAL, and custom-sepolicy repositories with upstream history.
- `vendor/lineage` to `vendor/custom` path migration.
- `device/lineage/sepolicy` to `device/custom/sepolicy` migration.
- Yugen version properties plus compatibility aliases required by Lineage-derived components.
- Normal Make and RBC inclusion of `BoardConfigYugen.mk`.
- Vendor build-config and custom-sepolicy inclusion.
- AOSP QPR2 `enforce-product-packages-exist` API migration.
- Soong root namespace visibility, relaxed source paths, and kernel-header provider selection.
- Lineage SDK, HAL, extraction, kernel-tooling, application, and shared hardware dependencies in the manifest.
- No shallow-clone directives in the manifest.

## Not yet validated or completed

- No full `repo sync` or Android build has been run.
- No device product, kernel, proprietary-vendor, firmware, or SoC-specific manifest has been added.
- The Lineage `lineage-24.0` compatibility source is QPR0-era and requires continued QPR2 reconciliation.
- AOSP frameworks/base does not yet contain a port of every Lineage SDK framework service. SDK runtime compatibility must not be assumed from the presence of `lineage-sdk` and its policy alone.
- Core SELinux neverallow interactions and prebuilt-vendor policy layouts need build validation.
- Soong targeted tests could not start because the installed Go tool could not obtain the required Go 1.25 toolchain. Formatting and `git diff --check` passed.
- Release signing, AVB policy, OTA, official-device metadata, and production `user` builds are not configured.

Treat this branch as an active migration baseline, not a release-ready ROM.
