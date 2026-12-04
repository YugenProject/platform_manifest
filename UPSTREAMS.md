# Upstream starting points

Snapshot recorded while creating the initial `17.2` branch on 2026-12-04.

## AOSP QPR2

Branch: `android17-qpr2-release`

| Checkout | Starting commit |
| --- | --- |
| Manifest | `ca5ae5d0d9caa5c93c6af2c1770b698ebe58b821` |
| `build/make` | `db2af4273fbe327f4d082f92e42193fbbedc3d1b` |
| `build/soong` | `dd2b84ae971545ef09410d658e19cc83722e4c9a` |
| `system/sepolicy` | `7e7e42e3ff01369c815bc4d4bd9d80e032f92d2b` |

## LineageOS compatibility

Branch: `lineage-24.0`

| Yugen repository | Starting commit |
| --- | --- |
| `platform_vendor_custom` | `1696e9a3c9680d5f11f98a825a6f6ac2ade2adbb` |
| `platform_hardware_lineage_compat` | `f94b92825fe40b51ad03cc000abea3405ed148f4` |
| `platform_hardware_lineage_interfaces` | `35a8a23815eb3fdca81714208211ed6bd133c1ea` |
| `platform_device_custom_sepolicy` | `b99c7d1910f55e7a83336b6da80eb159dcec89a2` |

These are source starting points, not revisions locked for every future sync. Use `repo manifest -r` to produce a revision-locked release manifest.
