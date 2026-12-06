<p align="center">
  <img src="assets/Metro%202033%20Redux%20ICO%20by%20NC831.png" alt="Metro 2033" width="450" />
</p>

# Metro 2033 Android — English Edition

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84)
![Architecture](https://img.shields.io/badge/Architecture-ARM64-blue)
![Graphics](https://img.shields.io/badge/Graphics-Vulkan-red)
![Status](https://img.shields.io/badge/Status-Experimental-orange)

An unofficial English-language modification of the **Metro Mobile** Android port of the original **Metro 2033 (2010)**.

The POPEYEPLAY edition focuses on English localization and an accessible Android gameplay experience. The original Android engine and rendering libraries are preserved; this is an unofficial modification of the upstream port.

**YouTube:** [PopeyeP1ay](https://www.youtube.com/@popeyep1ay)

## Download

See the [Releases page](https://github.com/PopeyeP1ay/Metro-2033-Android-English/releases) for available APK builds.

**Tested build:** `Metro2033-English-V3.apk` (~176 MB).

**V4 update:** `Metro2033-English-V4.apk` is the next build. Installation, gameplay and release availability for V4 have not yet been confirmed. Check Releases for published builds.

Original PC game files are **not included**. A legally owned, compatible copy of the original Metro 2033 is required. Redistribution of the modified third-party APK is subject to the original developers' permission and applicable licenses.

## Features

- English launcher text and main menu artwork.
- Corrected application name: Metro 2033.
- English-friendly launcher interface.
- English voice and text language defaults.
- Original ARM64 recompiled engine and DXVK Vulkan renderer preserved.
- Touchscreen gameplay and configurable graphics settings inherited from Metro Mobile.

## Tested performance (V3)

| Item | Result |
| --- | --- |
| Device | HONOR X6c (NIC-LX2) |
| GPU | Mali-G52 MC2 |
| Graphics API | Vulkan (system driver) |
| Game data | Original Metro 2033 GOG PC files |
| Gameplay | Character movement and gameplay reached |
| Observed performance | Approximately 20–30 FPS, as reported during device testing |
| Full campaign | Not yet verified |

Performance depends on the device, graphics settings, game location and temperature. This is not a guaranteed FPS target or a compatibility claim for all Android devices.

## Snapdragon / Adreno devices — recommended for performance

Modern, higher-end Qualcomm Snapdragon devices with Adreno GPUs are expected to offer better performance than the tested Mali-G52 MC2 device, thanks to their generally stronger CPU and GPU hardware. Compatible Adreno devices may also benefit from the optional Mesa Turnip Vulkan driver, where supported by the launcher and GPU.

- **Recommended starting point:** Snapdragon 8-series devices with compatible Adreno GPUs.
- Start with the system Vulkan driver, then test a compatible Turnip driver if available.
- Begin at low graphics settings and increase resolution and quality gradually.
- Older or entry-level Snapdragon devices are not necessarily faster than Mali devices.

**Testing status:** Snapdragon performance has not yet been verified by POPEYEPLAY on this build. Higher FPS is expected on suitable hardware, but no specific frame rate or universal compatibility is guaranteed. The confirmed gameplay result remains approximately 20–30 FPS on the HONOR X6c (Mali-G52 MC2).

## Requirements

- Android device with ARM64 (arm64-v8a) support.
- Compatible Vulkan-capable GPU and driver.
- Sufficient RAM and free internal storage.
- Original Metro 2033 (2010) PC game data. The tested GOG installation was approximately 7.4 GiB.
- Allow additional storage for the APK, temporary files and saves.

The minimum Android version, other devices, offline functionality and other PC editions have not been comprehensively tested. Metro 2033 Redux is not the tested game-data version.

## Installation

1. Obtain the original PC game files from your own legally owned installation.
2. Create a folder called `Metro2033` in your Android internal shared storage.
3. Copy the game files into that folder, keeping the original file names and directory structure.
4. Install an available APK build from an authorized source. Android may require permission to install apps from that source.
5. Open Metro 2033 and use the launcher to select the game folder. Grant the requested folder access.
6. Open Settings and choose the system Vulkan driver, minimum graphics quality and a low resolution for your first test.
7. Set voice and text language to English if necessary.
8. Press PLAY to launch the game.

### Example game folder

```text
Internal Storage/
└── Metro2033/
    ├── content.vfi
    ├── content.upk0
    ├── content.upk1
    ├── content.upk2
    ├── content.upk3
    ├── content.vfs0
    ├── textures.vfs0
    ├── textures.vfs1
    ├── sounds.us.vfs0
    ├── videos.vfs0
    ├── user.cfg
    └── ... remaining original files
```

This is an illustrative directory listing, not a complete archive manifest. Do not mix archives from different game installations. No OBB conversion was required in the tested launcher setup.

## Recommended starting settings

| Setting | Recommendation |
| --- | --- |
| Vulkan driver | System driver, particularly on Mali GPUs |
| Graphics quality | Minimum |
| Resolution | Lowest available initially |
| Advanced physics | Off |
| Motion blur | Off |
| VSync | Off for initial performance testing |
| Voice language | English |
| Text language | English |

Increase the settings gradually if the game is stable. Turnip is designed for compatible Adreno GPUs, not the tested Mali GPU.

## Troubleshooting

- **Game folder not detected:** Select the folder containing the actual archives, not its parent. Check that the transfer completed and grant folder access again.
- **Game text or audio in Russian:** Check the voice and text language options in the launcher. The English configuration uses `lang_sound us` and `lang_text us`. Verify the English audio archives are present.
- **Low FPS or crashes:** Start at minimum settings, reduce resolution and use the system Vulkan driver. Avoid overheating.
- **Installation conflict:** This modification uses a different signing certificate from upstream. Android may reject an in-place update. Back up saves and settings before considering removal of another build.
- **Unexpected behavior:** Record the device model, Android version, GPU, graphics settings, game edition, reproduction steps and relevant logs. Remove private information before sharing logs.

## V3 build verification

The V3 APK was rebuilt and signed locally. Build verification confirmed that 12 native libraries/startup assets were byte-identical to the original APK. The installed APK was pulled back from the test phone and verified against the signed build. The checksum below applies only to the tested V3 build, not V4.

SHA-256 of the tested V3 APK:

```text
7b4142782254233ab957d41853b4eb82031993bb18169e37b1556c8ee4fac7f0
```

A valid APK signature and matching hash identify the tested build; they do not independently establish that the third-party software is safe. Background network behavior and security have not been audited. Avoid entering payment information or personal credentials in untrusted builds.

## Credits and disclaimer

- **4A Games:** Original Metro 2033 game and engine.
- **Metro Mobile team:** Original Android port, recompiled runtime, launcher and touch-control implementation. Upstream project: https://metro-mobile.ru/
- **DXVK contributors:** Graphics translation technology.
- **POPEYEPLAY:** English localization, launcher adaptation, rebuilding and device testing. [YouTube channel](https://www.youtube.com/@popeyep1ay).

Cover artwork credit: NC831 (as identified in the supplied artwork filename). Redux branding in the artwork does not indicate support for Redux game files.

This project is unofficial and is not affiliated with or endorsed by the original game developers or publishers. All original software, artwork, trademarks and game assets belong to their respective rights holders. No ownership of the third-party engine or port is claimed. No license to redistribute upstream binaries or artwork is granted by this README.

**Experimental build:** actual gameplay was reached on the tested device, but complete campaign playability, long-term stability, offline behavior and broader hardware compatibility remain unverified.
