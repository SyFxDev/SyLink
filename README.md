<h1 align="center">SyLink</h1>
<p align="center"><strong>Share one Windows desktop with up to four guests.<br>Or send a folder without showing your screen.</strong></p>
<p align="center"><a href="https://github.com/JohnSmithyyyy/SyLink/releases/latest/download/SyLink.exe"><strong>Download for Windows</strong></a> &nbsp; · &nbsp; <a href="https://github.com/JohnSmithyyyy/SyLink/releases/latest">Release notes</a> &nbsp; · &nbsp; <a href="media/sylink.mp4">17-second teaser (MP4)</a></p>

<p align="center"><img src="media/sylink.gif" width="800" alt="A host approves Mia, four people work on one screen and Mia accepts a file without a desktop session."></p>

## Start a session

Run **SyLink.exe** on both PCs. You’ll need 64-bit Windows 10 (1903 or newer) or Windows 11. For a desktop shortcut, download **Install.bat** from the same release and run it beside the app.

1. **Host** — Select the monitor to share. Send your 12-digit address privately to someone you trust.
2. **Guest** — Enter the address under **Connect to a PC** and choose **Connect**.
3. **Host** — Confirm who’s asking before you allow access. Press **Ctrl + Alt + F12** to disconnect everyone and go offline.

## Inside SyLink

| Connect · Violet theme | Send files · Cobalt theme |
| --- | --- |
| [![Sam enters the host’s address](media/connect.png)](media/connect.png) | [![Mia can send files to Sam or Kai from Recent](media/recent.png)](media/recent.png) |
| Enter an address to request access. | Choose **Send** beside a recent PC. |

*Screenshots from v0.7.3 with sample profiles. Select either image to enlarge it.*

### Work on the same screen

Each person has a named, colored pointer. Point out a change, drag a clip in an editor or help someone through a settings menu. Everyone shares one Windows keyboard and mouse, so simultaneous clicks and typing can interfere. SyLink shares the picture without audio.

- **Full screen** enlarges the guest’s view. For games and 3D tools, click inside the app, enable **Game mouse** and press **F8** to release it. Both PCs need v0.7.3 or newer. Try borderless mode if capture fails. Some games and protected windows block remote input.
- **Clipboard** lets everyone in the session share copied text. Turn it off before copying sensitive information.

### Send files without sharing your screen

Under **Recent**, choose **Send** and pick a file or folder. The recipient must be online and accept the transfer. Select **Files only** to block desktop requests while staying available for transfers. Direct transfers require v0.7 or newer on both PCs.

SyLink sets no quota on file size, folder item count or number of transfers. Available storage and filesystem limits still apply. Large folder lists take memory, and folder links are skipped.

## PC and network usage

| What | SyLink v0.7.3 |
| --- | --- |
| Windows download | 20.9 MiB |
| Idle CPU | 0.02% average across the whole processor |
| Idle memory | 190 MiB average working set |
| Screen sharing | Adaptive H.264 video targeting 1.5–8 Mbps per guest |

The idle figures come from a 30-second sample on one Windows 11 PC with a Ryzen 7 5700X. SyLink was online with no guests or transfers. Your results will vary.

During sharing, SyLink encodes the screen once and sends a copy to each guest. At the top video target, four guests would need roughly **32 Mbps of host upload** before network overhead. A slow connection can lower picture quality for everyone. Hardware encoding reduces CPU work on supported PCs. Active CPU and memory use depend on the scene and hardware and weren’t measured here.

---

<p align="center">SyLink &nbsp; · &nbsp; Powered by SyFx</p>
