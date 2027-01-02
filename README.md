<p align="center"><a href="https://github.com/0xR4Y0/RaidReady/releases/latest"><img src="assets/banner.png" alt="RaidReady, a free Escape from Tarkov FPS optimizer for Windows" width="100%"></a></p>

<p align="center">
  <a href="https://github.com/0xR4Y0/RaidReady/releases/latest"><img src="https://img.shields.io/github/v/release/0xR4Y0/RaidReady?include_prereleases&label=Download&color=ff8f4f&labelColor=23262a&style=for-the-badge" alt="Download the latest version"></a>
  <img src="https://img.shields.io/badge/Windows%2011-64--bit-434950?labelColor=23262a&style=for-the-badge" alt="For 64-bit Windows 11">
  <img src="https://img.shields.io/badge/Built%20with-Rust-434950?labelColor=23262a&style=for-the-badge" alt="Built with Rust">
</p>

<h1 align="center">Escape from Tarkov FPS optimizer for Windows 11</h1>

RaidReady finds what's causing low FPS, stutter and FPS drops in Escape from Tarkov, explains it in plain English and helps you fix it. It checks your PC, Windows and Tarkov graphics settings, then shows your FPS after each raid with the likely reason for every dip.

**Free to download and use.** Pro is an optional €6.99 one-time upgrade for one PC. It adds Raid Mode every time you play, the full debrief for every raid, one-button Rewind, map comparison and the full network breakdown.

## Before and after

<p align="center"><img src="assets/before-after.webp" alt="Escape from Tarkov before and after RaidReady: 130 to 180 fps before, 190 to 235 fps after" width="100%"></p>

<sub>Tested with: Ryzen 7 9800X3D, RX 9070 XT, 48 GB DDR5. Before is what this PC usually ran at. After is the average fps range across its recorded raids. Results vary by PC, but RaidReady can help.</sub>

## Find out why Tarkov stutters

<p align="center"><img src="assets/debrief.webp" alt="Escape from Tarkov FPS chart showing what caused each FPS drop in a raid" width="100%"></p>

Leave RaidReady open while you play. Each raid gets its own debrief with average FPS, 1% lows, ping, loading times and a chart. Point at a red mark to see whether it was another app, your processor, your graphics card, memory or a loading hitch. Lag gets its own marks, and **Did it help?** compares your raids before and after every change you make.

**Tarkov ran better last week?** RaidReady saves how your PC is set up with every raid. When your fps clearly drops, **Rewind** shows what changed since your better raids and puts it back. If it was the Tarkov update, it says so.

## What it does for Tarkov performance

<table>
<tr>
<td width="50%" valign="top"><img src="assets/home.png" alt="Home page with a ready check, the last raid and things to fix"><br><b>Ready check</b><br>See at a glance if you're set for a raid, and what to sort first.</td>
<td width="50%" valign="top"><img src="assets/pc.png" alt="PC check for Escape from Tarkov showing CPU, GPU, RAM and monitor"><br><b>Honest PC check</b><br>Checks your RAM speed, monitor refresh rate, processor threads, drivers and more. It also tells you when an upgrade isn't worth it.</td>
</tr>
<tr>
<td valign="top"><img src="assets/tarkov.png" alt="Best Escape from Tarkov graphics settings picked for your PC"><br><b>Tarkov graphics settings</b><br>Presets for high FPS or visibility, picked for your hardware. Your old settings are backed up first.</td>
<td valign="top"><img src="assets/windows.png" alt="Windows 11 gaming optimisations as simple switches"><br><b>Windows 11 gaming tweaks</b><br>One rule: switch on means optimised. Switch it off and your old setting comes back.</td>
</tr>
<tr>
<td valign="top"><img src="assets/raids.png" alt="Tarkov raid history with map, server, ping and FPS"><br><b>Raid history</b><br>Every raid in Tarkov's own logs, with map, server, ping and loading time.</td>
<td valign="top"><img src="assets/raidmode.png" alt="Raid Mode keeping background apps off Tarkov's CPU cores"><br><b>Raid Mode</b><br>Gives Tarkov everything. Keeps other apps off its CPU cores, calms any that get busy, pauses Windows' own background jobs and puts it all back afterwards. <b>Max it out</b> sets everything up with one button. Discord is always left alone.</td>
</tr>
</table>

There's also a live monitor with a crash forecast, a network test, junk and startup cleanup, driver checks through Windows Update, and a console that shows every change the app makes.

<sub>The PC check and raids shown are from a real PC. The Windows and Raid Mode pages use sample data.</sub>

## Download and install

1. Download **RaidReady.zip** from the [latest release](https://github.com/0xR4Y0/RaidReady/releases/latest).
2. Extract the whole folder. Keep the files together.
3. Run **RaidReady.exe** and say yes to the admin prompt.

You only do this once. When a new version comes out, RaidReady shows **Update available**, and one button installs it and restarts the app.

> [!NOTE]
> Windows may say "Windows protected your PC", because the app isn't signed with a paid certificate yet. Check that you downloaded it from this page, then choose **More info** and **Run anyway**. Each release lists a SHA-256 checksum if you want to verify the file.

**You need** 64-bit Windows 11 and Escape from Tarkov. It has settings for AMD Radeon and NVIDIA GeForce cards, though NVIDIA is untested so far. Windows 10 hasn't been tested.

## Questions

<details>
<summary><b>How do I get more FPS in Escape from Tarkov?</b></summary><br>

Start with anything that's set up wrong: RAM below its rated speed, a monitor at the wrong refresh rate, old graphics drivers or heavy apps in the background. Then use Tarkov graphics settings that suit your PC. RaidReady checks all of these and lists the biggest wins first.
</details>

<details>
<summary><b>Why does Tarkov stutter on a good PC?</b></summary><br>

Tarkov leans hard on the processor and memory, so a fast graphics card alone doesn't stop stutter. Another app getting busy, memory filling up over a long session or loading during a raid can all cause it. The raid debrief shows which one is most likely for each dip.
</details>

<details>
<summary><b>Can it get me banned?</b></summary><br>

RaidReady doesn't inject anything, read the game's memory, change its program files or install a driver. It edits Tarkov's own settings file, only while the game is closed. FPS comes from Windows' own frame events, the method Intel's PresentMon uses.

It's still an unofficial tool, and nobody outside Battlestate Games and BattlEye can promise how they treat other software.
</details>

<details>
<summary><b>Why does it need admin rights?</b></summary><br>

Some of the Windows settings it changes, the frame events it reads and driver installs all need them.
</details>

<details>
<summary><b>Will it double my FPS?</b></summary><br>

No. The biggest gains come from fixing something that's wrong, like RAM running below its rated speed or a monitor stuck at a low refresh rate. If your PC is already set up well, expect small gains and fewer stutters.
</details>

<details>
<summary><b>Does it send my data anywhere?</b></summary><br>

Your scans, raids and settings stay on your PC. There are no accounts, ads or tracking. The [privacy policy](docs/PRIVACY.md) lists every time the app goes online.
</details>

<details>
<summary><b>How do I undo everything?</b></summary><br>

Go to Settings and press **Undo everything**. It puts back your Windows settings, graphics driver settings, DNS, page file, startup apps and power plan. Restart your PC afterwards.

For Tarkov's graphics settings, go to the Tarkov settings page, then **Backups**.

Deleted junk files can't be brought back, and removed apps have to be reinstalled from the Microsoft Store. To uninstall, undo everything, close RaidReady and delete its folder.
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
