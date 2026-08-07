# Xerelith releases

Build artifacts for Xerelith. The source is private and lives elsewhere. This
repo holds downloads and nothing else.

Xerelith is in **closed alpha**. Builds here are early, and they change often.

## You need your own model provider access

Xerelith has no backend. It talks to model providers using **your** credentials,
and it never routes anything through a server we run. Before it is useful to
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
