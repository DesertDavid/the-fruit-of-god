# Security policy

The Fruit of God is a small, free browser made by one person. Security reports are welcome and taken seriously.

## Which versions get fixes

Only the newest version is supported. Fixes go out as a new version, and the browser offers **Restart and update** by itself.

| Version | Supported |
|---|---|
| [Latest release](https://github.com/DesertDavid/the-fruit-of-god/releases/latest) | Yes |
| Anything older | No, please update first |

To see your version: **Help > About**. To update now: **Help > Check for updates**.

## How to report a problem

**Please do not post the details in public.** A public post tells attackers about the problem before a fix is out.

1. Open the **[Security tab](https://github.com/DesertDavid/the-fruit-of-god/security)** of this page and click **Report a vulnerability**. Only the maker can read what you send there.
2. If you do not see that button, [open an issue](https://github.com/DesertDavid/the-fruit-of-god/issues/new) that says only *"I have a security report"*, with no details, and you will be given a private way to send it.

A good report says:

- the browser version and your Windows version
- what you did, step by step, and the web address or file involved
- what happened, and what an attacker could do with it
- whether it also happens with the ad blocker or fingerprint protection switched off

## What to expect

- A reply within **7 days**.
- A fix, or a clear answer on why it will not be fixed, within **30 days** for serious problems. Hard ones can take longer; you will be told.
- Credit in the release notes if you would like it.
- Please keep the details private until the fixed version is out.

This is a hobby project. There is no bug bounty.

## What counts

Problems in the browser itself, for example:

- a web page running code on the PC, or reading files it should not
- a web page reaching the browser's own pages (settings, history, saved passwords)
- an update being accepted without the maker's signature
- saved passwords, sign-ins or history leaking to a website or another program
- a private window leaving data behind
- a web page showing a fake address in the address bar

## What does not count

- Problems that need someone to already control your PC or Windows account.
- The **"Windows protected your PC"** message on install. The installer is not signed with a paid certificate, and this is expected.
- A site refusing to load, blocking VPNs, or limiting video quality.
- Ads or trackers that got past the blocker. That is a normal bug: [open an issue](https://github.com/DesertDavid/the-fruit-of-god/issues/new).
- Problems in Chromium, Electron or Widevine that are already fixed upstream. They arrive with the next engine update. If the browser's engine is far behind, that is worth an issue.

## How the browser protects you

- **Signed updates.** Every update is signed by the maker, and the browser refuses any update without that signature. Only download the browser from this GitHub page.
- **Sandboxed pages.** Web pages run in the engine's sandbox and cannot use the browser's own controls.
- **Your data stays on your PC.** Bookmarks, passwords and sign-ins are kept in your Windows profile and are not sent anywhere.

## Engine

The browser is built on [Electron for Content Security](https://github.com/castlabs/electron-releases) by castLabs. Problems in the engine itself are best reported to [Electron](https://github.com/electron/electron/security) or [Chromium](https://www.chromium.org/Home/chromium-security/reporting-security-bugs/).
