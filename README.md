# LineageOS 16.0 (Android 9) for the Samsung Galaxy S3 mini (GT-I8190, "golden")

Unofficial build. **Release 1** - 2026-12-02

## What works
- Display, touch, brightness, screen on/off
- Wi-Fi (internet, browser / WebView)
- Sound (speaker, headphones), microphone, voice recording
- Camera: photos, flashlight, **video recording** (hardware H.264 encoder) and playback
- Sensors: auto-rotate, proximity, compass, gyroscope
- Internal storage, USB / adb
- Smooth UI and light games (e.g. Geometry Dash) once the phone has settled after boot

## Not working / known issues
- **No mobile network**: this is a Wi-Fi-only build. The modem never starts (it didn't on
  8.1 either) and could not be tested without a SIM card.
- SELinux is **permissive**.
- The first minutes after boot can be slow while Android optimizes apps.
- Low RAM (820 MB): for games, *Developer options -> Background process limit* helps.

## Installation
1. You need **TWRP** (tested with TWRP 3.0.2). The package works with old TWRP builds that
   report an empty device name.
2. Make a backup in TWRP.
3. Coming from another ROM: *Wipe -> Advanced wipe* Dalvik/ART cache, Cache, System, Data.
4. Flash `lineage-16.0-20261201-UNOFFICIAL-golden.zip` (check it against the `.sha256` file).
5. Optional: Android 9 ARM GApps (pico/nano recommended because of the small RAM).
6. Reboot. The first boot takes several minutes.

## Building from source
```
repo init -u https://github.com/LineageOS/android.git -b lineage-16.0
mkdir -p .repo/local_manifests
curl -L https://raw.githubusercontent.com/dpdlol11-design/golden-lineage-16.0/main/local_manifests/golden.xml \
     -o .repo/local_manifests/golden.xml
repo sync -c -j4
bash device/samsung/golden/patches-pie/apply_patches.sh
. build/envsetup.sh && lunch lineage_golden-userdebug && mka bacon
```
The proprietary Samsung/ST-Ericsson blobs (vendor/samsung/golden) are not included;
extract them from the stock firmware / an existing golden ROM.

## Source
- Device tree: https://github.com/dpdlol11-design/android_device_samsung_golden/tree/lineage-16.0-golden
- Kernel: https://github.com/dpdlol11-design/android_kernel_samsung_golden/tree/pie-golden
- All other source changes: `device/samsung/golden/patches-pie/`

## Credits
LineageOS, oguzbakir (golden device tree), 3liteking148 (golden kernel / cm-14.1 work),
and everyone who kept the S3 mini alive.
