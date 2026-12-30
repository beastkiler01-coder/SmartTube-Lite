# SmartTube Lite (v33.07-lite)

Lightweight, no-animation custom build of open-source [SmartTube](https://github.com/yuliskov/SmartTube) (`stfdroid` flavor, `app.smarttube.fdroid`, Android 5.0+ / API 21+).

## Direct APK Downloads

- **Most Android TVs, Fire TV Sticks, Mi Box (`armeabi-v7a`, 14.0 MB):**
  [Download SmartTubeLite_fdroid_33.07-lite_armeabi-v7a.apk](https://github.com/beastkiler01-coder/SmartTube-Lite/raw/main/SmartTubeLite_fdroid_33.07-lite_armeabi-v7a.apk)
  - SHA-256: `cee82e46d8e64825a263145966a37e74f70821ac8fc226a53a68a54594011bc4`

- **Newer 64-bit Android TV / Google TV (`arm64-v8a`, 15.3 MB):**
  [Download SmartTubeLite_fdroid_33.07-lite_arm64-v8a.apk](https://github.com/beastkiler01-coder/SmartTube-Lite/raw/main/SmartTubeLite_fdroid_33.07-lite_arm64-v8a.apk)
  - SHA-256: `5d9f67f34fbff2aabc54215fb79bbc91f7cc0a925a1a7b866c23ea779294ae0f`

## Changes
- **Compact size (14–15 MB):** R8 minification + resource shrinking, English-only resources (`resConfigs "en"`), per-ABI splits, omitted `libcronet*.so` and `libconscrypt_jni.so` (kept `libj2v8.so` for YouTube JS signature/PoToken challenges).
- **No animations:** Disabled focused card zoom (`ZOOM_FACTOR_NONE`), set Leanback zoom/scale to `100%`/`1.0`, zeroed Leanback animation/transition durations (`0` ms), disabled card marquee auto-scroll, and kept previews & player UI animations off.
- **Network fixes:** Default playback data source switched to OkHttp (`CronetManager` disabled), explicit `retryOnConnectionFailure(true)`, 15s connect timeout, IPv4-first `PublicDnsResolver` with 3s timeout and no blocking ICMP `isReachable()` probe.
- **Clean YouTube TV-style UI & ad-free defaults:** `DarkGrey OLED` theme (`#0F0F0F` background, `#1F1F1F` cards, red progress bar, white focus ring), static 2-line titles, built-in ad-blocking and SponsorBlock enabled by default.

## Install Notes
- Signed with a custom release key (APK Signature Scheme v1 & v2 verified). If official SmartTube F-Droid (`app.smarttube.fdroid`) is already installed, uninstall it first.
- R8 minification is enabled and this build has not been runtime-tested on a physical TV device yet.
