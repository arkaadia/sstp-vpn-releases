# SSTP VPN Android Releases

Official public distribution repository for **SSTP VPN** Android signed APK releases.

## Latest Release

- **Version**: `1.5.0` (`android-v1.5.0`, `versionCode` `9`)
- **Release Page**: https://github.com/arkaadia/sstp-vpn-releases/releases/tag/android-v1.5.0
- **Direct APK Download**: [sstp-vpn-android-1.5.0.apk](https://github.com/arkaadia/sstp-vpn-releases/releases/download/android-v1.5.0/sstp-vpn-android-1.5.0.apk)
- **APK SHA-256**: `a36011f385f4a7270829052cc485c987cfeb283e46296df076791384a2480087`

## Contents

Each `android-v*` GitHub Release in this repository contains only verified build artifacts:

- `sstp-vpn-android-<version>.apk` — Signed Release APK (`applicationId`: `com.aistudio.sstpvpn.qknwrl`)
- `SHA256SUMS.txt` — SHA-256 checksum of the release APK
- `release-metadata.json` — Release version metadata (`versionName`, `versionCode`, `tag`, `channel`, `assetName`, `sha256`)

## Verification

All official Android APKs are signed with the permanent release certificate:

- **Signing Certificate SHA-256**: `87:FA:9B:18:06:FE:4D:8D:11:A3:75:6B:69:87:F6:0F:4D:B1:1B:53:59:2D:EE:A1:C6:FE:A7:E0:6A:EB:45:0D`

Verify locally before manual sideloading:

```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --print-certs sstp-vpn-android-*.apk
```
