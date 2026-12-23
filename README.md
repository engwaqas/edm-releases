# EDM: Express Download Manager

A fast download manager for macOS and Linux, by Softxel. Windows is coming.

**[Download EDM](../../releases)** · [License](LICENSE) · [Privacy](PRIVACY.md) · [Report a problem](../../issues)

> **EDM is in beta.** Version 0.9.0 is for testing. Please [tell us](../../issues) what breaks.

![EDM's main window: active, paused and completed downloads, with the speed graph and the details of the selected file](screenshots/main.png)

## What it does

- Downloads a file over several connections at once, and finds the best number by itself.
- Pauses and resumes, also after a restart or a lost connection.
- Downloads video and audio from many sites, and whole playlists.
- Records live streams.
- Takes over downloads from your browser with the EDM extension.
- Updates itself.

EDM does not remove DRM. Netflix, Spotify and similar protected services do not work. Download only what you have the right to save.

## Screenshots

**Add a download:** paste a link, and EDM finds its name, size and type.

![The Add download window with a link and the file EDM found](screenshots/add.png)

| Progress | Done |
| --- | --- |
| ![The progress window with speed, time left, live graph and downloaded parts](screenshots/progress.png) | ![The Download complete window with Open and Show in Finder](screenshots/complete.png) |

The pictures show the Mac app. The Linux app has the same layout.

## Free, with paid extras later

EDM is freemium. Everything in the beta is free, at home and at work. Later versions may add paid features. Nothing is ever charged without your clear agreement. EDM is not open source; see the [license](LICENSE).

## Install

Get the file for your system from the [Releases](../../releases) page.

| System | File |
| --- | --- |
| macOS 13 or later, Apple silicon or Intel | `EDM-<version>.dmg` |
| Ubuntu 22.04+, Debian 12+ | `EDM_<version>_amd64.deb`, or `_arm64.deb` for ARM |
| Fedora | `EDM-<version>-1.x86_64.rpm`, or `.aarch64.rpm` for ARM |
| Other Linux | `EDM_<version>_amd64.AppImage`, or `_aarch64.AppImage` for ARM |
| Windows 10 and 11 | Not ready yet |

### macOS

1. Open the DMG and drag **EDM** to **Applications**.
2. Open EDM. macOS says it cannot check the app, because this beta is not yet signed with an Apple Developer ID.
3. Open **System Settings › Privacy & Security**, scroll down, and click **Open Anyway** next to EDM.

You do this once. Do it only for a file you got from this page.

### Linux

- **.deb:** `sudo apt install ./EDM_<version>_amd64.deb`
- **.rpm:** `sudo dnf install ./EDM-<version>-1.x86_64.rpm`
- **AppImage:** `chmod +x EDM_<version>_amd64.AppImage`, then open it.

On first start EDM fetches its video tools in the background. Ordinary downloads work right away.

## Browser extension (for testers)

The extension is not in the browser stores yet, so it is installed by hand and does not update itself.

**Chrome, Edge, Brave, Vivaldi**
1. Open EDM once.
2. Download `edm-extension-chrome.zip` from the release and unzip it into a folder you will keep.
3. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on **Developer mode**.
4. Click **Load unpacked** and choose that folder.

The browser warns that the extension can read data on all sites. It needs this to show its download button on players and to hand over downloads that need your sign-in. It sends data only to EDM on your own computer; see [Privacy](PRIVACY.md).

**Firefox** and **Safari:** not ready for general use yet.

## Updates

EDM looks for a new version when it starts and every 6 hours, and shows "EDM is ready" with **Restart to update**. You can turn this off in **Settings › General**. Each update must carry EDM's signature, or it is refused.

## Check your download

Each release has `SHA256SUMS.txt`. Compare:

- macOS: `shasum -a 256 EDM-<version>.dmg`
- Linux: `sha256sum EDM_<version>_amd64.deb`

## Report a problem

[Open an issue](../../issues) with your system, the EDM version (**Settings › General**), what you did and what happened. Issues are public: leave out private links, passwords and personal details.

## Remove EDM

- **macOS:** move EDM to the Trash. Its list and video tools are in `~/Library/Application Support/Softxel/EDM`.
- **Linux:** `sudo apt remove edm` or `sudo dnf remove edm`, or delete the AppImage. Its data is in `~/.local/share/Softxel/EDM`.

Your downloaded files stay where they are.

## Licenses

EDM: [LICENSE](LICENSE). The open-source parts inside EDM are listed, with their licenses, in `THIRD-PARTY-NOTICES.txt` in each package (**Settings › General › Third-party notices**). yt-dlp, Deno and FFmpeg are fetched from their publishers on first use and have their own licenses.
