# Installing H3VR2: Cursed (Venture or RETUBED on PC)

*Русская версия: [INSTALL.md](INSTALL.md).*

It takes 1–2 minutes. No command line, no Python, Java or Android tools (version 1.0.0 needed them; newer versions do not).

> **Important**
> - Works in **Venture** and **RETUBED** on a Windows PC. It does not run on a standalone Quest.
> - You need **your own purchased** copy of H3VR2, game version **20261215C**, in Venture **0.3.0 or newer**, or in RETUBED.
>   Every game version needs its own build of the mod.
> - No game files are in this repository. The Mod Manager changes only your own copy of the game, on your PC,
>   and keeps the original.

## Option 1. Mod Manager with Cursed (easiest)

1. Download `H3VR2-Mod-Manager-cursed-1.3.0.zip` from [Releases](../../releases) → **Assets** (or the main file on Nexus Mods).
2. Unpack it and run `H3VR2-Mod-Manager-cursed-Setup.exe`. Windows may say "unknown publisher": **More info → Run anyway**.
   It installs itself into `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (no admin rights) and opens its window.
3. Close Venture and press **Install loader and Cursed**. The Mod Manager finds the game, adds the mod loader to your copy and installs Cursed.
4. Start H3VR2 in Venture.

**If you play in RETUBED (the PC VR version):**
1. Open RETUBED once and let it build the game from your own copy of H3VR2, then close the game.
2. Run the same setup. If both Venture and RETUBED are on the PC, the program asks which one you play in; you can
   switch at any time on the "Status" page.
3. If mods are off in RETUBED, press **"Turn mods on"**: RETUBED downloads its own mod loader (BepInEx).
4. On the **"Mods"** page press **"Install"** next to Cursed.

## Option 2. Mod only

For players who already have [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager):

1. Download `cursed.qmod` (Venture) or `ImmortalSouull-Cursed-1.7.6.zip` (RETUBED).
2. Close the game. In the Mod Manager: **Mods → Add mod**, or double-click the file, or drop it into the window.
3. Start H3VR2.

## Check that it works

Open the game log `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log` and look for the line that starts
with `Cursed:` and says how many hooks were set (RETUBED: `BepInEx\LogOutput.log`). In the game, put an M4 magazine into an AK.

## Settings

Mod Manager → **Mods → Cursed**: switches, sliders, sections and search, in 5 languages. Changes apply in a running
game within 1–2 seconds. Or edit `cursed.cfg` (Venture: in the game's ModData folder; RETUBED: `BepInEx\config`) with Notepad: `1` = on, `0` = off.

## Updating, game updates, uninstalling

- **Update:** the Mod Manager shows when a new version is out and updates itself; the edition with Cursed brings
  the new Cursed too. With the mod-only file: add the new file the same way.
- **Game update:** the mod is tied to one game version. After a game update wait for a new build; the Mod Manager
  warns you.
- **Uninstall:** Mod Manager → **Mods** → switch Cursed off or remove it; **Restore original game** removes the mod
  loader. Or Windows Settings → Apps → H3VR2 Mod Manager → Uninstall.

## Problems

Nexus Mods Bugs tab or comments, GitHub Issues, or Discord **immortal_souul**. Attach the game log
(above) and the Mod Manager log (Help → **Program logs**).
