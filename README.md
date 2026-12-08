# SMTVPORT

An Android app that ports **Shin Megami Tensei V: Vengeance** (version 1.0.3) from your own game copy, on your phone, and plays it. It is built on [nx2Arm](https://github.com/zFitness/nx2Arm) 0.4.1-alpha06 and adds a simple three-step screen and a build pack that lets the 1.0.3 port finish on phones with 7-12 GB of memory.

**No game files, keys or firmware are included.** You need your own dump of the game, its update and DLC, plus your own `prod.keys` and firmware from your own Switch.

## Download

Get `SMTVPORT.apk` and the source zip from [Releases](../../releases).

## How to use

1. Install `SMTVPORT.apk` and run setup. Setup asks for storage access, your firmware .zip and your `prod.keys`.
2. **Game:** choose your `.xci` / `.nsp`. Keep the 1.0.3 update and the DLC in the same folder.
3. **Driver:** the phone's own driver is used by default. To use another one, tap **Load driver** and pick an AdrenoTools driver `.zip`, such as Turnip.
4. Tap **PORT**. The first port takes a while; you can leave the app while it runs. Then tap **PLAY**.

In the game, press **Back** (or a controller's Home/Menu key) to open the menu.

## Tested on

| Device | Result |
|---|---|
| Retroid Pocket 6 | Ports and plays at 60 fps (Turnip driver) |
| Galaxy Z Fold 8 | Ports and plays; currently runs at 30 fps (being looked into) |

## What's changed from nx2Arm

- A single home screen (game, driver, port/play) with an SMT V style and a background you can change. nx2Arm's full interface is not reachable.
- A bundled build pack for SMT V: Vengeance 1.0.3 (`assets/smtvport/smtv-buildpack.zip`): profile data and patched `shader_split.py`, `uepak.py` and `phone_port.py`, so the shader decode doesn't run out of memory on the phone.
- No driver ships in the APK: the phone's own is the default, and you load your own.
- No update check, no assistant handle and no on-screen menu button over the game.

## Building

The source zip is the full nx2Arm 0.4.1-alpha06 tree with the SMTVPORT changes. The Android app is in `android/`. Build it the way nx2Arm's own docs describe (`packaging/android-apk/build_assets.py` for the payload, then `./gradlew :app:assembleRelease` in `android/`, with `local.properties` pointing at your Android SDK).

## License

SMTVPORT is free software under the GNU General Public License v3.0 or later, as nx2Arm is. See [LICENSE](LICENSE), and `NOTICE.md` / `THIRD_PARTY_NOTICES.md` in the source zip.

Not affiliated with or endorsed by Atlus, Sega or Nintendo. Shin Megami Tensei is a trademark of Atlus. Only use games you own.
