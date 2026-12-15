# Installing H3VR2: Cursed (Venture on PC)

*Русская версия: [INSTALL.md](INSTALL.md).*

It takes 1–2 minutes. No command line, no Python, Java or Android tools (version 1.0.0 needed them; 1.5.0 does not).

> **Important**
> - Works only in **Venture** on a Windows PC. It does not run on a standalone Quest.
> - You need **your own purchased** copy of H3VR2 in Venture, game version **20261210B**, Venture **0.3.0 (Alpha)**.
>   On another game version the mod stays off and says so in the log.
> - No game files are in this repository. The Mod Manager changes only your own copy of the game, on your PC,
>   and keeps the original.

## Option 1. Mod Manager with Cursed (easiest)

1. Download `H3VR2-Mod-Manager-cursed-1.1.3.zip` from [Releases](../../releases) → **Assets** (or the main file on Nexus Mods).
2. Unpack it and run `H3VR2-Mod-Manager-cursed-Setup.exe`. Windows may say "unknown publisher": **More info → Run anyway**.
   It installs itself into `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (no admin rights) and opens its window.
3. Close Venture and press **Install**. The Mod Manager finds the game, adds the mod loader to your copy and installs Cursed.
4. Start H3VR2 in Venture.

## Option 2. Mod only (`cursed.qmod`)

For players who already have [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager):

1. Download `cursed.qmod`.
2. Close Venture. In the Mod Manager: **Mods → Add mod (.qmod)**, or double-click the file, or drop it into the window.
3. Start H3VR2.

## Check that it works

Open the game log `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log` and look for the line that starts
with `Cursed:` and says how many hooks were set. In the game, put an M4 magazine into an AK.

## Settings

Mod Manager → **Mods → Cursed**: switches, sliders, sections and search, in 5 languages. Changes apply in a running
game within 1–2 seconds. Or edit `cursed.cfg` (in the game's ModData folder) with Notepad: `1` = on, `0` = off.

## Updating, game updates, uninstalling

- **Update:** the Mod Manager shows when a new version is out and updates itself; the edition with Cursed brings
  the new Cursed too. With the mod-only file: add the new `cursed.qmod` the same way.
- **Game update:** the mod is tied to one game version. After a game update wait for a new build; the Mod Manager
  warns you.
- **Uninstall:** Mod Manager → **Mods** → switch Cursed off or remove it; **Restore original game** removes the mod
  loader. Or Windows Settings → Apps → H3VR2 Mod Manager → Uninstall.

## Problems

Nexus Mods Bugs tab or comments, GitHub Issues, or Discord **immortal_souul**. Attach the game log
(above) and the Mod Manager log (Help → **Program logs**).
