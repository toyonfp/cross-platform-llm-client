Unofficial security-hardened build of PrivateLM 1.0.7 (original commit `8a5f3b0`, which includes Phone Cluster).
All credit for the app goes to [orailnoor/cross-platform-llm-client](https://github.com/orailnoor/cross-platform-llm-client).

## Download

| File | For |
| --- | --- |
| `PrivateLM-hardened-arm64-v8a.apk` | Most Android phones and tablets |
| `PrivateLM-hardened-armeabi-v7a.apk` | Older 32-bit phones |
| `SHA256SUMS.txt` | Checksums to verify your download |

**Uninstall the original PrivateLM first.** This build is signed with a different key, so Android will not
install it over the original. Uninstalling deletes that app's chats and settings.

## What's different from the original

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
- In-app update prompts point at the original project and won't install over this build; check this page for updates.
