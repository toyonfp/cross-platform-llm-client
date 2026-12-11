# PrivateLM — security-hardened fork

> **This is an unofficial fork of [orailnoor/cross-platform-llm-client](https://github.com/orailnoor/cross-platform-llm-client).**
> All credit for PrivateLM goes to the original authors. This fork exists to share a set of
> privacy and security fixes so anyone can use them, and so they can be offered back upstream.

**Download:** [latest hardened APK](https://github.com/toyonfp/cross-platform-llm-client/releases/latest)
(Android; `arm64-v8a` for most phones). Uninstall the original app first — this build is signed with a different key.

## Why this fork exists

A source-code review of PrivateLM 1.0.7 (commit `8a5f3b0`) found no malware or backdoors, but it did find
privacy and security gaps. This fork fixes them:

| Area | Original 1.0.7 | This fork |
| --- | --- | --- |
| Crash reports to Google Firebase | Always on, no setting, not disclosed | **Off by default**, with a switch in Settings |
| Chats, settings and API keys on disk | Stored unencrypted | **AES-256 encrypted**, key held in Android Keystore / iOS Keychain |
| Android cloud backup of app data | Allowed | **Disabled** (also excluded from device transfer) |
| Phone Cluster worker port | Open to anyone on the Wi-Fi, no authentication | Accepts **private-network addresses only** and locks to the first master that connects |
| In-app updates | Trusted without a checksum | APK must match GitHub's **SHA-256 digest** |
| Local API server | No key needed in local mode | **Key required by default** |
| Permissions | All-files access, starts itself at boot | Both **removed** |
| PDF / Word attachments | No size limits | Oversized and "zip bomb" files are refused |
| iOS network policy | Any unencrypted HTTP allowed | Unencrypted HTTP on local networks only |

Unused code and packages (Firebase Messaging, an in-app WebView, a disabled command runner) were also removed.

## What to know before you rely on it

- **Not a professional audit.** The review and the fixes were done with AI assistance (Claude) and checked by
  compiling, not by an independent security firm.
- **Lightly tested.** The app builds and all code compiles, but the changes have had little testing on real
  devices. Please report problems in this fork's Issues.
- **Cluster mode is still for trusted networks only.** The address filter raises the bar; it is not
  authentication. Someone on the same network could fake the master's address.
- **Prebuilt image-generation libraries** (about 110 MB of `.so` files from upstream) could not be reviewed.
- **Update prompts.** The in-app updater still checks the original project's releases. Those are signed with a
  different key and will not install over this build — get updates from this fork's Releases page instead.
- **Different signing key.** You cannot update from the original app to this one, or back, without uninstalling.

## How this fork is organised

- `main` holds the original code, plus two additions: `privatelm-security-hardening.patch` (every change, in
  one reviewable file) and `.github/workflows/` (the build).
- The **Apply patch and build hardened APK** workflow checks out the original commit, applies the patch and
  builds the APKs on GitHub's servers, so anyone can read exactly what changed and rebuild it themselves.
- Releases are published from those builds, with SHA-256 checksums.

Licensed under MIT, the same as the original. The original README follows, updated where the hardened build behaves differently.

---

# PrivateLM

[![Live Web App](https://img.shields.io/badge/Live_Demo-Try_Web_App-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://ai-chat-orailnoor.web.app/)

A production-ready, cross-platform AI chat client built with Flutter. It unifies local on-device LLM inference (Android) with cloud API access, giving users full control over how their models run.

![Image generation tested on Moto G71 (Snapdragon), Oneplus 10r (Mediatek), Pixel 6A (Tensor), Poco F1 (Snapdragon), Samsung s23 (Snapdragon) 4 steps fast](PrivateLM.png)
_Image generation tested on Moto G71 (Snapdragon), Oneplus 10r (Mediatek), Pixel 6A (Tensor), Poco F1 (Snapdragon), Samsung s23 (Snapdragon) 4 steps fast_

![Generated on pixel 6 with 20 step](IMG_2390.png)
_Generated on pixel 6 with 20 step_

---

## What It Does

- **Local Inference on Android** — Download and run GGUF models directly on your phone using GPU-accelerated inference (Vulkan). No internet required after download.
- **Cloud API Fallback** — Seamlessly switch to OpenAI, Anthropic, Google Gemini, or Kimi (Moonshot AI) when you need more power or are on unsupported platforms.
- **Multimodal Chat** — Send text and images in conversations. Vision support works with both local models (Qwen2-VL) and cloud providers.
- **Persistent Sessions** — All chats and settings are stored locally in AES-256 encrypted Hive boxes (key held in Android Keystore / iOS Keychain) and are excluded from cloud backup. Chat content leaves your device only if you explicitly choose cloud mode.
- **Background Services** — Firebase Cloud Messaging integration for push updates and background task handling.
- **Smart Auto-Configuration** — On first launch, the app detects your device's RAM and recommends optimal context size and token limits automatically.
- **Task Management (in development)** — A task view for structured, multi-step AI workflows is being built. It is not available in the app yet.

---

## Technical Architecture

### Stack

- **Framework:** Flutter 3.x (Dart >=3.3.0)
- **State Management:** GetX
- **Local Storage:** Hive
- **Networking:** Dio + `package:http`
- **Background Execution:** `flutter_background_service` + `flutter_local_notifications`
- **Push Notifications:** Firebase Core + Firebase Messaging

### Inference Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                        UI Layer                              │
│   ChatView / ModelView / ServerView / SettingsView          │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    Controllers (GetX)                        │
│   ChatController · TaskController · ModelController         │
│   SettingsController · HomeController                       │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                      Services                                │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │ InferenceService│  │  CloudService   │  │DownloadSvc  │ │
│  │  (local GGUF)   │  │ (OpenAI/Claude/ │  │ (model dl)  │ │
│  │                 │  │  Gemini/Kimi)   │  │             │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │  HiveService    │  │ DeviceInfoSvc   │  │ UpdateSvc   │ │
│  │  ( persistence) │  │  (RAM/GPU tier) │  │ (bg tasks)  │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Local Inference (Android)

The app uses `llama_flutter_android`, a custom Flutter plugin wrapping `llama.cpp` for ARM64 devices. At runtime it:

1. **Detects GPU capabilities** via Vulkan to determine offload layers.
2. **Selects thread count** based on device tier (ultra / high / mid / low).
3. **Loads the GGUF model** with progress streaming.
4. **Generates tokens** via `generateChat()` with native chat-template support (ChatML, Llama-3, Gemma, Phi).
5. **Falls back** to manual prompt construction if native templates fail.

Idle detection (5s) and hard timeouts (180s) keep the UX responsive even on underpowered hardware.

### Cloud Inference

`CloudService` normalizes four different API shapes into a single interface:

- **OpenAI** — standard `/v1/chat/completions`
- **Anthropic** — Messages API with separate system param
- **Google Gemini** — `generateContent` with inline image base64
- **Kimi** — OpenAI-compatible endpoint from Moonshot AI

API keys are stored in encrypted Hive and never transmitted anywhere except to the provider's endpoint.

### Privacy and Network Use

| What | Where it goes | When |
| --- | --- | --- |
| Prompts and replies | The cloud provider you choose | Cloud mode only |
| Crash reports (device model, app settings, model names, redacted error logs; never chats or keys) | Google Firebase Crashlytics | Only if you turn on **Settings → Send crash reports** (off by default) |
| Update check | `api.github.com` | Android, when checking for updates. Downloaded APKs are verified against GitHub's SHA-256 digest before install |
| Model downloads | `huggingface.co` | When you download a model |
| Cluster worker | Your local network | Only while worker mode is on. Accepts private-network peers only and locks to the first master that connects |

### Cross-Platform Abstraction

Local inference is conditionally compiled:

- **Android** → `inference_android.dart` (full llama.cpp engine)
- **Web** → `inference_stub.dart` (cloud-only, local coming soon)
- **iOS** → `inference_android.dart` (full llama.cpp engine via Metal GPU)

The `InferenceService` exposes `supportsLocalInference` so the UI can hide local-model UI on unsupported platforms.

---

## Supported Platforms

| Platform | Local Inference | Cloud APIs | Notes                           |
| -------- | --------------- | ---------- | ------------------------------- |
| Android  | ✅ Yes          | ✅ Yes     | CPU offload via NEON; minSdk 28 |
| iOS      | ✅ Yes          | ✅ Yes     | Metal GPU acceleration          |
| Web      | ❌ No           | ✅ Yes     | Cloud-only (local coming soon)  |

### iOS / iPad (Installation via AltServer)
The iOS/iPad release is distributed as a sideloadable IPA file. Due to the RAM requirements for local models, iPad is the recommended iOS target, but it can be installed on iPhones.

Here is how you can install the app using AltStore and AltServer:

**Prerequisites:**
* Ensure **AltServer** is installed and running on your Mac or Windows PC.
* Your iOS device must be connected to the same Wi-Fi network as your computer, or connected directly via a USB cable.
* You must have **AltStore** successfully installed on your iOS device.

**Installation Steps:**
1. **Download the IPA:** Go to the [Releases](https://github.com/orailnoor/cross-platform-llm-client/releases) page on your iOS device (using Safari) and download the latest `PrivateLM-iOS.zip` package, extract it to get the `.ipa` file.
2. **Open in AltStore:**
   * Locate the extracted `.ipa` file in your device's "Files" app.
   * Tap the **Share** button and select **AltStore** from the list of apps.
   * *Alternatively*, you can open the AltStore app, go to the **My Apps** tab, tap the **"+" (plus)** icon in the top-left corner, and select the downloaded IPA file.
3. **Install:** AltStore will begin installing the app. You may be prompted to enter your Apple ID credentials if this is your first time.
4. **Enable Developer Mode:** On iOS 16 and later, ensure "Developer Mode" is enabled in your device's Settings (`Settings > Privacy & Security > Developer Mode`) to launch the sideloaded app.
5. **Launch:** Once installation is finished, PrivateLM will appear in the **My Apps** tab in AltStore and on your device's home screen!

*Note: Sideloaded apps via AltStore expire after 7 days, but AltStore will attempt to automatically refresh them in the background when connected to the same Wi-Fi as your computer running AltServer.*

---

## Build Configuration

### Prerequisites

- Flutter SDK >=3.3.0
- Android SDK (API 26+)
- JDK 17
- NDK (bundled with Android SDK)

### Android

```bash
flutter pub get
flutter build apk --debug
```

Release APKs require a stable signing key. Copy
`android/key.properties.example` to `android/key.properties`, fill in the
keystore values, and keep both the key and its backup. Android accepts an APK
upgrade only when it is signed with the same key as the installed APK.

```bash
cp android/key.properties.example android/key.properties
flutter build apk --release --split-per-abi
```

Never rotate the signing key between GitHub releases. The per-ABI APKs must
also keep increasing the build number in `pubspec.yaml`.

### iOS

```bash
flutter pub get
cd ios
pod install
flutter build ios
```

### Web

```bash
flutter pub get
flutter build web --release
```

---

## License

MIT — see [LICENSE](./LICENSE) for details.
