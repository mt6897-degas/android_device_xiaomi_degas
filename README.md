# Device tree for Xiaomi 14T (degas) — Evolution X A17 (Android 17)

Evolution X (`cnb`, Android 17 / `cp2a`) device tree for the Xiaomi 14T,
codename `degas` (MediaTek Dimensity 8300-Ultra, MT6897).

| Basic     | Spec sheet                                                      |
| --------- | --------------------------------------------------------------- |
| SoC       | MediaTek Dimensity 8300-Ultra (MT6897)                          |
| GPU       | Mali-G615 MC6                                                   |
| Display   | 6.67" AMOLED, 1220x2712, 144 Hz                                 |
| ROM       | Evolution X (`cnb`, Android 17 / `cp2a`)                        |
| Base FW   | HyperOS `OS3.0.306.0.WNEEUXM` (EEA, GKI 6.1.157, SPL 2026-08-01) |

## Syncing Sources

```sh
mkdir -p evox-a17 && cd evox-a17
repo init -u https://github.com/Evolution-X/manifest -b cnb --git-lfs
mkdir -p .repo/local_manifests
cp device/xiaomi/degas/evox/degas-evox-a17.xml .repo/local_manifests/
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

Alternatively, let `evolution.dependencies` resolve the dependencies
automatically after cloning this tree into `device/xiaomi/degas`.

## Applying Out-of-Tree Hardware Patches

Apply the required Evolution X A17 hardware patches after every `repo sync`
(see [patches/README.md](patches/README.md) for the full list):

```sh
./device/xiaomi/degas/patches/apply-patches.sh --apply "$PWD"
```

## Extracting Proprietary Blobs

`extract-files.py` targets `OS3.0.306.0.WNEEUXM` with full Android 17
compatibility fixups built in:
- **Safe OTA defaults:** `add_firmware_proprietary_file=False` and zero
  brickable bootloader images (`preloader_raw`, `lk`, `logo`) in
  `proprietary-firmware.txt`.
- **KeyMint V3 split:** 64 KiB-aligned VNDK v34 `libbase-v34.so` extracted
  into `vendor/xiaomi/degas` alongside `libkeymint_V3.so` and RKP helpers.
- **Codec2 HIDL `-v34` split + DMA-BUF fixup:** `tools/codec2_compat.py`
  patches MTK Codec2 non-ION DMA-BUF handling cleanly and idempotently.
- **AudioTrack A17 compat:** `tools/libsink_compat.py` paired with in-tree
  `compat/audiotrack` (`libaudiotrack_degas_shim`).
- **67W HyperCharge preservation:** `tools/hypercharge_compat.py` +
  deterministic AES-128-CBC `thermal-nolimits.conf` patch in `extract-files.py`.
- **IMS receivers & `<uses-library>`:** deterministic `blob-patches/ImsService/`
  patches (`ReceiverCompat` + 7 MediaTek `<uses-library>` XML declarations).
- **Conditional Face Unlock HAL:** `proprietary-files-face.txt` guarded by
  `TARGET_PROVIDES_FACE_UNLOCK_HAL=true`.

```sh
cd device/xiaomi/degas
./extract-files.py <path-to-OS3.0.306.0.WNEEUXM-dump>
```

## Building

```sh
source build/envsetup.sh
lunch lineage_degas-bp2a-userdebug
m evolution
```

`BoardConfig.mk` and `device.mk` guard `vendor/xiaomi/degas` and optional
add-ons with `-include` / `inherit-product-if-exists` so Phase 1
(`m vendorbootimage`) also builds cleanly before proprietary blobs are
extracted.

Key Evolution X product flags in `lineage_degas.mk`:
- `WITH_GMS := true` (set before `device.mk` so VABC + EROFS activates cleanly)
- `TARGET_PROVIDES_FACE_UNLOCK_HAL := true` (uses Xiaomi hardware `mifaced` HAL)
- `EVO_BUILD_TYPE := Unofficial`
- `TARGET_USES_PICO_GAPPS := true`
- `DEGAS_DOLBY_VISION := false` until A17 Dolby Codec2 `-v34` ABI is audited.

## Validation

Run the offline 12-stage tree validator and unit tests from `device/xiaomi/degas`:

```sh
python3 tools/validate-tree.py --strict --official --profile evox-a17
python3 -m unittest discover -s tools/tests -v
```

## Credits

- Based on `mt6897-devs/device_xiaomi_duchamp` and
  `Evolution-X-Devices/device_xiaomi_duchamp` (`cnb`), same MT6897 platform.
- Degas bring-up and Evolution X Android 17 adaptation by `@saiquer`.

## License

[Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attribution
and stock-extracted configuration details.
