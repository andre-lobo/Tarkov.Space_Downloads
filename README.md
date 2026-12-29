# Tarkov.space Downloads

The official Windows apps of [Tarkov.space](https://www.tarkov.space), the Escape from Tarkov
companion with quests, items, barters, crafts, Hideout and maps in English and Portuguese.

Every app is published here, under [Releases](https://github.com/andre-lobo/Tarkov.Space_Downloads/releases).

<!-- downloads:start -->
| App | Version | Download | Size |
| --- | --- | --- | --- |
| **Tarkov.space Desktop** | 0.1.10 | [TarkovSpaceDesktop-Setup.exe](https://github.com/andre-lobo/Tarkov.Space_Downloads/releases/download/desktop-v0.1.10/TarkovSpaceDesktop-Setup.exe) | 1.4 MB |
| **Tarkov.space Tools** | 1.1.1 | [TarkovSpace_Tools.exe](https://github.com/andre-lobo/Tarkov.Space_Downloads/releases/download/tools-v1.1.1/TarkovSpace_Tools.exe) | 4.4 MB |
<!-- downloads:end -->

All apps are free and made for Windows 10 and 11, 64-bit.

## Tarkov.space Desktop

The website as a regular Windows app. Open it whenever you want, with the game running or not.

- A global hotkey, which you choose, brings the window to the front and hides it again, so you
  can check an objective or find an item without alt-tabbing.
- You stay signed in, and your quest progress is the same as on the website.
- Capture the screen to sync quests and your character, only when you ask for it.
- Tells you when there is a new version.

![Tarkov.space Desktop](images/desktop.webp)

More about it: [tarkov.space/download](https://www.tarkov.space/download)

## Tarkov.space Tools

Two small tools in one window, in English and Portuguese. Nothing to install: download the
file and open it.

**Raid Vision** changes the gamma, brightness and contrast of your monitor. Save one preset
for each map or time of day and switch between them with hotkeys while you play. It works on
one display or all of them, on all colors or each one separately, and imports the presets you
already have in Gapa / Gamma Panel. Your normal colors come back when you close the app.

**Raid Monitor** shows which server you joined and compares it with your previous match. If
your PMC died and you went back in as SCAV, it tells you whether the SCAV joined the raid
your PMC was in, on screen and with a sound. It also keeps your last 10 matches and can send
each raid to you on Discord.

| Raid Vision | Raid Monitor |
| --- | --- |
| ![Raid Vision](images/raid-vision.webp) | ![Raid Monitor](images/raid-monitor.webp) |

More about it: [tarkov.space/tools](https://www.tarkov.space/tools) ·
Source code: [Tarkov.space_Tools](https://github.com/andre-lobo/Tarkov.space_Tools)

## Do they touch the game?

No. Neither app injects code into Escape from Tarkov, reads its memory or changes its files.

- **Desktop** is a normal window that shows the website. When you ask it to sync, it reads a
  picture of the screen, like a screenshot.
- **Tools** reads the log files the game writes to its own folder, and sets the color curve of
  the monitor through Windows.

They are not made by Battlestate Games, and we cannot speak for its rules.

## Windows shows a warning when I open the file

The files are not digitally signed yet, so Windows SmartScreen may say it protected your PC.
Click **More info** and then **Run anyway**.

To confirm that the file is the one published here, compare its SHA-256 with the one in the
release notes:

```powershell
Get-FileHash .\TarkovSpace_Tools.exe
```

## Help

Questions, problems and ideas: [tarkov.space/contact](https://www.tarkov.space/contact)

---

Tarkov.space is a fan project and is not affiliated with Battlestate Games.
Escape from Tarkov is a trademark of Battlestate Games Limited.
