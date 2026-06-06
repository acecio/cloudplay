# CloudPlay v3.3 — Decompiled Source Repository

## App Overview
- **Package**: `com.cloudplay.app`
- **App Name**: CloudPlay
- **Version**: 3.3 (backup)
- **Target SDK**: 35 (Android 15)
- **Architecture**: Kotlin/Java + Native (C/C++) via JNI

---

## Architecture

### Activities
| Class | Description |
|-------|-------------|
| `MainActivity` | Entry point. Fetches main URL via `UrlProvider`, shows platform list |
| `ChannelListActivity` | Loads & displays channels from a `platform_url`; supports M3U and JSON |
| `PlayerActivity` | Plays streams using **ExoPlayer / Media3** with PiP support |
| `FavoritesActivity` | Manages user's favorite channels |

### Utilities
| Class | Description |
|-------|-------------|
| `UrlProvider` | **Native (JNI)** — loads `libcloudplay.so` to return the main server URL and Telegram URL |
| `KeyProvider` | **Native (JNI)** — returns a Base64-encoded AES key from `libcloudplay.so` |
| `AESUtil` | Decrypts content using **AES/CBC/PKCS5Padding**; key is derived by SHA-256 hashing `KeyProvider.k()` + a salt |

---

## Streaming Mechanism

### 1. URL Resolution (Native / Obfuscated)
The primary server URL is **not hardcoded** in the Dalvik bytecode. It is retrieved at runtime via:
```
UrlProvider.getMainUrl(context)  →  nativeGetMainUrl(context)  →  libcloudplay.so
```
The native library (`libcloudplay.so`) embeds or computes the real base URL. The Telegram URL is derived from it by replacing `/app.php` with `/`.

### 2. Platform List Fetch
`MainActivity.v()` fetches from `<mainUrl>` with an HTTP `GET`, sending a custom header:
```
X-Package: com.cloudplay.app
```
The response is a JSON array of platform objects (channel sources).

### 3. Channel List Fetch
`ChannelListActivity` receives a `platform_url` via Intent extra `"platform_url"`. It fetches that URL and parses the response as either:

**Format A — JSON array / JSON object with `"streams"` key:**
```json
{
  "streams": [
    { "name": "...", "logo": "...", "group": "...", "language": "...", "type": "...", ... }
  ]
}
```

**Format B — M3U playlist (`#EXTINF` format):**
```
#EXTINF:-1 tvg-logo="..." group-title="..." tvg-language="...",Channel Name
http://stream.url/live.m3u8
```
Fields extracted per entry: `name`, `logo`, `group`, `language`, `raw_m3u_block`.

### 4. Decryption (Optional)
Some stream metadata may be AES-encrypted. `AESUtil.d(ciphertext_b64, iv_b64, salt)`:
1. Base64-decodes ciphertext and IV
2. Derives key = `SHA-256( Base64Decode(KeyProvider.k()) + salt.getBytes(UTF-8) )`
3. Decrypts with `AES/CBC/PKCS5Padding`
4. Zeroes out key/IV bytes after use

### 5. Playback
`PlayerActivity` receives the stream JSON object via Intent and plays using **AndroidX Media3 / ExoPlayer**. Supported formats:
- HLS (`.m3u8`)
- MPEG-DASH (`.mpd`)
- RTMP (via ExoPlayer RTMP extension — with a warning if extension is absent)
- Progressive HTTP streams

Cleartext HTTP is **explicitly allowed** (`android:usesCleartextTraffic="true"` and `<base-config cleartextTrafficPermitted="true"/>`).

---

## Streaming URL Summary

| URL | Source | Notes |
|-----|--------|-------|
| Main API base URL | `libcloudplay.so` (native) | Hidden in `.so`; returned by `nativeGetMainUrl()` |
| Telegram URL | Derived from main URL | Replace `/app.php` with `/` |
| Platform/channel URLs | Returned by main API | JSON array of platform objects |
| Individual stream URLs | Per-channel JSON or M3U | HTTP/HTTPS/RTMP/HLS/DASH |
| Placeholder in DEX | `https://default.url` | Fallback / placeholder only |
| Firebase Analytics | `https://app-measurement.com/a` | Analytics only |

> **Note**: Actual live stream URLs are not hardcoded in the APK. They are dynamically fetched from the backend server whose address is stored in `libcloudplay.so`.

---

## Native Libraries
| File | Purpose |
|------|---------|
| `libcloudplay.so` | Custom native lib: provides `nativeGetMainUrl()` and `k()` (AES key) |
| `libffmpegJNI.so` | FFmpeg JNI bindings for media decoding |

Available for: `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`

---

## Permissions
- `INTERNET` — network access
- `ACCESS_NETWORK_STATE` — connectivity check
- `WAKE_LOCK` — keep screen on during playback
- `com.google.android.gms.permission.AD_ID` — advertising ID (Firebase)

## Third-Party SDKs
- **AndroidX Media3 / ExoPlayer** — video playback (HLS, DASH, RTMP)
- **OkHttp3** — HTTP networking
- **Firebase Analytics** — usage analytics
- **Firebase Installations** — device identification
- **Google Play Services** — ad ID
- **Kotlin Coroutines** — async operations
- **Material Components** — UI

---

## Repository Structure
```
app/src/main/
├── AndroidManifest.xml
├── java/com/cloudplay/app/
│   ├── MainActivity.smali
│   ├── ChannelListActivity.smali
│   ├── FavoritesActivity.smali
│   ├── UrlProvider.smali
│   ├── player_material/
│   │   └── PlayerActivity.smali
│   └── utils/
│       ├── AESUtil.smali
│       └── KeyProvider.smali
├── lib/
│   ├── arm64-v8a/   (libcloudplay.so, libffmpegJNI.so)
│   ├── armeabi-v7a/
│   ├── x86/
│   └── x86_64/
└── res/
    ├── values/strings.xml
    └── xml/network_security_config.xml
```
