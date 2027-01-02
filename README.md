<p align="center">
  <b>English</b> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <img src="docs/brand/nori_banner.png" alt="Nori your retro games" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/nori-launcher/Nori?label=latest&color=58A6FF" alt="Latest release"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/nori-launcher/Nori/total?label=downloads&color=FF6FA0" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/beta-free-3FB950" alt="Free beta">
  <img src="https://img.shields.io/badge/Android-8.0%2B-34A853?logo=android&logoColor=white" alt="Android 8.0+">
</p>

<p align="center">
  <a href="https://playnori.app/en"><b>🌐 Website</b></a> ·
  <a href="../../releases/latest"><b>⬇ Download</b></a> ·
  <a href="https://discord.gg/uzNxETMUdH"><b>💬 Discord</b></a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#folder-layout">Folder layout</a> ·
  <a href="#systems-and-emulators">Systems</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="../../issues/new/choose">Bug report</a> ·
  <a href="../../discussions">Questions & ideas</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=4dwLqnvhtNo"><img src="https://img.youtube.com/vi/4dwLqnvhtNo/maxresdefault.jpg" alt="Nori full presentation (YouTube)" width="70%"></a>
  <br><a href="https://www.youtube.com/watch?v=4dwLqnvhtNo"><b>▶ Watch the full presentation (YouTube)</b></a> · <a href="https://www.youtube.com/watch?v=jzJU5SB1FAQ"><b>1-minute setup video</b></a>
</p>

> [!WARNING]
> Nori is a **frontend (launcher)**, not an emulator. **It does not include any games or emulators.**
> Install the emulators you want separately, and only use games you own.

> [!IMPORTANT]
> Nori is in **beta** and **free**. Expect some bugs.
> Please report anything odd in [Issues](../../issues/new/choose) and it will be fixed in the next version.

> [!NOTE]
> Nori is produced by Jaebogg in Korea. I plan it, decide how it looks and works, and test it myself. The code is written with AI tools, and some of the artwork is made with AI too. The app comes in English and Korean and follows your device language.
> English replies may be a little slow or go through a translator. Thanks for your patience!

## What is Nori?

- **A launcher.** Nori doesn't run games itself. It hands them to the emulators you already have (NetherSX2, PPSSPP, hakuX, RetroArch and more).
- **Built for a gamepad, end to end.** Made for Android handhelds like the Retroid Pocket and AYN Odin, and still works with touch on phones and tablets.
- **Automatic artwork.** Point it at your ROM folder and it sorts games by system and matches box art, logos, backgrounds and preview videos.

## Tour

### Home — pick up where you left off
Your most recent game sits in the big tile, one press of A away. Monthly Nori, your most played games this month, and this week's top game are right there too. Choose the home layout from Dock, Grid and Icons.

![Home](docs/images_en/home_day.jpg)

### Browsing — pick a system, pick a game
Pick a system on the console screen, then a game on the game screen. The game's background and logo fill the screen, and after a moment its preview video starts playing.

<p align="center">
  <img src="docs/images_en/console_dock.jpg" alt="Console screen" width="49%">
  <img src="docs/images_en/game_dock.jpg" alt="Game screen · Dock" width="49%">
</p>

### Game themes
One tap in Settings or Quick settings changes how you pick games, and each theme has its own background music.

| Theme | What it looks like |
| --- | --- |
| **Dock** | Covers in a row, the selected one steps forward |
| **Wheel** | Covers on a wheel at the left; developer, release year, genre and description on the right |
| **List** | Titles on the left; cover and description on the right |
| **Grid** | A background and logo on every tile, many games at once |
| **Flix** | Big background and logo with a row of wide cards below |

![Game themes](docs/images_en/themes_picker.jpg)

<p align="center">
  <img src="docs/images_en/game_wheel.jpg" alt="Wheel theme" width="49%">
  <img src="docs/images_en/game_list.jpg" alt="List theme" width="49%">
</p>

<p align="center">
  <img src="docs/images_en/game_grid.jpg" alt="Grid theme" width="49%">
  <img src="docs/images_en/game_flix.jpg" alt="Flix theme" width="49%">
</p>

### Day, night and colors
Day, Night, System or By time. Night comes in navy or OLED black, and the screen can take on a soft tint that follows the time of day. Several bundled fonts, plus your own.

<p align="center">
  <img src="docs/images_en/home_night.jpg" alt="Night · Home" width="49%">
  <img src="docs/images_en/console_night.jpg" alt="Night · Console screen" width="49%">
</p>

### Achievements and records
544 built-in achievements (bronze, silver, gold and platinum), per-game play time and rankings, and yearly and monthly recaps. Link your RetroAchievements account and beaten games get a medal. When a month ends, last month's recap arrives in the News panel.

![Achievements](docs/images_en/ach_list.jpg)

### Gamepad-first
Search with Nori's own on-screen keyboard (Korean initial consonants work too), SELECT for Quick settings, R2 for the News panel, and an idle screen where game art drifts by. Every button can be remapped in Settings.

![Search](docs/images_en/search.jpg)

<p align="center">
  <img src="docs/images_en/quick_settings.jpg" alt="Quick settings" width="49%">
  <img src="docs/images_en/notify_panel.jpg" alt="News panel" width="49%">
</p>

### Per-game options
Press START on a game to open the game menu: play history, metadata (box art, logo, background, video), a different emulator for just this game, or hide it. X adds a favorite and Y browses by genre.

![Game menu](docs/images_en/game_menu.jpg)

---

## Install and update

1. Download `Nori-<version>.apk` from [Releases](../../releases/latest).
2. Open the APK on your device. Allow installs from unknown sources if asked.

**When a new version comes out,** just install the new APK over the old one. Favorites, play history and settings are kept.
With [Obtainium](https://github.com/ImranR98/Obtainium) you get new versions automatically.

<p align="center">
  <a href="http://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22app.nori%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fnori-launcher%2FNori%22%2C%22author%22%3A%22nori-launcher%22%2C%22name%22%3A%22Nori%22%7D">
    <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/refs/heads/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="55">
  </a>
</p>

**Requirements:** Android 8.0 or later. Designed for landscape screens and tested on 1:1 (RG Rotate), 4:3 (Nova), 16:9 (Odin 3) and dual-screen (Thor) devices.

The app follows your device language. To switch, go to Settings → General → Language.

## Getting started

### 1. First launch
A short setup runs the first time you open Nori.

1. **Language** — choose English or Korean.
2. **Data access** — turn on usage access so Nori knows right away when a game closes.
3. **ROM folder** — pick the folder with your games, split into system folders like `ps2`, `psp`, `snes`. (See [Folder layout](#folder-layout).)
4. **Metadata folder** — if you keep box art, logos and backgrounds in a separate folder, pick it here. Coming from ES-DE? Pick the **ES-DE folder** and Nori brings in your media plus the game names and descriptions. You can skip this step.
5. **Connect accounts** — ScreenScraper, SteamGridDB and RetroAchievements. Optional.
6. **Connect emulators** — choose or download an emulator for each system Nori found.

> [!TIP]
> You can change these folders anytime in Settings → Metadata → External folders.

### 2. Worth doing next
- **Set up emulators** — on the console screen, select a system and press **START** to choose which emulator opens it. Settings → Games → Emulators per system works too. If a game won't start, check this first.
- **Fill missing art** — Settings → Metadata → Scraping → **Start scraping** finds box art, logos, backgrounds, videos and descriptions on ScreenScraper and the libretro repository, and saves them next to your ROMs.
- **Choose a theme** — Settings → Themes: Dock, Wheel, List, Grid or Flix. Day and night, colors, fonts and text size are in Settings → Display.
- **Link RetroAchievements** — Settings → Account → Linked services: enter your username and Web API key and beaten games get a medal. Find your key near the bottom of [retroachievements.org/settings](https://retroachievements.org/settings).
- **Remap buttons** — want a Nintendo-style layout (A and B swapped)? Change it in Settings → General → Buttons.

> [!TIP]
> Switching devices? Settings → General → Backup → **Export to file** moves your favorites, records and settings.

## Folder layout

Split your ROM folder into folders named after each system and Nori sorts everything out.

```
Roms/
├─ ps2/
│   ├─ Final Fantasy X.iso
│   ├─ Final Fantasy X.png        ← box art
│   ├─ Final Fantasy X-logo.png   ← logo
│   ├─ Final Fantasy X-bg.png     ← background
│   ├─ Final Fantasy X.mp4        ← preview video
│   └─ Final Fantasy X.txt        ← description (List theme)
├─ psp/
├─ psx/
└─ snes/
```

- Put artwork next to the ROM with the same name, or in folders such as `covers`, `logos`, `fanart` and `videos`.
- Pick **ES-DE's `downloaded_media` or Skraper's `media` folder** as the metadata folder and Nori reads it as is.
- Pick the **ES-DE folder itself** and Nori also reads `gamelist.xml` from `gamelists`, so the names you set there (custom or translated titles) and the descriptions show up as they are. A `gamelist.xml` inside a system folder of your ROM folder works too.
- No artwork? No problem. Settings → Metadata → Scraping → **Start scraping** downloads it for you.
- Tags like `(USA)` or `[v1.1]` are hidden from titles. Multi-disc games (`.m3u`) and `.cue`+`.bin` show up as a single entry.

<details>
<summary><b>All system folder names</b></summary>

| System | Folder name (any one) |
| --- | --- |
| PlayStation 2 | `ps2` `playstation2` |
| PlayStation 3 | `ps3` `playstation3` |
| PSP | `psp` |
| PlayStation Vita | `psvita` `vita` `psv` |
| PlayStation | `psx` `ps1` `playstation` `ps` |
| Xbox | `xbox` |
| Xbox 360 | `xbox360` `x360` |
| GameCube | `gc` `gamecube` `ngc` |
| Wii | `wii` |
| Wii U | `wiiu` |
| Nintendo Switch | `switch` `nsw` `ns` |
| Nintendo 3DS | `3ds` `n3ds` `nintendo3ds` |
| Nintendo DS | `nds` `ds` |
| Nintendo 64 | `n64` |
| Game Boy Advance | `gba` |
| Game Boy Color | `gbc` |
| Game Boy | `gb` |
| Game & Watch | `gameandwatch` `gw` `gamewatch` |
| Super Famicom / SNES | `snes` `sfc` `superfamicom` |
| Famicom / NES | `nes` `fc` `famicom` |
| Sega Saturn | `saturn` `ss` `segasaturn` |
| Dreamcast | `dreamcast` `dc` |
| Mega Drive / Genesis | `md` `genesis` `megadrive` |
| Mega-CD / Sega CD | `megacd` `segacd` `mcd` |
| Super 32X | `sega32x` `32x` `super32x` |
| PC Engine | `pce` `pcengine` `tg16` |
| PC Engine CD | `pcecd` `pcenginecd` `tgcd` `turbografxcd` |
| PC-FX | `pcfx` `pc-fx` |
| Neo Geo CD | `neocd` `neogeocd` `ngcd` |
| Master System | `mastersystem` `sms` `segamastersystem` `mark3` |
| Game Gear | `gamegear` `gg` |
| Neo Geo Pocket | `ngp` `neogeopocket` |
| Neo Geo Pocket Color | `ngpc` `neogeopocketcolor` |
| WonderSwan | `wonderswan` `wswan` `ws` |
| WonderSwan Color | `wonderswancolor` `wswanc` `wsc` |
| MSX | `msx` `msx1` |
| MSX2 | `msx2` `msx2plus` `msxturbor` |
| X68000 | `x68000` `x68k` |
| PC-98 | `pc98` `pc9801` `pc-98` |
| MS-DOS | `dos` `msdos` `pc` |
| Windows | `windows` `win` `win95` `win98` `win9x` `winxp` `winlator` |
| Atari 2600 | `atari2600` `a2600` |
| Atari 7800 | `atari7800` `a7800` |
| Atari Lynx | `atarilynx` `lynx` |
| Atari Jaguar | `atarijaguar` `jaguar` |
| Commodore 64 | `c64` `commodore64` |
| ZX Spectrum | `zxspectrum` `zx` `spectrum` |
| 3DO | `3do` |
| Virtual Boy | `virtualboy` `vb` |
| ColecoVision | `colecovision` `coleco` |
| PICO-8 | `pico8` |
| ScummVM | `scummvm` |
| Arcade | `arcade` `mame…` `fbneo` `neogeo` `cps` `naomi` `atomiswave` `model2` `model3` `stv` |

</details>

### Arcade folders

The system row shows one Arcade entry. Open it to see a system for each folder, and pick a core for each one.

```
Roms/arcade/neogeo/kof98.zip     ← Neo Geo (put neogeo.zip in the same folder)
Roms/arcade/cps/sf2.zip          ← Capcom CPS
Roms/arcade/fbneo/gunbird.zip    ← FinalBurn Neo
```

`Roms/neogeo` works the same way. If everything is directly in `Roms/arcade`, you go straight to the game list. Arcade ROMs are identified by file name, so don't rename them. Download cores in RetroArch first: without the core, RetroArch can freeze without an error.

### Windows games

Put them in a `windows` folder under your ROM folder and they appear under Windows. Folder names like `win`, `win95`, `win98` and `winxp` also work. How a game opens depends on the file.

**RetroArch + DOSBox Pure (bundles such as `.zip` and `.dosz`)**

1. Install RetroArch.
2. In RetroArch's core downloader, get `DOS (DOSBox-Pure)`.
3. Put the game files in the `windows` folder.
4. Rescan in Nori.

If a metadata file (`metadata.pegasus.txt`) names an app and core, Nori follows it.

**Winlator shortcuts (`.desktop`)**

1. Install Winlator Cmod. The official Winlator can't be started by other apps.
2. Install the game inside Winlator and check that it runs there.
3. Export the game's shortcut as a `.desktop` file.
4. Put the exported file in the `windows` folder and rescan in Nori.

Loose game folders and `.exe` files aren't supported. The `pc` folder is for MS-DOS. Winlator Cmod shortcuts were tested on an AYN Thor with Winlator Cmod 13.1.1, launched from Nori (December 11, 2026, with a built-in Wine program). How well a game runs depends on your Winlator settings and device. The DOSBox Pure bundle route was tested on a Retroid Pocket Nova. Please report any problems.

## Systems and emulators

![Supported systems](docs/images_en/setup_3.jpg)

| System | Emulators that work out of the box |
| --- | --- |
| PS2 | NetherSX2 / AetherSX2, ARMSX2, Play!, EmuCoreX |
| PS3 | aPS3e, aPS3e Premium, ARMSX3, EmuCoreC |
| PSP | PPSSPP, PPSSPP Gold |
| PS Vita | Vita3K |
| PS1 | DuckStation, ePSXe, FPse, FPseNG, ARMSX1 |
| Xbox | hakuX, X1 BOX, Xenra |
| Xbox 360 | aX360e, XenDroid, Xenra |
| GameCube · Wii | Dolphin, Dolphin MMJR |
| Wii U | Cemu, Fractal, WatermelonU |
| Switch | Eden, Kenji-NX, Skyline, Banana Native |
| 3DS | Azahar, AzaharPlus, Lime3DS, Citra, Mandarine, Panda3DS |
| NDS | melonDS, DraStic, WatermelonDS, SeedlessDS, NooDS, SkyEmu |
| N64 | M64Plus FZ, Mupen64Plus AE |
| GBA | My Boy!, Pizza Boy GBA, GBA.emu, Linkboy, SkyEmu, NooDS |
| GB · GBC | My OldBoy!, Pizza Boy GBC, GBC.emu, Linkboy, SkyEmu |
| FC · SFC | NES.emu, iNES, Snes9x EX+ |
| MD · SMS · GG | MD.emu, Pizza Boy SC, MasterGear |
| Dreamcast | Redream, Flycast |
| Saturn | Yaba Sanshiro 2, Saturn.emu |
| PICO-8 | PICO-8, Pixl8, Infinity |
| Windows | Winlator Cmod (tested on Thor), RetroArch (DOSBox Pure, tested on Nova) |
| Other classic systems | RetroArch (download the cores inside RetroArch first) |

- **Nori supports the Xbox emulator [hakuX](https://github.com/rfandango/hakuX).** Put `.iso` or `.xiso` files in the `xbox` folder, choose hakuX as the emulator for Xbox, and games open directly.
- For an emulator that isn't listed, use "Choose another app" in the picker. "System default" asks which app to open each time.
- To open just one game with a different emulator: game menu (START) → Edit → Emulator.
- Android apps (JoiPlay, regular games) can be added to the "Android" group and launched alongside everything else.

## Buttons

| Button | What it does |
| --- | --- |
| A | Select · open · start |
| B | Back (from a game list to the system list) |
| X | Favorite |
| Y | Browse by genre |
| L / R | Previous · next tab (switch systems inside a game list) |
| START | Game menu (choose an emulator on the console screen) |
| SELECT | Quick settings |
| L2 | Sort games |
| R2 | News |
| R3 | Screensaver |

To search, tap the magnifier at the top of the screen, or press up on the D-pad to reach it.

## FAQ

<details>
<summary><b>Is Nori free?</b></summary>

Yes, it's free.
</details>

<details>
<summary><b>A game won't start.</b></summary>

Check that the system has an emulator set: on the console screen, select the system and press **START**. For RetroArch, download the core you need inside RetroArch first.
</details>

<details>
<summary><b>Box art doesn't show up.</b></summary>

Make sure the artwork has the same name as the ROM (case and bracket tags are ignored). If there is no artwork at all, use Settings → Metadata → Scraping → **Start scraping**. It works best when ROM file names are close to the original English titles.
</details>

<details>
<summary><b>Can I reuse my ES-DE media and names?</b></summary>

Yes. Pick the **ES-DE folder itself** as the metadata folder and Nori reads the media in `downloaded_media` plus the names and descriptions in `gamelists`.
</details>

<details>
<summary><b>Does it work on phones?</b></summary>

Yes. It's designed for landscape and works with touch, but it's most comfortable on devices with built-in controls.
</details>

## Bugs and feedback

- Report bugs with the "Bug report" form in [Issues](../../issues/new/choose). Including your device, Nori version and emulator helps a lot.
- If Nori crashes, a "Send log" prompt appears the next time you open it. Please paste that log into the issue.
- Feature ideas are welcome in the "Feature request" form or in [Discussions](../../discussions/categories/ideas).
- Questions go to the [Q&A board](../../discussions/categories/q-a). Show off your Nori setup in [Show and tell](../../discussions/categories/show-and-tell)!
- Writing in English is totally fine. Replies may take a day or two since this is a one-person project, but everything gets read.

## Notes

- Nori does not provide any game files (ROMs or BIOS). Please only use games you own.
- System logos are used only to identify which system a game belongs to. They are trademarks of Sony, Nintendo, Sega, NEC, Capcom, SNK, Sammy, Atari, Commodore, Sinclair, Coleco, Lexaloffle, the MAME and FinalBurn Neo projects and others, and Nori is not affiliated with them.
- Default avatars are from [Microsoft Fluent UI Emoji](https://github.com/microsoft/fluentui-emoji) (MIT License).
- Box art, logos and backgrounds belong to their respective owners.
- The bundled fonts are under the SIL Open Font License 1.1: Paperlogy (© Lee Juim), [IBM Plex Sans KR](https://github.com/IBM/plex) (© IBM Corp.). The full license text is in the app under Settings → About.
- Artwork downloads use [ScreenScraper](https://www.screenscraper.fr) and [libretro-thumbnails](https://github.com/libretro-thumbnails/libretro-thumbnails).

---

<p align="center">Produced by 장재복</p>
