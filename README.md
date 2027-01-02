<p align="center"><strong>English</strong> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="assets/banner.svg" width="100%" alt="LeVita, a PS Vita emulator for dual-screen handhelds, in development"></p>

<p align="center"><strong>A PS Vita emulator for BananaOS on the Retroid Pocket Duo Lite and the Anbernic RG DS series, being built for their two screens.</strong></p>

<p align="center">
  <a href="https://github.com/ievy3/LeVita/releases"><img src="https://img.shields.io/github/v/release/ievy3/LeVita?include_prereleases&amp;label=release&amp;color=176da3" alt="Latest release"></a>
  <a href="https://github.com/ievy3/LeVita/releases"><img src="https://img.shields.io/github/downloads/ievy3/LeVita/total?label=downloads&amp;color=176da3" alt="Total downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0-167645" alt="License: GPL-2.0"></a>
</p>

<p align="center"><sub>Independent project based on Vita3K, not an official Vita3K build. Not affiliated with Sony Interactive Entertainment, Anbernic or Retroid. No games and no PS Vita firmware are included.</sub></p>

<p align="center">
  <a href="assets/screenshots/library.jpg"><img src="assets/screenshots/library.jpg" width="23%" alt="Game library with the selected game's artwork on the upper screen"></a>
  <a href="assets/screenshots/detail.jpg"><img src="assets/screenshots/detail.jpg" width="23%" alt="Game details"></a>
  <a href="assets/screenshots/carousel.jpg"><img src="assets/screenshots/carousel.jpg" width="23%" alt="Carousel view"></a>
  <a href="assets/screenshots/white.jpg"><img src="assets/screenshots/white.jpg" width="23%" alt="White theme"></a>
</p>

<p align="center"><sub>Each picture shows the upper screen above the lower screen, drawn on a PC by LeVita's own interface code. The games are made up and have nothing to do with real games of the same name. The artwork was made with AI, and the play times and settings are examples. Real games are listed with a square icon and a title instead of a cover.</sub></p>

<details>
<summary>More screens: list view, search, settings, black theme, the lower screen in a game</summary>

<p align="center">
  <a href="assets/screenshots/list.jpg"><img src="assets/screenshots/list.jpg" width="18%" alt="List view"></a>
  <a href="assets/screenshots/search.jpg"><img src="assets/screenshots/search.jpg" width="18%" alt="Search with the on-screen keyboard"></a>
  <a href="assets/screenshots/settings.jpg"><img src="assets/screenshots/settings.jpg" width="18%" alt="Library settings"></a>
  <a href="assets/screenshots/game-settings.jpg"><img src="assets/screenshots/game-settings.jpg" width="18%" alt="Settings for one game"></a>
  <a href="assets/screenshots/black.jpg"><img src="assets/screenshots/black.jpg" width="18%" alt="Black theme"></a>
  <br>
  <a href="assets/screenshots/touchpad.png"><img src="assets/screenshots/touchpad.png" width="27%" alt="Rear touchpad on the lower screen during a game"></a>
  <a href="assets/screenshots/pause.png"><img src="assets/screenshots/pause.png" width="27%" alt="Pause menu on the lower screen during a game"></a>
</p>

<p align="center"><sub>The last two show the lower screen, captured on a Duo Lite while a game was running.</sub></p>

</details>

## Choose your device

| Device | Tested on | Status | Download |
| --- | --- | --- | --- |
| Retroid Pocket **Duo Lite** | [BananaOS Duo](https://github.com/dj5927/BananaLinux-Duo) 0.8.0.42 beta 33 | Test build. Tried on one device | [ZIP (31 MB)](https://github.com/ievy3/LeVita/releases/download/v0.1.1/LeVita-0.1.1-DuoLite.zip) |
| Anbernic **RG DS** | [BananaOS](https://github.com/Bananalinux/BananaLinux) 0.8.3 | Test build. Tried on one device | [ZIP (38 MB)](https://github.com/ievy3/LeVita/releases/download/v0.1.1/LeVita-0.1.1-RGDS.zip) |
| Anbernic **RG DS Plus** | | In development. No download yet | |

Other BananaOS versions may work but have not been tried with this build. Each ZIP is for its own device only. The Duo Lite ZIP is not for the Retroid Pocket Duo or Duo Lite Plus.

[Install](#installing) · [Update](#updating) · [Troubleshooting](#troubleshooting) · [Known limits](#known-limits)

## New in 0.1.1

- **First build for the RG DS.**
- **Updates from inside LeVita.** It looks for a new version when it starts. Version 0.1.0 cannot do this, so install 0.1.1 by hand.

[Release notes](https://github.com/ievy3/LeVita/releases/tag/v0.1.1) · [All releases](https://github.com/ievy3/LeVita/releases)

## Before you start

- **This is a test build.** There is one download for the Duo Lite and one for the RG DS. There is no RG DS Plus build yet.
- **Only parts of two commercial games have been tested.** One is an RPG, tested to a little past its first battle. The other is a 3D action game, tested in short scenes from several chapters. Whether they work all the way through, or whether other games work, is not known yet.
- **The menus are in Korean only.** There is no way to change the language yet.
- You need games dumped from your own PS Vita, and the PS Vita firmware. The firmware is installed from the LeVita menu. There is no menu for installing games yet, so you install them with Vita3K on a PC and copy the game folders over.

## Installing

You need a Duo Lite or an RG DS that runs BananaOS.

1. Download `LeVita-0.1.1-DuoLite.zip` for the Duo Lite or `LeVita-0.1.1-RGDS.zip` for the RG DS from [the 0.1.1 release](https://github.com/ievy3/LeVita/releases/tag/v0.1.1), unpack it, and copy its `LeVita` and `store` folders to the top folder of the memory card. Merge them with folders of the same name.
2. Download the firmware `PSVUPDAT.PUP` from the [PlayStation support page](https://www.playstation.com/en-us/support/hardware/psvita/system-software/) and the font package `PSP2UPDAT.PUP` from [this address on the PlayStation server](http://dus01.psp2.update.playstation.net/update/psp2/image/2022_0209/sd_59dcf059d3328fb67be7e51f8aa33418/PSP2UPDAT.PUP?dest=us), and put them in `LeVita/firmware` on the card.
3. From the games you installed with Vita3K on a PC, copy `ux0/app/<game ID>` to `LeVita/ux0/app` and `ux0/license/<game ID>` to `LeVita/ux0/license` on the card.
4. Start **Apps → LeVita** on the handheld. The first screen is **펌웨어 설치** (firmware installation). Install the two files it lists, one after the other, then go back to reach the game library.

To remove LeVita, delete `store/tiles/LeVita.sh` and the `LeVita` folder from the card. That folder also holds your saves, so copy `LeVita/ux0/user` first if you want to keep them.

## Updating

**From 0.1.1 or later.** Connect to Wi-Fi and start LeVita. If there is a new version, choose **설치** (Install). LeVita downloads it, checks it and starts again in the new version. If you chose **취소** (Cancel), LeVita does not ask about that version again. You can still install it with **START → LeVita 업데이트** (LeVita update).

**By hand.** Unpack the new ZIP over the old files as in step 1 above. Your games, saves and settings stay.

Each version has its own folder, such as `LeVita/0.1.1`. The old one stays on the card, and you can delete it. To go back to an older version, unpack its ZIP over the card again.

## Files on the card

| Folder or file | What it holds |
| --- | --- |
| `LeVita/ux0/app/<game ID>` | Games |
| `LeVita/ux0/license/<game ID>` | Game licenses |
| `LeVita/firmware` | The firmware files you install from |
| `LeVita/ux0/user` | Saves made inside games, and play times |
| `LeVita/LeVita/backups` | Save backups made in the pause menu. Old ones are not deleted by themselves |
| `LeVita/home` | LeVita's own settings and caches |
| `LeVita/home/cache/Vita3K/vita3k.log` | Log of the emulator, useful for a report |

## Troubleshooting

- **No firmware files are found.** Check that both files are in `LeVita/firmware`, then choose **다시 찾기** (Search again). A file marked **쓸 수 없는 파일** (Unusable file) is incomplete or is not a PS Vita update. Download it again.
- **A game is missing from the library.** Its folder must contain `eboot.bin` and `sce_sys/param.sfo`. Then choose **START → 목록 새로고침** (Refresh list).
- **A game does not start or closes by itself.** Choose **안전 설정으로 실행** (Start with safe settings) on the error page or in the game details. This is for one start only and keeps your saved settings.
- **The picture or sound is wrong.** Open the game details with **Y**, then **게임 설정** (Game settings). **처음 값으로** (Defaults) at the end of the list undoes your changes.
- **LeVita 업데이트 shows 확인하지 못함.** LeVita could not reach GitHub. Check the Wi-Fi connection and the date of the handheld.

If that does not help, [open an issue](https://github.com/ievy3/LeVita/issues/new/choose) with your device, the BananaOS version, the LeVita version, the game ID and what you did. The log helps too. Copy it right after the problem. Please do not upload games, firmware or license files.

## Features

- **A game library across both screens.** The upper screen shows the selected game's artwork, play time, last played date and graphics settings, and the lower screen shows the list. You can switch between a grid, a list and a carousel, and there are tabs for all games, recent games and favorites.
- **Touch on the lower screen.** On the Duo Lite and RG DS, the lower screen acts as the PS Vita's rear touchpad or front touchscreen during a game. You can also show the game there and choose **앞면 터치** (Front) to touch what you see.
- **Performance page.** On the Duo Lite and RG DS, press **성능** (Performance) on the lower screen during a game to see the frame rate, CPU and GPU load and temperature, and free memory. The GPU load is not available on the RG DS.
- **Updates.** When LeVita starts, it looks in this repository for a new version and asks whether to install it. Games, saves and settings stay as they are. Nothing about your device or games is sent. Version 0.1.0 does not have this yet, so install 0.1.1 by hand.
- **Settings for all games or for one.** Change the picture, speed, sound, game language and buttons from the library or from the pause menu. Every option has a short explanation. Some take effect only after the game restarts.
- **Your own button layout.** Choose which button of the handheld stands for each PS Vita button.
- **Eight internal resolutions.** From 0.5x to 2x.
- **Save backup and restore.** Back up the saves made inside a game and restore them later. The saves that a restore replaces are also kept separately.
- **Sorting and search.** Sort by title, last played or play time. A game listed under a Japanese title can also be found by its English title if the game's own data includes one.
- **Three themes.** Blue, white and black. The in-game menus use the same colors.
- **Game code runs directly.** PS Vita games are 32-bit ARM code. On the Duo Lite and RG DS, LeVita does not translate that code but runs it directly on the handheld's CPU. It uses Vita3K's translator only when it cannot do so.
- **Graphics set up for each device.** The devices differ in GPU or screen, so each one has its own settings. On the RG DS, LeVita comes with the Mesa graphics driver used in the 3DS emulator [Peel](https://github.com/ievy3/Peel). The system driver stays as it is.

## Controls

| Screen | Button | Action |
| --- | --- | --- |
| Game library | **A** / **X** / **Y** | Play / Favorite / Game details |
| Game library | **L** · **R** / **L2** · **R2** | Change tab / Change page |
| Game library | **START** / **L3** / **R3** | Settings / Search / Change view |
| In a game | **일시정지** (Pause) on the lower screen | Open the pause menu |
| In a game | **뒷면 터치** (Rear) · **앞면 터치** (Front) on the lower screen | Choose which side to touch |
| In a game | **게임 화면** (Game screen) on the lower screen | Show the game on the lower screen too |
| In a game | **성능** (Performance) on the lower screen | Show the performance page |
| Pause menu | **A** / **B** | Select / Back |

<details>
<summary>Korean menu words in English</summary>

| On the screen | Meaning | On the screen | Meaning |
| --- | --- | --- | --- |
| 전체 · 최근 · 즐겨찾기 | All · Recent · Favorites | 계속하기 | Resume |
| 바로 실행 | Play now | 설정 | Settings |
| 게임 설정 | Game settings | 저장 관리 | Saved data: back up and restore |
| 모든 게임 설정 | Settings for all games | 내부 해상도 | Internal resolution |
| 보기 방식 | View | 아래 화면 | Lower screen: touchpad or game |
| 정렬 순서 | Sort order | 게임 목록 | Quit to the library |
| 게임 검색 | Search | 확인 · 취소 · 뒤로 | OK · Cancel · Back |
| 목록 새로고침 | Refresh list | 켬 · 끔 | On · Off |
| 확인 버튼 | Confirm button | 이 게임만 · 모든 게임 | This game only · All games |
| 메뉴 소리 | Menu sounds | 재시작 | Needs a restart |
| 펌웨어 설치 | Firmware installation | 처음 값으로 | Defaults |

</details>

## Differences by device

| | Duo Lite | RG DS |
| --- | --- | --- |
| Default internal resolution | 1x (960×544) | 2/3x (640×362) |
| Graphics driver | From the system | Mesa, included in the ZIP |
| GPU load on the performance page | Yes | No |
| Speaker sound | Not checked yet | Checked with the RPG only |
| Touch | Checked with test input only | Checked with test input only |

**RG DS Plus.** An early version was run up to the first story scene of the RPG, with nothing shown on the screen and the sound off. For the current version, only the game library has been checked, on a PC.

## Known limits

- On the Duo Lite, one of 103 launches of the 3D action game closed by itself before the first screen appeared. The cause is not known yet.
- On the Duo Lite, some 3D scenes are drawn on every other line and the empty lines are filled in. Thin lines can look soft or shimmer.
- Some audio processing, such as reverb and filters, is not implemented yet, so the sound can differ from the original.
- There are no save states. Save inside the game before you quit.
- Save backup and restore, and the white and black themes, have been tested on a PC only.
- There is no record yet of the in-game button layout being checked button by button on the devices.
- The on-screen keyboard can search with English letters and numbers only.
- The longest recorded runs are 13 minutes on the Duo Lite and 4 minutes on the RG DS. Whether longer play works well is not known yet.

## Source and building

This repository holds the guide, the pictures and the list of updates. The full source of each build is attached to its [release](https://github.com/ievy3/LeVita/releases/tag/v0.1.1) as `LeVita-<version>-<device>-source.tar.xz`, libraries included.

It builds like Vita3K, for ARM64 Linux without Qt. Start with `SOURCE.txt` and `building.md` in the archive. The launcher is in `vita3k/levita`, and `bench/levita_release.py` makes the ZIP. There is no single build script yet.

## Credits and license

LeVita is made by [Noctil Patchworks (@ievy3)](https://github.com/ievy3). Its PS Vita emulation is the work of the [Vita3K](https://github.com/Vita3K/Vita3K) team and contributors, and LeVita is a modified version of their source. It also takes selected fixes from [Vita3K-Plus](https://github.com/nckstwrt/Vita3K-Plus), some of which came from [Vita3K-nx](https://github.com/NaGaa95/Vita3K-nx). [VitaAutotests](https://github.com/Vita3K/VitaAutotests) is used to check its behavior against a real PS Vita, and the graphics drivers are from [Mesa](https://mesa3d.org).

The system is BananaOS by the [BananaLinux](https://github.com/Bananalinux/BananaLinux) project. For the Duo Lite there are [BananaOS Duo](https://github.com/dj5927/BananaLinux-Duo) by [@dj5927](https://github.com/dj5927) and the [Duo Lite port](https://github.com/rzrbld/bananaos_duo) by [@rzrbld](https://github.com/rzrbld). Thank you to all of them.

Please report problems with LeVita [here](https://github.com/ievy3/LeVita/issues/new/choose), not to those projects.

LeVita's source is under the [GNU GPL, version 2](LICENSE). Each release comes with the full source of that build. Parts by others keep their own licenses.

<sub>PlayStation and PS Vita are trademarks of Sony Interactive Entertainment.</sub>
