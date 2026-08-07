# Xerelith releases

Build artifacts for Xerelith. The source is private and lives elsewhere. This
repo holds downloads and nothing else.

Xerelith is in **closed alpha**. Builds here are early, and they change often.

## What Xerelith sends, and where

Xerelith has no backend. We run no server, and no build of it contacts a machine
we control. What it does send:

- **Model requests**, to the provider you configured, using your credentials.
- **Sign-in and usage checks**, to that same provider.
- **MCP servers**, if you configure any — wherever you point them.
- **Remote images in a transcript, only if you click one.** The app fetches it
  for you without cookies or a referrer, but that host — **and any host it
  redirects through** — learns your IP address. Nothing loads until you click,
  and the Offline mode switch in Settings turns this off.

Everything else stays on your machine. Opening a link or a file hands it to your
browser or your shell, which then go wherever you pointed them.

There is no telemetry, no crash reporting, no update check, and no analytics.
Not "disabled by default" — not built.

## You need your own model provider access

It talks to model providers using **your** credentials. Before it is useful to
you, you need one of:

- an API key for Anthropic, OpenAI, Google, or another supported provider, or
- a Claude or ChatGPT subscription the app can sign into.

There is no way for us to hand you access. If you do not already have provider
credentials, Xerelith will install but will not be able to do anything.

## Alpha builds are not signed

We have not bought a code-signing certificate yet. That happens before beta.
Until then your operating system will warn you, and the warning is expected:

- **Windows** shows "Windows protected your PC" and hides the run button. Click
  **More info**, then **Run anyway**. The publisher will read as unknown.
  Some managed or work machines refuse regardless — that is the machine's
  policy, and there is no way around it from our side.
- **macOS** refuses to open the app on first launch. Right-click the app and
  choose **Open**, then confirm.

If you are not comfortable running unsigned software, wait for the beta. That is
a reasonable thing to do and we would rather you did that than click through a
warning you do not understand.

## Check what you downloaded

Download only from this repo's Releases page. Because the builds are unsigned,
nothing else proves where a file came from.

When a release lists a SHA-256, compare it before you install.

Windows PowerShell:

```powershell
Get-FileHash .\Xerelith-Setup.exe -Algorithm SHA256
```

macOS or Linux:

```bash
shasum -a 256 Xerelith.zip
```

If a listed hash does not match, do not run the file, and tell us.

## Reporting problems

Issues are turned off here. Send reports to whoever invited you to the alpha,
and say which version you were on — the version is in Settings.

## What this repo does not contain

No source, no history, no issue tracker. Only files you can download.
