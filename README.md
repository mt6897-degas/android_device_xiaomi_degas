# Xiaomi 14T (`degas`) — AxionOS 2.9

Official AxionOS 2.9 (Android 16) device tree for Xiaomi 14T (`degas`, MediaTek Dimensity 8300-Ultra / MT6897).

| Hardware | Specification |
| --- | --- |
| SoC | MediaTek Dimensity 8300-Ultra (`MT6897`) |
| GPU | Arm Mali-G615 MC6 |
| Display | 6.67-inch AMOLED, 1220 x 2712, 60/90/120/144 Hz, HBM |
| Battery | 5000 mAh, 67W fast charging |
| Connectivity | Wi-Fi 6E (`gen4m`), Bluetooth 5.4 (LE Audio), NFC (`SN220U`), eSIM (`eUICC`/`MEP`) |
| Stock base | `OS3.0.4.0.WNEMIXM` (Android 16) |

## Repository Structure & Zero Out-of-Tree Patches

This branch is designed to build cleanly against upstream AxionOS 2.9 with **zero out-of-tree source patches**:

- **`lineage.dependencies`**: Standard upstream `roomservice.py` dependencies (`LineageOS/android_hardware_mediatek`, `LineageOS/android_hardware_xiaomi`, `LineageOS/android_device_mediatek_sepolicy_vndr` on `lineage-23.2`).
- **`axion/degas.xml`**: Self-contained public local manifest syncing `device/xiaomi/degas` (`axion-2.9`), `device/xiaomi/degas-kernel` (`lineage-23.2`), `vendor/xiaomi/degas` (`lineage-23.2`), and the upstream LineageOS hardware/SELinux repositories.
- **No `patches/` directory required**: Audio HAL overrides (`android.hardware.audio.service.degas`), MediaTek `<uses-library>` permissions + `blob-patches/ImsService`, deterministic extract-time `thermal-nolimits.conf` generation, and AxionOS root configs (`ax_init_degas.rc`, `ax_kernel_manager.xml`, `ax_perf_thermal.xml`) eliminate all legacy ROM patches and `BUILD_BROKEN_*` flags.

## Building AxionOS 2.9

Run the commands below from your AxionOS 2.9 source checkout root:

1. Sync device, kernel, vendor, and upstream hardware repositories using `axion/degas.xml`:

   ```sh
   mkdir -p .repo/local_manifests
   cp device/xiaomi/degas/axion/degas.xml .repo/local_manifests/degas.xml
   repo sync -c --no-clone-bundle --no-tags
   ```

   To regenerate `vendor/xiaomi/degas` directly from a stock `OS3.0.4.0.WNEMIXM` dump instead:

   ```sh
   device/xiaomi/degas/extract-files.py <stock-dump-dir>
   ```

2. Run the offline 12-stage validator and unit tests (also enforced automatically in GitHub Actions via `.github/workflows/validate.yml`):

   ```sh
   python3 device/xiaomi/degas/tools/validate-tree.py --root device/xiaomi/degas --strict --official --profile axion-2.9
   python3 -m unittest discover -s device/xiaomi/degas/tools/tests -v
   ```

3. Configure and build (no source patches to apply):

   ```sh
   source build/envsetup.sh
   axion degas userdebug
   ax -b
   ```

## Included Device Features (`XiaomiParts`)

- **Display**: Adaptive AOD brightness (Automatic ambient-light hysteresis, High 60 nits, Low 5 nits) with `DOZE_SUSPEND` support, plus True Tone ambient color temperature adaptation.
- **Thermal**: Global `mi_thermald` profile selector (baseline Performance `sconfig=6`, Balanced, Gaming, Default), Per-App Thermal Profiles, Smart Charging thermal override, and Quick Settings tile.
- **Touch**: High touch polling rate toggle + Quick Settings tile, dual Goodix/FocalTech touch support, and hardware Game Mode touch tuning sliders.
- **Audio**: 30-second built-in speaker dust/moisture cleaner with external headset safety guard.

## Credits and License

Original `degas` device tree by [Mikhail Mlhcnn (Advnirr)](https://github.com/Advnirr) / [Degas Developers](https://github.com/degas-developers/android_device_xiaomi_degas), derived from the [mt6897-devs duchamp tree](https://github.com/mt6897-devs/device_xiaomi_duchamp). Thanks to LineageOS, AxionOS, and all contributors.

Copyright (C) 2025-2026 The LineageOS Project. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for full licensing and attribution details.
