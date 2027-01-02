# Xerelith Releases

Official Windows release artifacts for **Xerelith** (native Rust/GPUI desktop app). The application source code is maintained in separate repositories — this repository hosts public release downloads and checksums only.

Xerelith is in **Public Beta (`0.5.x`)**. Builds ship frequently as features, reliability, and provider support advance.

*Last updated 2026-12-30 for the `0.5.1.x` Windows release line. Maintained alongside releases; if a build behaves differently from what is written here, please let us know.*

---

## Download (Windows x64)

- **Evergreen Installer (Recommended):**
  [Xerelith-Setup.exe](https://github.com/Yurmx/xerelith-releases/releases/latest/download/Xerelith-Setup.exe) — always points to the latest release, installs cleanly under `%LOCALAPPDATA%\Xerelith`, supports in-place upgrades, and uninstall removes the app while leaving your chats and settings in place.
- **Portable Archive & Checksums:**
  Browse the [Latest Release](https://github.com/Yurmx/xerelith-releases/releases/latest) for `Xerelith-<version>-win32-x64.zip`, `manifest.json`, and `latest.json`.

> **Note on "Source code (zip / tar.gz)":** GitHub automatically attaches source archive links to every Release. Because this repository contains only this `README.md`, those archives contain only this file — no application source code is hosted here.

**macOS and Linux builds are not published yet.** Windows x64 is the active Public Beta release target.

---

## Updating Xerelith

In-app updates connect directly to this repository:

- Open **Settings → General → About → Version** and click **Check for updates**; when a newer build is available, click **Install** to upgrade.
- Xerelith fetches `latest.json` and `Xerelith-Setup.exe` over HTTPS strictly from GitHub's release hosts (`github.com`, `raw.githubusercontent.com`, `release-assets.githubusercontent.com`, and `objects.githubusercontent.com`), checks the downloaded installer's exact byte length and SHA-256 against `latest.json`, and runs an in-place upgrade.
- You can also re-run the evergreen [Xerelith-Setup.exe](https://github.com/Yurmx/xerelith-releases/releases/latest/download/Xerelith-Setup.exe) at any time to upgrade in place without losing your chats, workspaces, or settings.

---

## Code Signing & Verifying Your Download

Starting with **`v0.5.1.0`**, `Xerelith-Setup.exe`, `xerelith.exe`, and Xerelith-packaged native and runtime binaries are Authenticode-signed with RFC-3161 timestamps via **Azure Artifact Signing** (Public Trust), and starting with **`v0.5.1.1`**, `xerelith-uninstall.exe` is packaged and Authenticode-signed as well; bundled third-party binaries that already carry vendor signatures keep their original signatures. Releases before `v0.5.1.0` are unsigned.

Download only from this repository's Releases page, and verify both the Authenticode signature and the SHA-256 published in `latest.json` (`setup_exe.sha256` for the matching release tag) before running:

```powershell
Get-AuthenticodeSignature .\Xerelith-Setup.exe | Format-List Status, SignerCertificate, TimeStamperCertificate
Get-FileHash .\Xerelith-Setup.exe -Algorithm SHA256
```

- `Status` should be **`Valid`**, chaining to **Microsoft Identity Verification Root Certificate Authority 2020**. This shows the file is signed and unmodified, but not who signed it, so check the SHA-256 too (for the full certificate chain, use File Properties → **Digital Signatures** or `signtool verify /pa /v .\Xerelith-Setup.exe`).
- If the signature is missing or not `Valid`, or the SHA-256 does not match `latest.json` for that release tag, do not run the file and report it immediately.

*(Windows SmartScreen may still warn about new releases until the file and publisher build up reputation. Verify the signature and SHA-256 above before continuing.)*

---

## You Need Your Own Model Provider Access

Xerelith talks to model providers using **your** existing subscriptions or API keys. You need at least one of:

- **ChatGPT (Codex subscription)** signed in directly through Xerelith,
- A supported local subscription CLI, installed and signed in on your machine (**Claude Code** or **Antigravity**) — Xerelith can run the vendor's official installer for you, launches the CLI locally, and does not ship vendor accounts or credentials, or
- An API key for **Anthropic**, **OpenAI**, **Google**, **OpenCode Go**, or another supported provider configured in **Settings → Providers**.

---

## Network Activity & Local Diagnostics

Xerelith runs as a local desktop app and local background service — there is no hosted Xerelith cloud backend or telemetry collection server.

**Feature-dependent network connections initiated by Xerelith include:**

- **Model providers** you configure, using your own credentials (and model catalog discovery such as `models.dev` when **OpenCode Go** is configured).
- **MCP servers** you configure in **Settings → Extensions** — wherever you point them.
- **GitHub Releases (`Yurmx/xerelith-releases`)** when checking for or downloading updates.
- **Vendor CLI installers and updates** (`claude.ai`, `antigravity.google`) when you choose to install or update Claude Code or Antigravity from Xerelith.
- **Web pages or remote links you explicitly open or click** (for example, pages you navigate to in the Code Panel browser or links clicked in a transcript; chat rendering itself does not auto-fetch remote images).
- **Optional Phone / Mobile Web access** when you enable **Settings → Phone** (binds a local loopback listener for your configured origin or Tailscale Serve/tailnet route, and contacts browser push services if you opt into Web Push notifications).
- **Permitted tools, commands, and local subscription CLIs** (**Claude Code**, **Antigravity**) — external CLIs manage their own sign-in, usage checks, and web requests, and commands or tools you authorize may access the network according to your chat's access controls.

### Telemetry and Crash Reports

Xerelith itself sends **no telemetry and no crash reports** to any Xerelith server. Local diagnostic files stay on your machine unless you choose to share them.

---

## Reporting Issues & Feedback

Issues are turned off on this distribution repository. Send bug reports or feedback through whoever invited you to the beta (or the Discord channel), and include your version from **Settings → General → About**.
