# Sade Dock

A lightweight dock and top bar for Windows 11. It is written in Rust, comes as a single file and uses about 50 MB of memory.

**[Download Sade Dock](https://github.com/SrknArda1/sade-dock/raw/main/yayin/sade-dock.exe)** (about 2.5 MB, no installer)

![Sade Dock with the Dot look: the top bar and an incoming notification above, the dock below](images/cover.webp)

The interface is available in English and Turkish. It follows the language of Windows, and you can change it on the **Behavior** page in Settings. "Sade" is Turkish for "plain".

## What it does

- **Dock:** Pin your apps and drag them into the order you want. Hovering shows previews of open windows, and unread notifications appear as a number on the icon.
- **Top bar:** Music, notifications, volume, battery and quick settings sit at the top of the screen. Drag the icons to rearrange them.
- **Start menu:** Finds apps and files, and solves the sums you type.
- **Notifications:** New messages slide down from the top. Click one to open its app.
- **Music:** Shows the cover and a waveform progress bar. You can seek and change the volume right there. If a video is open in your browser at the same time, it gets its own controls.
- **Clock:** A large clock with the date and a calendar.
- **Task manager:** Shows how much memory each app uses and closes the ones you don't want.
- **Screen time:** Shows how long you spent in each app by day, week, month and year.
- **Clipboard history:** Lists the text you copied recently and pastes the one you click.
- **Gets out of the way in games:** The dock, the top bar and the shortcuts switch off in full-screen games.

## Looks

There are eight built-in looks. Switch between them with one click on the **Appearance** page in Settings. Only the look you pick is kept in memory.

| Classic | Dot |
| :---: | :---: |
| <img src="images/look-classic.webp" alt="Classic look" width="420"> | <img src="images/look-dot.webp" alt="Dot look" width="420"> |
| **Liquid** | **Glass** |
| <img src="images/look-liquid.webp" alt="Liquid look" width="420"> | <img src="images/look-glass.webp" alt="Glass look" width="420"> |
| **Drawer** | **String** |
| <img src="images/look-drawer.webp" alt="Drawer look" width="420"> | <img src="images/look-string.webp" alt="String look" width="420"> |
| **Flipboard** | **Glow** |
| <img src="images/look-flipboard.webp" alt="Flipboard look" width="420"> | <img src="images/look-glow.webp" alt="Glow look" width="420"> |

Dot, Liquid, String and Glow move with the sound of your music. You can turn this off in Settings. Colors, sizes, corners and the font can be changed separately.

## Panels

| Start and search | Quick settings |
| :---: | :---: |
| <img src="images/panel-start.webp" alt="Start menu" width="420"> | <img src="images/panel-quick-settings.webp" alt="Quick settings" width="420"> |
| **Music** | **Notifications** |
| <img src="images/panel-music.webp" alt="Music panel" width="420"> | <img src="images/panel-notifications.webp" alt="Notifications panel" width="420"> |
| **Task manager** | **Screen time** |
| <img src="images/panel-task-manager.webp" alt="Task manager" width="420"> | <img src="images/panel-screen-time.webp" alt="Screen time" width="420"> |
| **Clock and calendar** | **Internet** |
| <img src="images/panel-clock.webp" alt="Clock and calendar" width="420"> | <img src="images/panel-internet.webp" alt="Wi-Fi networks" width="420"> |

These pictures were drawn by the dock's own drawing code, using sample apps and sample data.

## Installation

1. Download [sade-dock.exe](https://github.com/SrknArda1/sade-dock/raw/main/yayin/sade-dock.exe) and put it in a permanent folder, for example `C:\Apps\SadeDock`.
2. Double-click the file. The dock opens right away.
3. To start it with Windows, right-click an empty part of the dock and choose **Start with Windows**.

You need Windows 11 (64-bit). It has not been tested on Windows 10. If you have more than one screen, the dock stays on the main one.

### If Windows shows a warning

The program is not digitally signed, so Windows may show "Windows protected your PC". Click **More info** and then **Run anyway** to open it. On computers with Smart App Control turned on, unsigned programs may not open at all.

You can check in PowerShell that your download matches the file published here. The result should be the same as the `sha256` line in [surum.txt](yayin/surum.txt):

```powershell
Get-FileHash .\sade-dock.exe
```

### Updates

When a new version is out, a download icon appears in the dock. Click it and the new version is downloaded, checked against `surum.txt` and installed. Your settings stay as they are.

## Shortcuts

| Keys | Opens |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>Space</kbd> | App and file search |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>A</kbd> | Quick settings |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | Sound panel |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>N</kbd> | Notifications |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> | Clipboard history |
| <kbd>Alt</kbd> + <kbd>1</kbd> … <kbd>9</kbd> | Apps in the dock (off by default) |

All of them can be turned on or off on the **Shortcuts** page in Settings.

## Privacy

Sade Dock has no accounts and no ads, and it does not collect usage data.

- **What you copy** is kept in memory only. It is never written to disk and is gone when the dock closes.
- **Screen time** is stored only on your computer. Window titles and the sites you visit are not recorded. You can delete the records from the panel or turn the counter off.
- **The internet** is used in three cases:
  - It looks at this repository at startup and every six hours to see if there is a new version. You can turn this off in Settings.
  - It downloads the new version when you ask for it.
  - It downloads the icons on the AI sites page once, from Google or, if they are missing there, from the site itself. Google only receives the names of those sites.

The source code is not in this repository at the moment. Only the program itself is published here.

## Uninstalling

1. Right-click the dock and turn off **Start with Windows** if it is checked.
2. Choose **Close Sade Dock** from the same menu. The Windows taskbar comes back.
3. Delete `sade-dock.exe` and the `%APPDATA%\SadeDock` folder.

## Something wrong?

[Open an issue](https://github.com/SrknArda1/sade-dock/issues/new) and describe what you were doing when it happened. Please include your Windows version and, if you can, a screenshot.
