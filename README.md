<h1 align="center">Download Manager</h1>
<p align="center"><b>A free IDM alternative for Windows and Mac.</b><br>Download videos from websites and take over every browser download. Fast, resumable, no admin rights.</p>
<p align="center">
  <a href="https://github.com/aelbassuony/download-manager/releases/latest/download/DownloadManager-Setup.exe"><img src="https://img.shields.io/badge/Download-Windows%2010%20%2F%2011-2f81f7?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
  <a href="https://github.com/aelbassuony/download-manager/releases/latest/download/DownloadManager-mac.dmg"><img src="https://img.shields.io/badge/Download-macOS%2014%2B-2f81f7?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Mac"></a>
  <a href="https://github.com/aelbassuony/download-manager/releases/latest"><img src="https://img.shields.io/github/v/release/aelbassuony/download-manager?style=for-the-badge&label=version" alt="Latest version"></a>
  <a href="https://www.virustotal.com/gui/file/91dfdda7885deeab6ccf813fa3c5b53e63b1311291572d063b6fa6b771e24440"><img src="https://img.shields.io/badge/VirusTotal-59%20of%2060%20clean-3fb950?style=for-the-badge" alt="VirusTotal: 59 of 60 clean"></a>
</p>

<p align="center"><img src="images/demo.gif" alt="Download Manager: video button, quality menu and download" width="880"></p>

## Features

- **Download videos from websites.** A "Download this video" button appears on videos in Chrome, Edge and Brave. Pick any quality, from 4K down to audio only.
- **Download a whole Facebook group or Page.** Paste its link and Download Manager finds the videos, shows how many there are and how many you already have, then downloads them 2 at a time. Videos you already downloaded are skipped, so running it again later only gets the new ones. For groups and Pages whose videos you're allowed to download.
- **Takes over browser downloads, like IDM.** Click any download link and Download Manager asks for the name and folder, then downloads it instead of the browser.
- **Fast.** Up to 8 connections per file.
- **Resumable.** Pause and resume, even after a restart or a dropped connection.
- **Sorted automatically.** Videos, music, documents, archives and programs go into their own folders.
- **Stays out of the way.** Runs in the tray (Windows) or menu bar (Mac) and starts when you log in.
- **Nothing extra to install.** Everything it needs is included.
- **No admin rights needed on Windows.** Installs for your Windows user only.

## Screenshots

| Pick a quality | Your downloads |
|---|---|
| <img src="images/quality-menu.png" alt="Quality menu"> | <img src="images/app-window.png" alt="App window"> |

| Download File Info | Progress (8 connections) | Download complete |
|---|---|---|
| <img src="images/download-file-info.png" alt="Download File Info"> | <img src="images/progress.png" alt="Progress"> | <img src="images/complete.png" alt="Download complete"> |

## Install on Windows

1. Download **[DownloadManager-Setup.exe](https://github.com/aelbassuony/download-manager/releases/latest/download/DownloadManager-Setup.exe)**.
2. Run it. If Windows shows **"Windows protected your PC"**, click **More info** → **Run anyway**. This appears because the installer isn't code-signed yet.
3. Leave **Start Download Manager** ticked at the end. The **Add to browsers** guide opens and walks you through each browser on your PC (about 30 seconds per browser).

<p align="center"><img src="images/add-to-browsers.png" alt="Add to browsers guide" width="560"></p>

**Updates:** from version 4.3.0 on, Download Manager updates itself on Windows. It downloads a new version quietly, checks its signature, and installs it when no download is running. Turn this off or check right away in **Options → Updates**. If you have 4.2.0, install the current version once with the button above (your settings and downloads are kept); after that, updates are automatic.

## Install on Mac

1. Download **[DownloadManager-mac.dmg](https://github.com/aelbassuony/download-manager/releases/latest/download/DownloadManager-mac.dmg)** (the same version as Windows; works on Apple silicon and Intel Macs, macOS 14 or newer). Automatic updates are Windows-only for now, so on a Mac you install new versions by hand.
2. Open it and drag **Download Manager** into **Applications**.
3. Open Download Manager from Applications. The app isn't signed with an Apple developer ID yet, so macOS blocks the first start: go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Download Manager. You only do this once.
4. The **Add to browsers** guide opens Chrome's extensions page and a Finder window with the extension folder. Turn on **Developer mode** (top right) and drag the **Extension** folder onto the page. The folder lives in **Documents → Download Manager → Extension**.

The app lives in the menu bar. Click its icon to open the window.

**Updating from an older Mac version:** quit Download Manager from its menu-bar icon, drag the new one into Applications (replace the old one) and open it. Then open `chrome://extensions` in Chrome and click the reload arrow on Download Manager once.

**Is it safe?** The 4.2.0 installer was scanned on [VirusTotal](https://www.virustotal.com/gui/file/91dfdda7885deeab6ccf813fa3c5b53e63b1311291572d063b6fa6b771e24440): 59 of 60 antivirus engines found nothing. One engine (Gridinsoft) shows a generic "PUP" label, which it commonly gives to unsigned installers built with NSIS. Later versions are built the same way and haven't been scanned yet. You can check the file you downloaded against the SHA-256 in the release's `SHA256SUMS`; app updates are also checked against a digital signature before they install.

**Works with:** Chrome, Edge, Brave, Opera, Vivaldi · **Requires:** Windows 10 or 11 (64-bit), or macOS 14 or newer

## Uninstall

**Windows:** Settings → Apps → Download Manager → Uninstall.  
**Mac:** quit it from the menu-bar icon and drag Download Manager from Applications to the Bin.  
Then remove the extension from each browser's Extensions page.

## Third-party software

Download Manager includes [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org) (LGPL-3.0) and [Deno](https://deno.com) (MIT). Their licence texts are in the [LICENSES](LICENSES) folder and are installed with the app.

Please download only content you have the right to download.
