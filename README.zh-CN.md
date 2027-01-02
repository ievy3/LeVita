<p align="center"><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <strong>简体中文</strong></p>

<p align="center"><img src="assets/banner.svg" width="100%" alt="LeVita，面向双屏掌机的 PS Vita 模拟器，开发中"></p>

<p align="center"><strong>适用于运行 BananaOS 的 Retroid Pocket Duo Lite 和 Anbernic RG DS 系列的 PS Vita 模拟器，正在针对双屏开发。</strong></p>

<p align="center">
  <a href="https://github.com/ievy3/LeVita/releases"><img src="https://img.shields.io/github/v/release/ievy3/LeVita?include_prereleases&amp;label=%E7%89%88%E6%9C%AC&amp;color=176da3" alt="最新版本"></a>
  <a href="https://github.com/ievy3/LeVita/releases"><img src="https://img.shields.io/github/downloads/ievy3/LeVita/total?label=%E4%B8%8B%E8%BD%BD&amp;color=176da3" alt="总下载次数"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0-167645" alt="许可证 GPL-2.0"></a>
</p>

<p align="center"><sub>基于 Vita3K 的独立项目，并非 Vita3K 官方版本，也与 Sony Interactive Entertainment、Anbernic 和 Retroid 无关。不包含任何游戏或 PS Vita 固件。</sub></p>

<p align="center">
  <a href="assets/screenshots/library.jpg"><img src="assets/screenshots/library.jpg" width="23%" alt="游戏库，上屏显示所选游戏的背景图"></a>
  <a href="assets/screenshots/detail.jpg"><img src="assets/screenshots/detail.jpg" width="23%" alt="游戏信息"></a>
  <a href="assets/screenshots/carousel.jpg"><img src="assets/screenshots/carousel.jpg" width="23%" alt="轮播视图"></a>
  <a href="assets/screenshots/white.jpg"><img src="assets/screenshots/white.jpg" width="23%" alt="白色主题"></a>
</p>

<p align="center"><sub>每张图的上半部分是上屏，下半部分是下屏，均由 LeVita 自身的界面代码在 PC 上绘制。图中的游戏均为虚构，与同名的真实游戏无关。游戏封面和背景图由 AI 生成，游玩时间和设置值仅为示例。真实游戏显示的是方形图标和标题，而不是封面。</sub></p>

<details>
<summary>更多画面：列表视图、搜索、设置、黑色主题、游戏中的下屏</summary>

<p align="center">
  <a href="assets/screenshots/list.jpg"><img src="assets/screenshots/list.jpg" width="18%" alt="列表视图"></a>
  <a href="assets/screenshots/search.jpg"><img src="assets/screenshots/search.jpg" width="18%" alt="搜索和屏幕键盘"></a>
  <a href="assets/screenshots/settings.jpg"><img src="assets/screenshots/settings.jpg" width="18%" alt="游戏库设置"></a>
  <a href="assets/screenshots/game-settings.jpg"><img src="assets/screenshots/game-settings.jpg" width="18%" alt="单个游戏的设置"></a>
  <a href="assets/screenshots/black.jpg"><img src="assets/screenshots/black.jpg" width="18%" alt="黑色主题"></a>
  <br>
  <a href="assets/screenshots/touchpad.png"><img src="assets/screenshots/touchpad.png" width="27%" alt="游戏中下屏的背面触摸板"></a>
  <a href="assets/screenshots/pause.png"><img src="assets/screenshots/pause.png" width="27%" alt="游戏中下屏的暂停菜单"></a>
</p>

<p align="center"><sub>最后两张是在 Duo Lite 上运行游戏时保存的下屏画面。</sub></p>

</details>

## 选择设备

| 设备 | 测试过的系统 | 状态 | 下载 |
| --- | --- | --- | --- |
| Retroid Pocket **Duo Lite** | [BananaOS Duo](https://github.com/dj5927/BananaLinux-Duo) 0.8.0.42 beta 33 | 测试版，在一台设备上测试过 | [ZIP（31 MB）](https://github.com/ievy3/LeVita/releases/download/v0.1.1/LeVita-0.1.1-DuoLite.zip) |
| Anbernic **RG DS** | [BananaOS](https://github.com/Bananalinux/BananaLinux) 0.8.3 | 测试版，在一台设备上测试过 | [ZIP（38 MB）](https://github.com/ievy3/LeVita/releases/download/v0.1.1/LeVita-0.1.1-RGDS.zip) |
| Anbernic **RG DS Plus** | | 开发中，暂无下载 | |

其他 BananaOS 版本也许能用，但没有用这一版测试过。每个 ZIP 只用于对应的设备。Duo Lite 版不能用于 Retroid Pocket Duo 或 Duo Lite Plus。

[安装](#安装) · [更新](#更新) · [疑难解答](#疑难解答) · [已知限制](#已知限制)

## 0.1.1 的新内容

- **首个 RG DS 版。**
- **可在 LeVita 内更新。** 启动时会检查是否有新版本。0.1.0 没有此功能，因此 0.1.1 需要手动安装。

[版本说明](https://github.com/ievy3/LeVita/releases/tag/v0.1.1) · [所有版本](https://github.com/ievy3/LeVita/releases)

## 使用前须知

- **这是测试版。** 提供 Duo Lite 版和 RG DS 版下载，目前还没有 RG DS Plus 版。
- **只测试过两款商业游戏的部分内容。** RPG 测试到首场战斗之后不久，3D 动作游戏测试了多个章节中的短场景。两款游戏能否从头玩到尾，以及其他游戏能否运行，目前还不清楚。
- **菜单只有韩文。** 目前还不能切换语言。
- 需要从自己的 PS Vita 中提取的游戏，以及 PS Vita 固件。固件可以在 LeVita 菜单中安装。目前还没有用于安装游戏的菜单，需要在 PC 上用 Vita3K 安装，再把游戏文件夹复制过去。

## 安装

需要一台运行 BananaOS 的 Duo Lite 或 RG DS。

1. 从 [0.1.1 版本页面](https://github.com/ievy3/LeVita/releases/tag/v0.1.1) 下载安装包（Duo Lite 用 `LeVita-0.1.1-DuoLite.zip`，RG DS 用 `LeVita-0.1.1-RGDS.zip`），解压后把其中的 `LeVita` 和 `store` 文件夹复制到存储卡的根目录。如有同名文件夹，请合并。
2. 从 [PlayStation 官方页面](https://www.playstation.com/en-us/support/hardware/psvita/system-software/)下载基本固件 `PSVUPDAT.PUP`，从 [PlayStation 服务器的此地址](http://dus01.psp2.update.playstation.net/update/psp2/image/2022_0209/sd_59dcf059d3328fb67be7e51f8aa33418/PSP2UPDAT.PUP?dest=us)下载字体包 `PSP2UPDAT.PUP`，放入存储卡的 `LeVita/firmware`。
3. 把在 PC 上用 Vita3K 安装的游戏的 `ux0/app/<游戏 ID>` 文件夹复制到存储卡的 `LeVita/ux0/app`，把 `ux0/license/<游戏 ID>` 文件夹复制到 `LeVita/ux0/license`。
4. 在掌机上启动 **Apps → LeVita**。首次启动会显示 **펌웨어 설치**（固件安装）画面。依次安装列出的两个文件，然后返回即可进入游戏库。

要删除 LeVita，请从存储卡中删除 `store/tiles/LeVita.sh` 和 `LeVita` 文件夹。存档也在该文件夹中，如需保留，请先复制 `LeVita/ux0/user`。

## 更新

**0.1.1 及以后的版本。** 连接 Wi-Fi 并启动 LeVita。如有新版本，请选择 **설치**（安装）。LeVita 会下载并校验新版本，然后以新版本重新启动。如果选择了 **취소**（取消），启动时不会再询问该版本，之后仍可在 **START → LeVita 업데이트**（LeVita 更新）中安装。

**手动更新。** 按上面的第 1 步解压新的 ZIP 并覆盖。游戏、存档和设置保持不变。

每个版本都有自己的文件夹，例如 `LeVita/0.1.1`。旧版本的文件夹会留在存储卡中，可以删除。要回到旧版本，请把该版本的 ZIP 重新解压并覆盖到存储卡。

## 存储卡中的文件

| 文件夹或文件 | 内容 |
| --- | --- |
| `LeVita/ux0/app/<游戏 ID>` | 游戏 |
| `LeVita/ux0/license/<游戏 ID>` | 游戏许可文件 |
| `LeVita/firmware` | 放入待安装的固件文件 |
| `LeVita/ux0/user` | 游戏内的存档和游玩时间 |
| `LeVita/LeVita/backups` | 在暂停菜单中创建的存档备份。旧备份不会自动删除 |
| `LeVita/home` | LeVita 的设置和缓存 |
| `LeVita/home/cache/Vita3K/vita3k.log` | 模拟器日志，反馈问题时很有用 |

## 疑难解答

- **找不到固件文件。** 请确认两个文件都在 `LeVita/firmware` 中，然后选择 **다시 찾기**（重新查找）。标为 **쓸 수 없는 파일**（无法使用的文件）的文件没有下载完整，或者不是 PS Vita 更新文件，请重新下载。
- **游戏库中没有某款游戏。** 游戏文件夹中必须有 `eboot.bin` 和 `sce_sys/param.sfo`。确认后选择 **START → 목록 새로고침**（刷新列表）。
- **游戏无法启动或自行退出。** 在错误画面或游戏信息中选择 **안전 설정으로 실행**（以安全设置启动）。它只对这一次启动有效，已保存的设置不变。
- **画面或声音不正常。** 按 **Y** 打开游戏信息，再选择 **게임 설정**（游戏设置）。列表末尾的 **처음 값으로**（恢复默认值）可以撤销更改。
- **LeVita 업데이트 显示 확인하지 못함。** 表示无法连接 GitHub。请检查 Wi-Fi 和掌机的日期。

如果仍未解决，请[提交反馈](https://github.com/ievy3/LeVita/issues/new/choose)，写明设备、BananaOS 版本、LeVita 版本、游戏 ID 和操作过程。问题发生后立即复制的日志也很有帮助。请不要上传游戏、固件或许可文件。

## 主要功能

- **横跨双屏的游戏库。** 上屏显示所选游戏的背景图、游玩时间、上次游玩日期和图形设置，下屏显示列表。可以切换网格、列表和轮播视图，并有全部、最近、收藏三个标签页。
- **下屏触控。** 在 Duo Lite 和 RG DS 上，游戏中的下屏会变成 PS Vita 的背面触摸板或正面触摸屏。也可以让下屏显示游戏画面，再选择 **앞면 터치**（正面触摸），看到哪里就直接点哪里。
- **性能面板。** 在 Duo Lite 和 RG DS 上，游戏中点按下屏的 **성능**（性能），即可查看帧率、CPU 和 GPU 的占用率与温度以及剩余内存。RG DS 上不显示 GPU 占用率。
- **更新。** LeVita 启动时会在本仓库检查是否有新版本，有则询问是否安装。游戏、存档和设置保持不变，不会发送设备或游戏信息。0.1.0 还没有此功能，因此 0.1.1 需要手动安装。
- **所有游戏或单个游戏的设置。** 可以在游戏库或暂停菜单中更改画面、速度、声音、游戏语言和按键。每个选项都有简短说明。部分选项需要重新启动游戏才会生效。
- **自定义按键。** 可以为每个 PS Vita 按键选择掌机上的按键。
- **八档内部分辨率。** 从 0.5 倍到 2 倍。
- **存档备份与恢复。** 可以备份在游戏内保存的存档，之后再恢复。恢复前的存档也会另外保留。
- **排序与搜索。** 可以按标题、最近游玩和游玩时间排序。以日文标题显示的游戏，如果游戏数据中带有英文标题，也可以用英文搜索。
- **三种主题。** 蓝色、白色、黑色。游戏中的菜单也使用相同的颜色。
- **直接运行游戏代码。** PS Vita 游戏是 32 位 ARM 代码。在 Duo Lite 和 RG DS 上，LeVita 不转译这些代码，而是直接在掌机的 CPU 上运行。只有无法直接运行时，才使用 Vita3K 的转译方式。
- **按设备调整的图形设置。** 各设备的 GPU 或屏幕不同，因此设置也分开。在 RG DS 上，应用内自带 3DS 模拟器 [Peel](https://github.com/ievy3/Peel) 所用的 Mesa 显卡驱动，系统驱动保持不变。

## 基本操作

| 画面 | 按键 | 作用 |
| --- | --- | --- |
| 游戏库 | **A** / **X** / **Y** | 启动 / 收藏 / 游戏信息 |
| 游戏库 | **L** · **R** / **L2** · **R2** | 切换标签页 / 翻页 |
| 游戏库 | **START** / **L3** / **R3** | 设置 / 搜索 / 切换视图 |
| 游戏中 | 下屏的 **일시정지**（暂停） | 打开暂停菜单 |
| 游戏中 | 下屏的 **뒷면 터치**（背面触摸）· **앞면 터치**（正面触摸） | 选择触摸哪一面 |
| 游戏中 | 下屏的 **게임 화면**（游戏画面） | 在下屏也显示游戏 |
| 游戏中 | 下屏的 **성능**（性能） | 显示性能面板 |
| 暂停菜单 | **A** / **B** | 选择 / 返回 |

<details>
<summary>韩文菜单词汇对照</summary>

| 画面上的文字 | 含义 | 画面上的文字 | 含义 |
| --- | --- | --- | --- |
| 전체 · 최근 · 즐겨찾기 | 全部 · 最近 · 收藏 | 계속하기 | 继续 |
| 바로 실행 | 立即启动 | 설정 | 设置 |
| 게임 설정 | 游戏设置 | 저장 관리 | 存档管理：备份和恢复 |
| 모든 게임 설정 | 所有游戏的设置 | 내부 해상도 | 内部分辨率 |
| 보기 방식 | 视图 | 아래 화면 | 下屏：触摸板或游戏画面 |
| 정렬 순서 | 排序方式 | 게임 목록 | 退出到游戏库 |
| 게임 검색 | 搜索游戏 | 확인 · 취소 · 뒤로 | 确定 · 取消 · 返回 |
| 목록 새로고침 | 刷新列表 | 켬 · 끔 | 开 · 关 |
| 확인 버튼 | 确认键 | 이 게임만 · 모든 게임 | 仅此游戏 · 所有游戏 |
| 메뉴 소리 | 菜单音效 | 재시작 | 需要重新启动 |
| 펌웨어 설치 | 安装固件 | 처음 값으로 | 恢复默认值 |

</details>

## 设备差异

| | Duo Lite | RG DS |
| --- | --- | --- |
| 默认内部分辨率 | 1 倍（960×544） | 2/3 倍（640×362） |
| 显卡驱动 | 系统自带 | ZIP 中附带的 Mesa |
| 性能面板中的 GPU 占用率 | 显示 | 不显示 |
| 扬声器声音 | 尚未确认 | 只用 RPG 确认过 |
| 触摸 | 只用测试输入确认过 | 只用测试输入确认过 |

**RG DS Plus。** 早期版本运行到了 RPG 的第一个剧情场景，测试时没有输出到屏幕，声音也关闭。当前版本只在 PC 上检查过游戏库。

## 已知限制

- 在 Duo Lite 上启动 3D 动作游戏 103 次，其中一次在第一个画面出现前意外退出，原因尚不清楚。
- 在 Duo Lite 上，部分 3D 场景隔行绘制，再填补空行。细线可能变模糊或闪动。
- 混响、滤波等部分声音处理尚未实现，游戏声音可能与原版不同。
- 没有即时存档功能。退出前请在游戏内存档。
- 存档备份与恢复，以及白色和黑色主题，只在 PC 上测试过。
- 目前还没有在设备上逐个确认游戏内按键对应关系的记录。
- 掌机的屏幕键盘只能用英文字母和数字搜索。
- 连续运行的最长记录是 Duo Lite 上 13 分钟、RG DS 上 4 分钟。更长时间游玩是否稳定，目前还不清楚。

## 源代码与构建

本仓库存放说明、图片和更新列表。每个版本的完整源代码（包括所用的库）附在对应的[版本页面](https://github.com/ievy3/LeVita/releases/tag/v0.1.1)，文件名为 `LeVita-<版本>-<设备>-source.tar.xz`。

构建方法与 Vita3K 相同，目标是不含 Qt 的 ARM64 Linux。请先阅读压缩包中的 `SOURCE.txt` 和 `building.md`。游戏库程序在 `vita3k/levita`，`bench/levita_release.py` 用来生成 ZIP。目前还没有一键构建脚本。

## 致谢与许可证

LeVita 由 [Noctil Patchworks (@ievy3)](https://github.com/ievy3) 制作。PS Vita 模拟是 [Vita3K](https://github.com/Vita3K/Vita3K) 团队和贡献者们的成果，LeVita 是在其源代码基础上修改而成的程序，并选择性地移植了 [Vita3K-Plus](https://github.com/nckstwrt/Vita3K-Plus) 的部分修正，其中一些来自 [Vita3K-nx](https://github.com/NaGaa95/Vita3K-nx)。与真实 PS Vita 的一致性用 [VitaAutotests](https://github.com/Vita3K/VitaAutotests) 检查，显卡驱动使用 [Mesa](https://mesa3d.org)。

系统是 [BananaLinux](https://github.com/Bananalinux/BananaLinux) 项目的 BananaOS。Duo Lite 方面有 [@dj5927](https://github.com/dj5927) 的 [BananaOS Duo](https://github.com/dj5927/BananaLinux-Duo) 和 [@rzrbld](https://github.com/rzrbld) 的 [Duo Lite 移植版](https://github.com/rzrbld/bananaos_duo)。感谢所有人。

LeVita 的问题请在[这里](https://github.com/ievy3/LeVita/issues/new/choose)反馈，不要提交给上述项目。

LeVita 的源代码采用 [GNU GPL 第 2 版](LICENSE)。每个版本都会同时提供该版本的完整源代码。第三方组件遵循各自的许可证。

<sub>PlayStation 和 PS Vita 是 Sony Interactive Entertainment 的商标。</sub>
