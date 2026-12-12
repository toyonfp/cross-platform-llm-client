Unofficial security-hardened build of PrivateLM (based on the original project's commit `8a5f3b0`, which includes Phone Cluster).
All credit for the app goes to [orailnoor/cross-platform-llm-client](https://github.com/orailnoor/cross-platform-llm-client).

## Download

| File | For |
| --- | --- |
| `PrivateLM-hardened-arm64-v8a.apk` | Most Android phones and tablets |
| `PrivateLM-hardened-armeabi-v7a.apk` | Older 32-bit phones |
| `SHA256SUMS.txt` | Checksums to verify your download |

Already on a hardened build from this fork? This installs over it and keeps your chats.
Coming from the **original** PrivateLM? Uninstall it first — this build is signed with a
different key, so Android will not install it over the original, and uninstalling deletes
that app's chats and settings.

## New in 1.0.8

- The in-app updater now checks **this fork's releases**, so future hardened builds are
  offered in the app and install as normal updates. (1.0.7-hardened and earlier checked the
  original project, whose APKs are signed with a different key and could not install.)

## Different from the original (since 1.0.7-hardened)

- Crash reports to Google Firebase are **off by default** (Settings → Send crash reports)
- Chats, settings and API keys are **encrypted on disk**; cloud backup of app data is disabled
- Phone Cluster workers accept **private-network addresses only** and lock to the first master
- In-app update downloads are **verified against a SHA-256 digest**
- The local API server **requires a key by default**
- All-files access and start-at-boot are **removed**
- Size limits on PDF / Word attachments

Every change is in [`privatelm-security-hardening.patch`](https://github.com/toyonfp/cross-platform-llm-client/blob/main/privatelm-security-hardening.patch).

## Please read

- This is **not a professional security audit**. The review and fixes were AI-assisted (Claude).
- The build compiles cleanly but has had **little testing on real devices**. Report problems in Issues.
- Use Phone Cluster only on networks you trust.
