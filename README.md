# H3VR2: Cursed

**English** | [Русский](README.ru.md) | [Polski](README.pl.md) | [Deutsch](README.de.md) | [Español](README.es.md)

**Current version: 1.7.6.** Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-cursed/releases) · Nexus Mods
(link below once the game page is approved). Three files: **Mod Manager with Cursed** (one installer, easiest) or
**Cursed - mod only** (`.qmod` for Venture, `.zip` for RETUBED) for players who already have [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager).

A "cursed" mod in the spirit of CursedDLLs for **Hot Dogs, Horseshoes & Hand Grenades 2** (played
on a Windows PC through **Venture** or **RETUBED**): any round, magazine, clip and attachment fits anything, and guns still work as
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

### Handfuls of rounds, like in the first game (new)
- **Mixed calibers in one hand:** rounds of any caliber gather into one handful, in the hand and in a pocket.
- **Big handfuls:** up to 50 rounds in one handful and in one pocket (0 = as in the game, or 2–200).
- **Fast loading by hand:** touch a magazine, a stripper clip, a speedloader or the open cylinder of a revolver with a handful, and as many rounds as fit go in at once.

### Magazines and clips
- Any magazine in any magazine well. It seats fully at once, enters at the start for you to push in, or is
  not pulled in at all: your choice.
- **Taking a foreign magazine out:** press **A/X on the hand holding the magazine**: it comes out into your hand,
  even from a gun whose own release would not let it go.
- Any stripper clip in any clip slot.

### Attachments and pockets
- Any attachment on any mount: rails, threads, special mounts.
- **Attachments on top of each other** (optional): several sights in one spot, rail items without gaps, a second
  suppressor on the same threads.
- **Suppressor on suppressor** (optional): every suppressor gets threads at its front. Build a barrel three metres
  long; the bullet leaves from the last device.
  Anything screwed on all the way holds through every shot, even a single suppressor or one for a smaller caliber.
- Items of any size fit in a pocket; optionally, anything at all does.

### Firing (optional)
- **Full auto:** hold the trigger and semi-automatic rifles, pistols and double-action revolvers fire a burst
  (never on safe; guns with their own auto or burst mode are left alone). Off by default.
- Rate of fire (120–1200 rounds a minute) and burst length (2–10 rounds) for full auto.
- Recoil strength of every self-loader, 0–300 %, and a separate strength for foreign rounds.

### Settings, right in the game
- **Every setting changes in a running game** within a second or two: no restarts.
- Change them in **H3VR2 Mod Manager** (sections and search, five languages), or in `cursed.cfg` with Notepad.
  New settings from an update are added to your `cursed.cfg` by themselves.

![Cursed settings in H3VR2 Mod Manager](docs/images/manager_cursed_settings_en.jpg)

### Works with our other mods
Cursed works on its own and together with [H3VR2: Hands of a Pro](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro)
and the [H3MP2](https://github.com/ImmortalSouull/h3mp2) multiplayer mod. Each player's Cursed
settings are their own.

## What's new

- **[1.7.6: what is new and what is fixed](docs/releases/v1.7.6.md)**
- [Changelog of every version](docs/CHANGELOG.md)

## Requirements

- Your own purchased copy of H3VR2, game version **20261215C**, in **Venture 0.3.0 or newer**, or in **RETUBED** on a
  Windows PC. Every game version needs its own build of the mod.
- **PC only.** It does not run on a standalone Quest.

No game files are stored or distributed here. The Mod Manager adds the mod loader to **your own** copy of the
game (it keeps the original); it does not touch the game's code or license checks.

## Installation

**Option 1 — Mod Manager with Cursed (easiest).** Download `H3VR2-Mod-Manager-cursed-1.3.0.zip`, unpack it, run the
`Setup.exe` inside, close the game and press **Install loader and Cursed**: it puts the mod loader and Cursed into your game. Start H3VR2.

**Option 2 — mod only.** Download `cursed.qmod` (Venture) or `ImmortalSouull-Cursed-1.7.6.zip` (RETUBED). Install [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager)
(the installer without mods), then open the file with it (double-click or **Add mod**).

Step by step: [INSTALL_EN.md](INSTALL_EN.md) · [Инструкция (RU)](INSTALL.md)

## Known limits

- Saves with foreign rounds or magazines lose those items if loaded without the mod.
- Loot still spawns with native rounds.
- A handful bigger than the game's own, saved and then loaded without the mod, may not come back. Split big handfuls
  before removing the mod.
- Tied to game version 20261215C: after a game update a new mod build is needed (the Mod Manager tells you).

## How this mod was made (how AI was used)

The mod is written with the AI assistant **Claude** (Anthropic) under my direction. I set what the mod must do
and how guns must behave, make every design decision, and test the mod in the headset myself, sending logs and
videos back after each test session. The AI writes the code, analyses the game's code to find what to change,
and fixes the problems found in testing. Version 1.0.0 came out only after a full headset test passed with no
errors. The settings added in 1.1–1.7 have had less headset testing than 1.0.0, so please report anything odd. No AI-generated art, models, textures or audio are
included; screenshots are from my own gameplay recordings. Cursed is not affiliated with the game's developers.

## License

© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on
GitHub and on its Nexus Mods page. You may play it, show it in videos and streams (name the mod, its
author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections.
Re-uploads, modified versions, translations and reusing the code need my permission — Discord:
**immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
