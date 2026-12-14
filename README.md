# Inlav Apps

A suite of small desktop apps for everyday CGI work, built by David Inlines (https://inlav.net) with Claude.

| App | What it does | File | Formerly |
|---|---|---|---|
| **Inlav Board** | Moodboard and brainstorming board | `InlavBoard.exe` | Muse |
| **Inlav Record** | Screen area recorder (MP4 / GIF) | `InlavRecord.exe` | Reel |
| **Inlav Convert** | Image converter with AI upscaling | `InlavConvert.exe` | Image Converter |
| **Inlav Screenshot** | Screen area capture with a global shortcut | `InlavScreenshot.exe` | Lasso |
| **Inlav Pipeline** | Visual pipeline maps for Houdini, Unreal Engine and DaVinci Resolve | *Updating — coming soon* | PipeFlow |
| **Inlav View** | 3D model viewer | `InlavView.exe` | Orbit |
| **Inlav Player** | Pro media player and converter | `InlavPlayer.exe` | Play |
| **Inlav Monitor** | Watches renders, caches and simulations | `InlavMonitor.exe` | Render Monitor |
| **Inlav Backup** | Commit / update folders to backup drives and the cloud | `InlavBackup.exe` | Vault |

Downloads are in [Releases](https://github.com/davidinlines/inlav-apps/releases/latest): one `.exe` per app.
More info: https://inlav.net/own-apps/

- Windows 10/11, 64-bit. Single-file executables, no installer.
- The apps are not code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**. Check the file against `SHA256SUMS.txt` if you want to be sure it is the original.
- **Updating from the old names:** put the new `.exe` where the old one was and start it once. It takes over the old settings (and the Start menu shortcut, autostart entry and Houdini hook where the app has one). Files made with the old versions open as before (`.muse`, `.pflow`, Inlav Backup's `.vault` folders). You can then delete the old `.exe`.
- Every app has an **About** window (F1, or the About button / menu item) with the licence and the full text of every third-party licence it uses.
- Free for personal, non-commercial use. Share them freely, but do not sell them or make money with them — see [LICENSE.txt](LICENSE.txt). For commercial or studio use, ask via https://inlav.net.
- Open-source components and their licences: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and the [`licenses/`](licenses/) folder.
- Provided as is, without warranty. Keep backups of your work.
