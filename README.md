# Xerelith Releases

Official Windows release artifacts for **Xerelith** (native Rust/GPUI desktop app). The application source code is maintained in separate repositories — this repository hosts public release downloads and checksums only.

Xerelith is in **Early Access (`0.4.4.x`)**. Builds ship frequently as performance, polish, and provider integrations advance.

*Last updated 2026-12-09 for the `0.4.4.x` Windows release line. Maintained alongside releases; if a build behaves differently from what is written here, the build is right — please let us know.*

---

## Download (Windows x64)

- **Evergreen Installer (Recommended):**
  [Xerelith-Setup.exe](https://github.com/Yurmx/xerelith-releases/releases/latest/download/Xerelith-Setup.exe) — always points to the latest release, installs cleanly under `%LOCALAPPDATA%\Xerelith`, and supports zero-stop silent in-place upgrades and clean uninstall.
- **Portable Archive & Checksums:**
  Browse the [Latest Release](https://github.com/Yurmx/xerelith-releases/releases/latest) for `Xerelith-<version>-win32-x64.zip`, `manifest.json`, and `latest.json`.

> **Note on "Source code (zip / tar.gz)":** GitHub automatically attaches source archive links to every Release. Because this repository contains only this `README.md`, those archives contain only this file — no application source code is hosted here.

**macOS and Linux builds are not published yet.** Windows x64 is the active release target during Early Access.

---

## Updating Xerelith

In-app updates connect directly to this repository:

- Use **Help → Check for Updates** or **Settings → General → Check for updates** inside Xerelith.
- Xerelith fetches `latest.json` over HTTPS strictly from GitHub's release hosts (`github.com` / `release-assets.githubusercontent.com` / `objects.githubusercontent.com`), downloads `Xerelith-Setup.exe`, verifies exact byte length and SHA-256 before running, and performs an in-place silent upgrade.
- You can also re-run the evergreen [Xerelith-Setup.exe](https://github.com/Yurmx/xerelith-releases/releases/latest/download/Xerelith-Setup.exe) at any time to upgrade in place without losing your chats, workspaces, or settings.

---

## What Xerelith Sends, and Where

Xerelith has no backend. We run no server, and no build sends telemetry or crash reports to a machine we control.

**Xerelith's own process only contacts:**

- **Model providers** you configure, using your own credentials.
- **MCP servers** you configure — wherever you point them.
- **GitHub Releases (`Yurmx/xerelith-releases`)** when you check for updates.
- **Remote images in a transcript, only when you click one.** Nothing loads until clicked. Xerelith fetches it without cookies or a referrer, though that host (and any redirect target) sees your IP address. **Offline mode** in Settings disables this.

**Subscription CLI routes (Claude Code, Codex, Antigravity) run the vendor's own CLI as a separate local process.** Those CLIs manage their own sign-in, usage checks, and any web search/fetch tools they invoke — **Offline mode** governs Xerelith's own process and does not restrict external CLIs. Everything else stays local on your machine.

### Telemetry and Crash Reports

Xerelith sends **no telemetry and no crash reports**. There is no collection server. Local diagnostics stay on your machine unless you choose to share them.

---

## You Need Your Own Model Provider Access

Xerelith talks to model providers using **your** credentials. You need at least one of:

- An API key for Anthropic, OpenAI, Google, or another supported provider, or
- A supported subscription CLI installed and signed in on your machine (such as **Claude Code**, **Codex**, or **Antigravity**) — Xerelith launches the CLI locally and does not ship vendor accounts or credentials.

---

## Early-Access Builds Are Currently Unsigned

We have not yet enabled an Authenticode code-signing certificate for Early Access builds (planned for `0.5.0` Public Beta). Until code signing is added, Windows SmartScreen will show a warning — this is expected.

- On Windows, SmartScreen displays **"Windows protected your PC"** with publisher **Unknown**. Click **More info**, then **Run anyway**.
- Some managed or corporate devices block unsigned executables by policy. If you are not comfortable running unsigned early-access software, wait for signed beta builds.

---

## Verify Your Download

Download only from this repository's Releases page and compare the SHA-256 listed on the release before running:

```powershell
Get-FileHash .\Xerelith-Setup.exe -Algorithm SHA256
```

If the hash does not match the release notes or `latest.json`, do not run the file and report it immediately.

---

## Reporting Issues & Feedback

Issues are turned off on this distribution repository. Send bug reports or feedback through whoever invited you to early access (or the Discord channel), and include your version from **Settings → General**.