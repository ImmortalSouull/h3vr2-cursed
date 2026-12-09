# Cursed for H3VR2

*Русский: [README.ru.md](README.ru.md)*

> **In development — files are not distributed yet.**
> Cursed is being reworked for its next release (version 1.4, together with the
> [H3MP2](https://github.com/ImmortalSouull/h3mp2) multiplayer mod and H3VR2 Mod Manager), so there is nothing to
> download for now. This page shows what is coming. Press **Watch → Custom → Releases** (or **Star**) to be
> notified when it comes out.

A "cursed" mod in the spirit of CursedDLLs for **Hot Dogs, Horseshoes & Hand Grenades 2** (Quest build, played
on PC through **Venture**): any round, magazine, clip and attachment fits anything, and guns still work as
designed.

| | |
|---|---|
| ![AK with an M4 magazine](docs/images/shot1.jpg) | ![A foreign magazine in an AK](docs/images/shot2.jpg) |
| ![Another foreign magazine in an AK](docs/images/shot3.jpg) | ![Foreign rounds and magazines](docs/images/shot4.jpg) |

## What you get

### Rounds
- Any round in any gun: in the chamber, into the bolt by hand and from clips, in magazines and speedloaders.
  Each of these can be switched on or off by itself.
- Self-loaders cycle with a foreign round exactly like with their native one: same bolt travel and rate of fire.
- Every round keeps its own recoil (or, if you like, the gun's native recoil); rounds and cases longer than the
  ejection port are still ejected.
- The item spawner's "fill with this round" works for any magazine, clip or gun.

### Magazines and clips
- Any magazine in any magazine well. It seats fully at once, enters at the start for you to push in, or is
  not pulled in at all: your choice.
- **Taking a foreign magazine out:** press **A/X on the hand holding the gun**: it comes out into your hand,
  even from a gun whose own release would not let it go.
- Any stripper clip in any clip slot.

### Attachments and pockets
- Any attachment on any mount: rails, threads, special mounts.
- **Attachments on top of each other** (optional): several sights in one spot, rail items without gaps, a second
  suppressor on the same threads.
- **Suppressor on suppressor** (optional): every suppressor and muzzle device gets threads at its front. Build a
  barrel three metres long; the bullet leaves from the last device.
- Items of any size fit in a pocket; optionally, anything at all does.

### Firing (optional)
- **Full auto:** hold the trigger and semi-automatic rifles, pistols and double-action revolvers fire a burst
  (never on safe; guns with their own auto or burst mode are left alone). Off by default.
- Rate of fire (120–1200 rounds a minute) and burst length (2–10 rounds) for full auto.
- Recoil strength of every self-loader, 0–300 %, and a separate strength for foreign rounds.

### Settings, right in the game
- **Every setting changes in a running game** within a second or two: no restarts.
- Change them in **H3VR2 Mod Manager** (sections and search, five languages), in the settings menu on your
  wrist in the headset (with H3MP2), or in `cursed.cfg` with Notepad.

![Cursed settings in H3VR2 Mod Manager](docs/images/manager_cursed_settings_en.jpg)

### Works with H3MP2
Cursed works on its own and together with the [H3MP2](https://github.com/ImmortalSouull/h3mp2) multiplayer
mod. Each player's Cursed settings are their own.

## What you will need

| | |
|---|---|
| Game | H3VR2, version 20261204F (the mod stays off on other versions) |
| Platform | Venture on a Windows PC (a patched APK does not run on a real Quest) |
| Setup | H3VR2 Mod Manager adds the mod loader to **your own** copy of the game in one click |

No game files are stored or distributed here. The mod loader only swaps the game's `libmain.so` in your own
copy of the game and re-signs it with a key created on your PC; it does not touch the game's code or license
checks.

Installation guides (for when the files are out): [INSTALL_EN.md](INSTALL_EN.md) · [Инструкция (RU)](INSTALL.md)

## Known limits

- Saves with foreign rounds or magazines lose those items if loaded without the mod.
- Loot still spawns with native rounds.
- "Suppressor on suppressor" turned on mid-game gives threads only to suppressors that appear after that.
- Tied to game version 20261204F: after a game update a new mod build is needed.

## How this mod is made

The mod is written with the AI assistant **Claude** (Anthropic) under my direction. I set what the mod must do
and how guns must behave, make every design decision, and test the mod in the headset myself, sending logs and
videos back after each test session. The AI writes the code, analyses the game's code to find what to change,
and fixes the problems found in testing. Version 1.0.0 came out only after a full headset test passed with no
errors; the next version goes through the same test. No AI-generated art, models, textures or audio are
included; screenshots are from my own gameplay recordings. Cursed is not affiliated with the game's developers.

## License

© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on
GitHub and on my Nexus Mods page for it. You may play it, show it in videos and streams (name the mod, its
author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections.
Re-uploads, modified versions, translations and reusing the code need my permission — Discord:
**immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
