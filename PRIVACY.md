# EDM privacy policy

Last changed: 23 December 2026. This covers the EDM app and its browser extension, by Softxel.

**In short:** EDM has no accounts, no ads and no tracking. Softxel does not receive your links, files or history.

## What EDM connects to

| Why | Where |
| --- | --- |
| To download what you add, and to check the link first | The site or server of that link |
| To read a video's title and qualities | The video site; for YouTube, Vimeo, Dailymotion and SoundCloud also its public title service |
| To fetch and update the video tools (yt-dlp, Deno, FFmpeg) | GitHub and ffmpeg.martin-riedl.de |
| To look for a new EDM version, at start and every 6 hours | GitHub |

As with any connection, these servers see your internet address (IP). They have their own privacy policies.

## What stays on your computer

- **Your download list** (links, file places, sizes, status), in EDM's own folder. Delete an entry in EDM to remove it.
- **Site passwords**, only if you choose to save them, in your system's password store (Keychain on macOS, the Secret Service on Linux).
- **Sign-in cookies** that the extension hands over for a download: in memory only, never written to disk, dropped after 6 hours without use or when EDM quits.
- **Copied links:** EDM looks at the clipboard only if you turn that on. It does not store or send what it reads.

## The browser extension

The extension talks only to EDM on your own computer. It sends nothing to Softxel or anyone else. Its permissions:

| Permission | Why |
| --- | --- |
| All websites, scripts | To show the download button on video and audio players, and find media on a page |
| Downloads | To hand a download the browser starts over to EDM |
| Cookies | To let EDM fetch a file that needs your sign-in. It reads only the cookies for that file's server, only when the file goes to EDM, and EDM sends them only to that server |
| Web requests | To notice the address of a video stream the page plays (`.m3u8`, `.mpd`). It does not read or change other content |
| Native messaging | To reach EDM on your computer |
| Context menu, storage, active tab | For the right-click entry, your settings, and the page you are on |

The extension keeps no browsing history. Data is not sold, and not used for ads or credit decisions.

## Your choices

Turn automatic updates off in **Settings › General**. Remove the extension in your browser at any time. To erase everything EDM keeps, remove EDM and its data folder (see the [README](README.md)).

## Changes and questions

Changes appear on this page with a new date. Ask in the [issues](https://github.com/engwaqas/edm-releases/issues); they are public, so leave out private details.
