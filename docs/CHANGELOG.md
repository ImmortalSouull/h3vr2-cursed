# H3VR2: Cursed — changelog

*Русский: [CHANGELOG.ru.md](CHANGELOG.ru.md)*

Every public version of Cursed, the newest first. Files and checksums are in the notes of each version.

## 1.7.6 (24 December 2026)

Game: 20261215C · [Notes and files](https://github.com/ImmortalSouull/h3vr2-cursed/releases/tag/v1.7.6)

### New
- **RETUBED:** Cursed now also runs in RETUBED, the PC VR version of the game, with the same settings.
- **Mixed calibers in one hand** (`palm_any_round`, on): rounds of any caliber gather into one handful, in the hand and in a
  pocket, like in the first game.
- **Big handfuls** (`round_stack`, 50): up to 50 rounds in one handful and in one pocket (0 = as in the game, or 2–200).
- **Fast loading by hand** (`fast_load`, on): touch a magazine, a stripper clip, a speedloader or the open cylinder of a
  revolver with a handful, and as many rounds as fit go in at once.
- **A detailed log for bug reports:** with the line `log_detail=1` in `cursed.cfg` the mod writes down step by step what it
  does. There are no player names and no folders of your PC in it.

You can change the three settings for handfuls in the Mod Manager or in `cursed.cfg`, also in a running game.

### Changed
- **Recoil strength:** the recoil settings (`recoil_scale`, `foreign_recoil_scale`) now change the **whole** kick of a
  self-loading gun. If you had set your own strength, you will feel it more than before; 100 % is the plain game, as always.
- The mod file now names ImmortalSouull as its author (it said H3MP2).

### Bug fixes

#### Suppressors and muzzle devices
- **With "Suppressor on suppressor" on, nothing screwed on all the way comes off when you shoot,** not even a single
  suppressor or one for a smaller caliber. Before, high pressure or a small bore took it off with the first shots. The setting
  (`muzzle_chain`) is off by default. While it is off, only devices that fit the gun thanks to the mod hold this way; for the
  others the game's own rule stays.
- A chain of suppressors put on or taken off in one piece now counts right. Before, a suppressor you then added did not
  muffle, and the shot left from under it. When you took the front one off, flash and bullet still came out of the air
  where it had been.
- "Suppressor on suppressor" turned on mid-game now also works at once for suppressors that are already in the world, loose or on a gun.
- A chain is now saved and loaded together. In saves made with 1.5.0, where its front suppressors came back stuck on the
  gun, they sit on their threads again.
- When you clear the guns away from the wrist menu, their suppressors stay, and you can build on them again. Before, the
  next one screwed onto such a suppressor hung in the air, joined to nothing. The plain game has the same fault with a flash
  hider and its quick-release suppressor; that is fixed too.

#### Recoil
- At 0 % a self-loading gun really has no kick now, and 300 % is three times as strong. Before, a G17 at 0 % still jumped by
  12° instead of 17°, and 300 % gave only about 1.8 times.

#### Attachments
- With "Attachments on top of each other" on (`stack_attachments`, off by default), you can put a second sight or suppressor
  onto a taken place **by hand**. Before, it bumped into the first one. Now it goes through it and sits on the same place.

#### Magazines and rounds
- A foreign magazine goes in to the end and stays there. In 1.5.0, one pushed into an AK (or another gun whose magazine is
  rocked in) often stopped part of the way or fell out again. In other guns it popped out now and then, right after it went in.
- With "Any round" switched off, a foreign round still in the chamber comes out with the bolt. Before, it blocked the gun
  or disappeared.
- The .45-70 blank fires without errors in every gun.
- The page of 1.5.0 and the comment in `cursed.cfg` named the wrong hand: a foreign magazine comes out with A/X on the hand
  that holds the **magazine**, not the gun.

#### Saves and pockets
- A save comes back whole, whatever the settings are now: attachments, magazines and rounds that a switched-off setting
  would not allow stay where they were. Before, they were stuck on the gun or gone.
- A big item in a pocket stays there after loading and after a change of scene, also with the pocket settings switched off.

#### Together with H3MP2
- A gun you hand to another player keeps its suppressor chain, stacked attachments and foreign parts, even if that player has
  these settings off. Both players need Cursed 1.7.6.

#### Start and settings
- Venture: removed the likely cause of a rare crash while the game was starting.
- If `cursed.cfg` cannot be read at the start, the mod leaves the file alone. Before, it wrote the default settings over it.

## 1.5.0 (15 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3vr2-cursed/releases/tag/v1.5.0)

### New since 1.0.0
- Works on game version 20261210B (1.0.0 was for 20261204F).
- Settings change in a running game within 1–2 seconds (Mod Manager, or `cursed.cfg`). No restarts.
- "Any round" can be switched separately for the chamber, the bolt by hand and clips, magazines and speedloaders.
- Recoil strength of every self-loader (0–300 %) and a separate strength for foreign rounds.
- Optional full auto for semi-automatic guns (off by default), with rate of fire (120–1200/min) and burst length (2–10).
- A foreign magazine seats fully, enters at the start, or is not pulled in at all: your choice. The A/X release can be switched off.
- Optional: attachments on top of each other (several sights in one spot, a second suppressor on the same threads).
- Optional: suppressor on suppressor (every muzzle device gets threads at its front).
- New settings from an update are added to your existing `cursed.cfg` by themselves.

## 1.0.0 (7 December 2026, first release)

Game: 20261204F · [Notes and files](https://github.com/ImmortalSouull/h3vr2-cursed/releases/tag/v1.0.0)

### What's in it
- Any round in any gun, magazine, speedloader or stripper clip; any magazine in any well; any clip in any
  slot; any attachment on any mount; anything in a pocket; the spawner fills any magazine with any round.
- Guns keep their own fire modes and rate; self-loaders cycle with foreign rounds like with native ones.
- A foreign magazine comes out with A/X on the hand that holds it.
- Every round keeps its own recoil; long cases are still ejected.
