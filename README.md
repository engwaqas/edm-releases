# EDM releases

EDM is a download manager for macOS, Windows and Linux. It downloads files, videos and music with several connections at once, resumes after interruptions and checks every file.

This repository holds the release downloads only. Get them from the [Releases](../../releases) page.

| System | File |
| --- | --- |
| macOS 13 or later (Apple silicon and Intel) | `EDM-<version>.dmg` |
| Windows 10 and 11 | `EDM_<version>_x64-setup.exe` or `.msi` |
| Debian, Ubuntu | `EDM_<version>_amd64.deb` / `_arm64.deb` |
| Fedora, openSUSE | `EDM-<version>-1.x86_64.rpm` / `.aarch64.rpm` |
| Other Linux | `EDM_<version>_amd64.AppImage` |
| Browser extension | `edm-extension-chrome.zip`, `edm-extension-firefox.xpi` |

Each release has a `SHA256SUMS.txt` to check the files.

## Before the first signed release

The current builds are not signed by Apple or Microsoft yet:
- **macOS:** right-click EDM, choose Open, then Open again.
- **Windows:** SmartScreen may warn; choose More info › Run anyway.

## Licenses

Each package includes `THIRD-PARTY-NOTICES.txt` with the licenses of the open-source parts in EDM. On first use, EDM downloads yt-dlp, Deno and FFmpeg from their publishers for video and audio; they are not part of the packages.

## Problems

Open an issue in this repository. Please include your system, the EDM version and what happened.
