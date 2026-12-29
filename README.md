<p align="center"><a href="https://github.com/0xR4Y0/RaidReady/releases/latest"><img src="assets/banner.png" alt="RaidReady: find out what's holding your PC back in Escape from Tarkov, then fix it" width="100%"></a></p>

<p align="center">
  <a href="https://github.com/0xR4Y0/RaidReady/releases/latest"><img src="https://img.shields.io/github/v/release/0xR4Y0/RaidReady?include_prereleases&label=Download&color=ff8f4f&labelColor=23262a&style=for-the-badge" alt="Download the latest version"></a>
  <img src="https://img.shields.io/badge/Windows%2011-64--bit-434950?labelColor=23262a&style=for-the-badge" alt="For 64-bit Windows 11">
  <img src="https://img.shields.io/badge/Built%20with-Rust-434950?labelColor=23262a&style=for-the-badge" alt="Built with Rust">
</p>

RaidReady scans your PC for the settings that cost you fps in Escape from Tarkov, explains each one in plain English and helps you fix it. After a raid it shows your fps and the likely reason for every dip.

**It's an early preview, and every feature is free while it lasts.**

## See what caused every fps dip

<p align="center"><img src="assets/debrief.gif" alt="Pointing at dips on a raid's fps chart to see what caused each one" width="100%"></p>

Leave RaidReady open while you play. Each raid gets its own debrief with average fps, 1% lows, ping, loading times and a chart. Point at a red mark to see whether it was another app, your processor, your graphics card, memory or a loading hitch.

## What it does

<table>
<tr>
<td width="50%" valign="top"><img src="assets/home.png" alt="Home page with a ready check, the last raid and things to fix"><br><b>Ready check</b><br>See at a glance if you're set for a raid, and what to sort first.</td>
<td width="50%" valign="top"><img src="assets/pc.png" alt="Each PC part with its status"><br><b>Honest PC check</b><br>Checks your RAM speed, monitor refresh rate, processor threads, drivers and more. It also tells you when an upgrade isn't worth it.</td>
</tr>
<tr>
<td valign="top"><img src="assets/tarkov.png" alt="Tarkov graphics settings laid out like the game's menu"><br><b>Tarkov settings</b><br>Presets picked for your hardware. Your old settings are backed up first.</td>
<td valign="top"><img src="assets/windows.png" alt="Windows options as simple switches"><br><b>Windows tune-up</b><br>One rule: switch on means optimised. Switch it off and your old setting comes back.</td>
</tr>
<tr>
<td valign="top"><img src="assets/raids.png" alt="List of raids with map, server, ping and fps"><br><b>Raid history</b><br>Every raid in Tarkov's own logs, with map, server, ping and loading time.</td>
<td valign="top"><img src="assets/raidmode.png" alt="Raid Mode settings"><br><b>Raid Mode</b><br>Keeps other apps off Tarkov's cores, calms any that get busy, and puts everything back afterwards. Discord is always left alone.</td>
</tr>
</table>

There's also a live monitor with a crash forecast, a network test, junk and startup cleanup, driver checks through Windows Update, and a console that shows every change the app makes.

<sub>Screenshots use sample data.</sub>

## Get started

1. Download **RaidReady.zip** from the [latest release](https://github.com/0xR4Y0/RaidReady/releases/latest).
2. Extract the whole folder. Keep the files together.
3. Run **RaidReady.exe** and say yes to the admin prompt.

> [!NOTE]
> Windows may say "Windows protected your PC", because the app isn't signed with a paid certificate yet. Check that you downloaded it from this page, then choose **More info** and **Run anyway**. Each release lists a SHA-256 checksum if you want to verify the file.

**You need** 64-bit Windows 11 and Escape from Tarkov. Windows 10 hasn't been tested.

## Questions

<details>
<summary><b>Can it get me banned?</b></summary><br>

RaidReady doesn't inject anything, read the game's memory, change its program files or install a driver. It edits Tarkov's own settings file, only while the game is closed. Fps comes from Windows' own frame events, the method Intel's PresentMon uses.

It's still an unofficial tool, and nobody outside Battlestate Games and BattlEye can promise how they treat other software.
</details>

<details>
<summary><b>Why does it need admin rights?</b></summary><br>

Some of the Windows settings it changes, the frame events it reads and driver installs all need them.
</details>

<details>
<summary><b>Will it double my fps?</b></summary><br>

No. The biggest gains come from fixing something that's wrong, like RAM running below its rated speed or a monitor stuck at a low refresh rate. If your PC is already set up well, expect small gains and fewer stutters.
</details>

<details>
<summary><b>Does it send my data anywhere?</b></summary><br>

Your scans, raids and settings stay on your PC. There are no accounts, ads or tracking. The [privacy policy](docs/PRIVACY.md) lists every time the app goes online.
</details>

<details>
<summary><b>How do I undo everything?</b></summary><br>

- **Windows settings:** Windows page, then **Undo all**.
- **Tarkov settings:** Tarkov settings page, then **Backups**.
- **Power plan:** Raid Mode page, then **Remove it**.

Deleted junk files can't be brought back, and removed apps have to be reinstalled from the Microsoft Store. To uninstall, undo your changes, close RaidReady and delete its folder.
</details>

<details>
<summary><b>Is it open source?</b></summary><br>

No. This page has the downloads, documents and issue tracker. The console in Settings shows every change the app makes, as it happens.
</details>

## Help test it

So far RaidReady has been tried on one AMD PC. If you have an **NVIDIA card** or an **Intel processor**, your feedback helps most.

[Report a problem](https://github.com/0xR4Y0/RaidReady/issues/new?template=bug.yml) or [suggest an idea](https://github.com/0xR4Y0/RaidReady/issues/new?template=idea.yml).

---

<sub>[Terms](docs/TERMS.md) &nbsp; [Privacy](docs/PRIVACY.md) &nbsp; [Third-party licences](docs/THIRD-PARTY.txt) &nbsp; [Changelog](CHANGELOG.md)</sub>

<sub>RaidReady is unofficial. It isn't made, approved or supported by Battlestate Games. Escape from Tarkov is a trademark of its owner.</sub>
