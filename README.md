# Cursed for H3VR2

*Русский: [README.ru.md](README.ru.md)*

A single-player "cursed" mod in the spirit of CursedDLLs for **Hot Dogs, Horseshoes & Hand Grenades 2**
(Quest build, played on PC through **Venture**).

> The mod was made with AI (Claude) under the author's direction and tested by the author. It is not
> affiliated with the game's developers. No game files are stored or distributed here: a release contains
> the mod, a mod loader and a patcher that is applied to your own copy of the game.

**Current version: 1.0.0** — download `Cursed-1.0.0.zip` from [Releases](../../releases). Notes for every
version are in [docs/releases](docs/releases).

![AK with an M4 magazine](docs/images/shot1.jpg)

## Features

- Any round in any gun, magazine, speedloader or stripper clip.
- Any magazine in any magazine well; it seats fully at once.
- Any stripper clip in any clip slot, any attachment on any mount, anything in a pocket.
- The item spawner's "fill with this round" works for any magazine, clip or gun.
- Guns still work as designed: every gun keeps its own fire modes and rate of fire (no full auto added),
  and self-loaders cycle with foreign rounds exactly like with their native round.
- Every round keeps its own recoil.
- **Taking a foreign magazine out:** hold the magazine and press **A/X on that hand** — it comes out into
  your hand, in any gun, even if the magazine has no release button of its own.

| | |
|---|---|
| Game version | 20261204F (the mod stays off on other versions) |
| Platform | Venture on PC only (a patched APK does not run on a real Quest) |
| Mode | single player only; do not enable together with the H3MP2 multiplayer mod |

## Installation

Full step-by-step guide: **[INSTALL_EN.md](INSTALL_EN.md)** · [Инструкция (RU)](INSTALL.md)

1. Install Python 3.10+, Java JDK 17+ and Android build-tools 35.0.0+.
2. Unpack `Cursed-1.0.0.zip` and patch **your own** game APK with the mod loader:
   `cd patcher` → `python -m h3mp2 patch "<your com.rustltd.h3vr2.apk>" --loader ..\libmain.so -o h3vr2-modded.apk`
3. Drag the patched APK into the game's **Mods** tab in Venture, then drag `cursed.qmod` there too.
4. Start the game. The Venture log should contain `Cursed: поставлено 26, не вышло 0, запасных смещений 0`.

The patcher only swaps the game's `libmain.so` for the mod loader and re-signs **your own** APK with a key
created on your PC. It does not touch the manifest, game code or license checks. Never share your
patched APK.

## Settings

`cursed.cfg` is created on first start in
`%LOCALAPPDATA%\Venture\data\users\<id>\com.rustltd.h3vr2\external\ModData\com.rustltd.h3vr2\`.
Edit it with Notepad and restart the game; delete it to restore the defaults.

| Key | Default | What it does |
|---|---|---|
| `any_round` | 1 | any round: chamber, bolt, magazine, speedloader, clip |
| `any_magazine` | 1 | any magazine in any well |
| `magazine_snap` | 2 | foreign magazine: 2 — seats fully at once; 1 — enters at the start, push it in by hand; 0 — not pulled in |
| `any_clip` | 1 | any stripper clip in any clip slot |
| `any_mount` | 1 | any attachment on any mount |
| `pocket_any_size` | 1 | items of any size fit in a pocket |
| `pocket_anything` | 0 | anything at all fits in a pocket, even items the game keeps out of pockets |
| `cycle_any_round` | 1 | a foreign round cycles a self-loader exactly like the native one (same bolt travel and rate) |
| `foreign_recoil` | 1 | recoil of a foreign round: 1 — its own; 0 — like the gun's native round |
| `eject_any_length` | 1 | rounds and cases longer than the ejection port are still ejected (otherwise the gun jams) |
| `spawner_any_round` | 1 | the spawner's "fill with this round" works with any magazine, clip or gun |
| `log_hits` | 20 | how many hits of each check are written to the log |

## Known limits

- Saves with foreign rounds or magazines lose those items if loaded without the mod.
- Loot still spawns with native rounds.
- A removed foreign magazine does not go back into the same well for about a second.
- Tied to game version 20261204F: after a game update a new mod build is needed.

## How this mod was made

The mod was written with the AI assistant **Claude** (Anthropic) under my direction. I set what the mod
must do and how guns must behave, made every design decision, and tested every version in the headset
myself. I checked every gun class, magazine, clip, speedloader and attachment, and sent logs and videos
back after each test session. The AI wrote the code, analysed the game's code to find what to change, and
fixed the problems I found in testing. Version 1.0.0 was released only after a full headset test passed
with no errors. No AI-generated art, models, textures or audio are included; screenshots are from my own
gameplay recordings.

## License

© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on
GitHub and on my Nexus Mods page for it. You may play it, show it in videos and streams (name the mod, its
author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections.
Re-uploads, modified versions, translations and reusing the code need my permission — Discord:
**immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
