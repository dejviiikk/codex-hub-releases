# Codex Hub releases

Binary releases of **Codex Hub**, an independent, unofficial desktop app. It is not affiliated with,
endorsed by or maintained by OpenAI, Anthropic, GitHub or any other vendor named in it.

This repository holds release files only (no source code):

- `Codex-Hub-Setup_<version>_x64_offline.exe` – full setup, works without internet
- `Codex-Hub-Setup_<version>_x64_online.exe` – small setup that downloads and verifies the app
- `Codex-Hub_<version>_x64_portable.zip` – the program alone
- `update.json` + `update.json.sig` on the `channel-<name>` releases – the signed update manifest
  the app checks; its Ed25519 signature is verified inside the app before anything is downloaded

Files are not code-signed with a Windows certificate, so SmartScreen may show "Unknown publisher".
Compare downloads against `SHA256SUMS.txt` in each release.
