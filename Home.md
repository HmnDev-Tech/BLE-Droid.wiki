# BLE-Droid wiki

Android BLE advertisement spam and detection tool. Kotlin, Jetpack Compose, Material 3 Expressive.

**Version:** 1.5.0 · **Min SDK:** 26 (Android 8.0) · **Target SDK:** 36 · **License:** MIT

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install, permissions, first run, usage |
| [Building and Signing](Building-and-Signing) | Local build, debug/release APKs, signing keys, CI artifacts |
| [Troubleshooting](Troubleshooting) | Advertiser failures, scan problems, permission errors |
| [Architecture](Architecture) | Module layout, engine, generators, UI |
| [Contributing](Contributing) | Issue and PR rules, discussion categories, commit style |

## Project links

- **Issues:** https://github.com/HmnDev-Tech/BLE-Droid/issues
- **Discussions:** https://github.com/HmnDev-Tech/BLE-Droid/discussions
- **Actions (APK builds):** https://github.com/HmnDev-Tech/BLE-Droid/actions
- **Security policy:** [SECURITY.md](https://github.com/HmnDev-Tech/BLE-Droid/blob/main/SECURITY.md)

## What it does

Broadcasts crafted Bluetooth Low Energy advertisements that trigger pairing/assistant
popups on nearby devices, and scans/classifies incoming BLE spam.

| Protocol | Target | Payload |
|---|---|---|
| Google Fast Pair | Android | Service data `0xFE2C`, 550+ real model IDs |
| Apple Continuity — device popup | iOS/macOS | Manufacturer data `0x004C`, type `0x07` |
| Apple Continuity — action modal | iOS/macOS | Manufacturer data `0x004C`, type `0x0F` |
| Samsung Easy Setup | Samsung phones/watches | Manufacturer data `0x0075` |
| Windows Swift Pair | Windows 10/11 | Manufacturer data `0x0006` |
| Lovespouse | IoT toys | Manufacturer data `0x00FF`, play/stop commands |
| Mix All | all of the above | interleaved, shuffleable |

Tools: **Custom BLE** (arbitrary Service/Manufacturer Data from hex) and **Spam Radar**
(live scan classifying advertisements, RSSI, MAC, raw payload, up to 100 devices).

## Legal

Authorized testing and research only. Broadcasting unsolicited advertisements may be
restricted by local law. You are responsible for how you use this software.
