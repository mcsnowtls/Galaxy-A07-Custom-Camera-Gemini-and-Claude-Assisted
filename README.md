# HelioRaw (Android Camera2 + NDK NEON + GLES 3.2)

Minimalistic computational camera app engineered specifically for the **Samsung Galaxy A07 4G** / **MediaTek Helio G99 (MT6789V/CD)** spec:
- **Camera 0**: 12.5 MP binned `4080x3072` `RAW_SENSOR` (`GRBG`), f/1.8, ISO 25-12800, Camera2 `LEVEL_3` (`full(3)`)
- **CPU / GPU**: `2x Cortex-A76 + 6x Cortex-A55` (`arm64-v8a` NEON + `fp16` + `dotprod`), **Mali-G57 MC2** (OpenGL ES 3.2)
- **Hardware Realities Handled**: No OIS and no hardware gyroscope -> pyramid block-matching alignment in HDR+ and tripod-friendly frame stacking for 30s / 1:00 / 1:30 exposures.

## Build Requirements (2026)
- Android Studio supporting AGP `9.1.1`
- JDK `17`
- Android SDK `36` (`Build Tools 36.0.0`)
- Android NDK `28.2.13676358` + CMake `3.22.1`
- Note: AGP 9.x uses built-in Kotlin (`org.jetbrains.kotlin.android` is intentionally omitted).

## Modes & Controls
1. **HDR+** - Burst of 7 underexposed `RAW_SENSOR` frames, 4-level Gaussian pyramid tile alignment in C++ NEON (`arm_neon.h`), noise-aware temporal merge (preserves GRBG Bayer parity), bilateral local tone mapping, saves **both** merged DNG + JPEG to `DCIM/HelioRaw`.
2. **RAW** - Unprocessed 12.5 MP DNG via `DngCreator` with `STATISTICS_LENS_SHADING_MAP_MODE_ON`.
3. **VIDEO** - 1080p 30/60 fps `H.265` (80 Mbps VBR default, auto-upgrades to `HEVCProfileMain10` / `HLG10` if HAL exposes 10-bit capability), `EDGE_MODE_OFF` (no sharpening), `NOISE_REDUCTION_MODE_OFF` (toggleable), GLSL ES 3.20 float-precision `HelioLog` shaping + TPDF de-banding dither before encode, plus preview-only `LUT` / `PEAK` / `ZEBRA`.
4. **LONG EXP (`30s` / `1:00` / `1:30`)** - Reads `SENSOR_INFO_EXPOSURE_TIME_RANGE.upper` at runtime, locks ISO low, stacks sub-frames in a 32-bit float Bayer accumulator (`MEAN` for silky water/night sky, `TRAILS` for light trails), applies Bayer hot-pixel suppression, outputs 16-bit DNG.

## Build & Verify on Device
1. Unzip `HelioRaw-Android.zip` and open `HelioRaw` in Android Studio.
2. Sync Gradle (`gradle-9.3.1` wrapper downloads automatically) and confirm NDK `28.2.13676358` is installed via SDK Manager.
3. Connect the Galaxy A07 via USB debugging and click **Run**.
4. Tap **HAL** in the top bar on first launch to inspect the exact `SENSOR_INFO_EXPOSURE_TIME_RANGE`, `EDGE_MODE_OFF`, `HLG10`, and `MediaCodec` bitrate caps exposed by Samsung's One UI HAL.
