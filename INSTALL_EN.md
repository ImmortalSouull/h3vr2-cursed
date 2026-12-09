# Installing Cursed for H3VR2 (Venture on PC)

> **Cursed is in development right now — files are not distributed yet.** This guide is for version 1.0.0;
> the next version installs through H3VR2 Mod Manager in one click, and this guide will be updated with it.

*Русская версия: [INSTALL.md](INSTALL.md).*

A step-by-step guide from scratch. It takes about 20 minutes once; after that the modded game starts
as usual.

**In short:** install Python, Java and Android build-tools → patch **your own** copy of the game with
the mod loader → add the patched APK and `cursed.qmod` in Venture's Mods tab → start the game.

> **Important**
> - Works only in **Venture** on PC. A patched APK will not run on a real Quest (the system blocks it).
> - You need **your own purchased** copy of H3VR2 installed in Venture. No game files are in this
>   repository. Never share your patched APK: everyone patches their own copy.
> - Built for game version **20261204F**. On any other version the mod stays off and says so in the log.
> - Single player only.

## Downloads

| What | Where | Why |
|---|---|---|
| `Cursed-1.0.0.zip` | [Releases](../../releases) → **Assets** | the mod (`cursed.qmod`), the loader (`libmain.so`) and the patcher (`patcher`) |
| Python 3.10+ | [python.org/downloads](https://www.python.org/downloads/) | runs the patcher |
| Java (JDK 17+) | [adoptium.net](https://adoptium.net/) (Eclipse Temurin) | APK signing (`keytool`, `apksigner`) |
| Android SDK command-line tools | [developer.android.com/studio](https://developer.android.com/studio#command-line-tools-only) → *Command line tools only* → Windows | to install build-tools (`zipalign`, `apksigner`) |

## Step 1. Python

Run the installer and **tick "Add python.exe to PATH"** on the first screen. Check in PowerShell:

```powershell
python --version
```

## Step 2. Java

Install **Temurin JDK** 17+ (Windows x64 `.msi`) and enable **Set JAVA_HOME variable** in the installer.
Check in a new PowerShell window:

```powershell
java -version
```

## Step 3. Android build-tools

1. Create `C:\android-sdk`.
2. Download *Command line tools only* for Windows and unpack it so that
   `C:\android-sdk\cmdline-tools\latest\bin\sdkmanager.bat` exists.
3. Install build-tools (read the Android SDK license and answer `y`):

```powershell
& "C:\android-sdk\cmdline-tools\latest\bin\sdkmanager.bat" --sdk_root=C:\android-sdk "build-tools;35.0.0"
```

4. Tell the patcher where the SDK is, then reopen PowerShell:

```powershell
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "C:\android-sdk", "User")
```

Build-tools **35.0.0 or newer** are required: older `zipalign` lacks the needed alignment mode.

## Step 4. Unpack the mod archive

Unpack `Cursed-1.0.0.zip`, for example to `C:\Cursed`. It must contain `cursed.qmod`, `libmain.so`
and the `patcher` folder.

## Step 5. Find your game APK

```powershell
explorer "$env:LOCALAPPDATA\Venture\games\com.rustltd.h3vr2"
```

Open the version folder and copy the full path of `com.rustltd.h3vr2.apk`
(Shift + right-click → **Copy as path**).

## Step 6. Patch the APK with the mod loader

The patcher swaps `lib/arm64-v8a/libmain.so` for the loader (the original is kept as `libmain_orig.so`
and started by the loader), aligns the archive and signs it with a key created on your PC in
`%USERPROFILE%\.h3mp2`. The manifest, game code and license checks are not touched; your source APK is
not modified.

```powershell
cd C:\Cursed\patcher
```

```powershell
python -m h3mp2 patch "PATH\TO\com.rustltd.h3vr2.apk" --loader ..\libmain.so -o "$env:USERPROFILE\Desktop\h3vr2-modded.apk"
```

It ends with `Готово: …\Desktop\h3vr2-modded.apk` ("Done"). This is your personal copy: do not share it.

| Error | Fix |
|---|---|
| `Не найдены Android build-tools` (build-tools not found) | step 3: `C:\android-sdk\build-tools\35.0.0\zipalign.exe` must exist and `ANDROID_HOME` must be set; reopen PowerShell |
| `Не найдена Java (keytool)` (Java not found) | step 2: reinstall the JDK with *Set JAVA_HOME*; reopen PowerShell |
| `No module named h3mp2` | run the command from `C:\Cursed\patcher` |

## Step 7. Add the patched APK to Venture

Open Venture → H3VR2 → **Mods** tab and drag `h3vr2-modded.apk` into it. From then on the game runs
from the patched APK.

## Step 8. Add the mod

Drag `cursed.qmod` into the same **Mods** tab and make sure it is enabled.

## Step 9. Start and check

Connect your headset the way you usually play in Venture (SteamVR), start H3VR2, then run:

```powershell
Select-String -Path "$env:LOCALAPPDATA\Venture\logs\runtime-com.rustltd.h3vr2.log" -Pattern "Cursed:" | Select-Object -Last 3
```

Expected: `Cursed: поставлено 26, не вышло 0, запасных смещений 0` (26 hooks installed, 0 failed,
0 fallback offsets). Non-zero second or third number means a different game version.

![AK with an M4 magazine](docs/images/shot1.jpg)
![Glock magazine in an AK](docs/images/shot2.jpg)

## Using it

- **Any round** in any chamber, magazine, speedloader or clip. Guns keep their own fire modes and rate;
  self-loaders cycle with foreign rounds too.
- **Any magazine** in any well; it seats fully at once.
- **Taking a foreign magazine out:** hold the magazine and press **A/X on that hand** — it comes out
  into your hand, in any gun, even without a release button of its own.
- **Any attachment** on any mount; **anything** in a pocket.
- Every round keeps its own recoil.

## Settings

`cursed.cfg` is created on first start in
`%LOCALAPPDATA%\Venture\data\users\<id>\com.rustltd.h3vr2\external\ModData\com.rustltd.h3vr2\`.
Edit with Notepad (`1` = on, `0` = off) and restart the game. All keys:
[README.md](README.md#settings).

## Updating, game updates, uninstalling

- New mod version: drag the new `cursed.qmod` into Mods and remove the old one.
- Game update: patch the new APK again (steps 5–7) and wait for a mod build for that game version.
- Uninstall: disable/remove `cursed.qmod`; remove the patched APK in Mods (or reinstall the game in
  Venture) to get the original game back. Saves with foreign items lose those items if loaded without
  the mod.
