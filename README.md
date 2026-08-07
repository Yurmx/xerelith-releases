# Xerelith releases

Build artifacts for Xerelith. The source is private and lives elsewhere. This
repo holds downloads and nothing else.

Xerelith is in **closed alpha**. Builds here are early, and they change often.

*This page describes the 0.1.0-alpha builds published in this repo, as of
2026-08-07. It is maintained by hand alongside them; if a build behaves
differently from what is written here, the build is right and this page is
stale — please tell us.*

## What Xerelith sends, and where

Xerelith has no backend. We run no server, and no build of it contacts a machine
we control.

**Xerelith's own process sends:**

- **Model requests**, to the provider you configured, using your credentials.
- **Sign-in and usage checks**, to that same provider.
- **MCP servers**, if you configure any — wherever you point them.
- **Remote images in a transcript, only if you click one.** Nothing loads until
  you click. The app fetches it for you without cookies or a referrer, but that
  host — **and any host it redirects through** — learns your IP address. The
  **Offline mode** switch in Settings turns this off.

**If you sign in with a Claude or ChatGPT subscription, a second program does
its own networking.** That route runs the vendor's own command-line tool as a
separate process on your machine. Those tools can search the web and fetch pages
on their own initiative while answering you — no click, and **Offline mode does
not stop them**, because it only governs Xerelith's own process. When that
happens you will see it in the transcript: web results and fetched pages are
shown as their own rows. If you would rather that never happen, use an API key
instead of a subscription.

Everything else stays on your machine. Opening a link or a file hands it to your
browser or your shell, which then go wherever you pointed them.

## Telemetry, crash reports, update checks

Xerelith sends **none** of these. There is no server to send them to.

Settings shows switches for Telemetry, Update checks and Crash reports, under a
note saying enforcement is still being wired. Read that literally: those
switches record a preference, and **nothing acts on it yet in these builds**,
because none of the three features exists. Update checks defaults to on and
still checks nothing. **Offline mode is different** — it is wired, and it does
what it says.

## You need your own model provider access

Xerelith talks to model providers using **your** credentials. Before it is
useful to you, you need one of:

- an API key for Anthropic, OpenAI, Google, or another supported provider, or
- a Claude or ChatGPT subscription, **plus that vendor's command-line tool
  already installed on your machine** — Xerelith launches it, it does not ship
  it.

There is no way for us to hand you access. If you do not already have provider
credentials, Xerelith will install but will not be able to do anything.

## Alpha builds are not signed

We have not bought a code-signing certificate yet. That happens before beta.
Until then your operating system will warn you, and the warning is expected.

**Windows** shows "Windows protected your PC" and hides the run button. Click
**More info**, then **Run anyway**. The publisher will read as unknown. Some
managed or work machines refuse regardless — that is the machine's policy, and
there is no way around it from our side.

**macOS and Linux builds are not being published yet.** The build only produces
a macOS artifact when it is built on a Mac, which has not happened. When macOS
builds do appear they will be unsigned and un-notarized, and recent macOS
versions have removed the old Control-click bypass — so expect them to need
`xattr -d com.apple.quarantine`, or to wait for the signed beta.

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
