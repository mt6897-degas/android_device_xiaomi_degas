# Out-of-tree patches — Evolution X A17 (`cnb`, Android 17)

All **10 active hardware patches** in this directory target Evolution X `cnb`
(`android-17.0.0_r1` / `lineage-24.0`) for Xiaomi 14T (`degas`, MT6897).
Because `repo sync` resets local modifications, re-apply them after syncing
using `patches/apply-patches.sh` from your ROM source root:

```sh
# Apply all patches
./device/xiaomi/degas/patches/apply-patches.sh --apply "$PWD"

# Check status without modifying repositories
./device/xiaomi/degas/patches/apply-patches.sh --status "$PWD"

# Revert all patches cleanly
./device/xiaomi/degas/patches/apply-patches.sh --revert "$PWD"
```

## Eliminated / No Longer Needed

- **`hardware/mediatek` audio service collision:** resolved cleanly in-tree by
  renaming the binary to `android.hardware.audio.service.degas` with
  `overrides: ["android.hardware.audio.service.mediatek"]`.
- **`device/mediatek/sepolicy_vndr` Type-C genfscon:** resolved by tracking
  upstream `LineageOS/android_device_mediatek_sepolicy_vndr @ lineage-24.0`
  and removing duplicate `sysfs_wakeup` entries from `sepolicy/vendor/genfs_contexts`.
- **`build/soong` boot jar allowlist:** eliminated by migrating MediaTek
  telephony/IMS jars to `<uses-library>` XML permissions in `configs/permissions/`.
- **`frameworks/base` BatteryStats charge-time workaround:** superseded by
  sanitizing MTK gauge readings inside `health/Health.cpp`.
- **`packages/apps/Launcher3` drag blur patch:** no longer required with full
  Vulkan HWUI + RenderEngine (`TARGET_USES_VULKAN := true`, `skiavk`) and
  calibrated PowerHAL `EXPENSIVE_RENDERING` floors.

## Active Evolution X A17 Patches (10 total)

| Patch | Target repo | Why |
| --- | --- | --- |
| `external_wpa_supplicant_8/0001-nl80211-do-not-advertise-WPA_VERSION_3-for-SAE-on-MTK-gen4m.patch` | `external/wpa_supplicant_8` | Guards `NL80211_WPA_VERSION_3` behind `CONFIG_DRIVER_NL80211_MTK` (`board_wlan_mtk_gen4m` in `BoardConfig.mk`) so MTK `gen4m` accepts WPA3/SAE APs. |
| `frameworks_base/0003-udfps-hold-refresh-rate-while-overlay-shown.patch` | `frameworks/base` | Adds `config_udfpsRefreshRate` (set to `120` in `DegasUdfpsRefreshRateOverlay`) and holds the provider reference (`mHeldDisplayMode`) for the UDFPS overlay lifetime so local HBM never full-screen flashes on touch and never leaks display mode handles. |
| `frameworks_base/0004-RecentsTransitionHandler-consume-unchanged-home-changes.patch` | `frameworks/base` | Consumes stationary/unchanged home task transitions during recents animations to prevent home-surface flicker and stalled recents transitions on Android 17. |
| `frameworks_native/0001-Scheduler-do-not-resync-hw-vsync-on-a-powered-off-display.patch` | `frameworks/native` | Avoids re-enabling hardware VSYNC confirmation while the panel is powered off. |
| `frameworks_native/0002-SurfaceFlinger-do-not-mode-set-a-powered-off-display.patch` | `frameworks/native` | Drops mode-set requests when `!display->isPoweredOn()` to prevent MTK composer's ~143/s screen-off VSYNC storm. |
| `frameworks_native/0003-OutputLayer-force-client-composition-for-non-protected-HDR.patch` | `frameworks/native` | Routes non-protected HLG/PQ10 layers to RenderEngine (GPU) while keeping UI, SDR video, and protected DRM content on HWC/MML, avoiding MTK `mmlpq` SDR-mode black frames. |
| `frameworks_opt_telephony/0001-UiccPort-set-isEs10-for-ISD-R-logical-channel-APDUs.patch` | `frameworks/opt/telephony` | Marks ISD-R logical channel APDUs (`A0000005591010*`) with `isEs10` and injects MEP-A1 `targetPort` tag `0x82` for eSIM profile operations. |
| `hardware_mediatek/0002-usb-gadget-do-not-link-nonexistent-mass_storage-on-mtp.patch` | `hardware/mediatek` | Stops MTK USB Gadget HAL from linking nonexistent `mass_storage.0` ConfigFS function during MTP activation. |
| `packages_apps_Settings/0001-settings-subscription-network-selection.patch` | `packages/apps/Settings` | Uses per-`subId` CarrierConfig in `isTdscdmaSupported()` and selects `NETWORK_MODE_LTE_GSM_WCDMA` on GSM SIMs so `mtkfusionrild` accepts user network mode writes cleanly. |
| `packages_apps_Settings/0002-FingerprintEnrollEnrolling-keep-skip-button-off-low-udfps.patch` | `packages/apps/Settings` | Keeps the GLIF Expressive footer skip button start-aligned and clear of `degas`'s low-positioned optical UDFPS sensor during enrollment. |
