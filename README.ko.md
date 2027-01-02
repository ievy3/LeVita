<p align="center"><a href="README.md">English</a> · <strong>한국어</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="assets/banner.svg" width="100%" alt="LeVita, 두 화면 게임기용 PS Vita 에뮬레이터, 개발 중"></p>

<p align="center"><strong>BananaOS를 쓰는 Retroid Pocket Duo Lite와 Anbernic RG DS 시리즈용 PS Vita 에뮬레이터. 두 화면에 맞춰 만들고 있습니다.</strong></p>

<p align="center">
  <a href="https://github.com/ievy3/LeVita/releases"><img src="https://img.shields.io/github/v/release/ievy3/LeVita?include_prereleases&amp;label=%EB%A6%B4%EB%A6%AC%EC%8A%A4&amp;color=176da3" alt="최신 릴리스"></a>
  <a href="https://github.com/ievy3/LeVita/releases"><img src="https://img.shields.io/github/downloads/ievy3/LeVita/total?label=%EB%82%B4%EB%A0%A4%EB%B0%9B%EA%B8%B0&amp;color=176da3" alt="전체 내려받기 수"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0-167645" alt="라이선스 GPL-2.0"></a>
</p>

<p align="center"><sub>Vita3K를 바탕으로 만든 독립 프로젝트이며 Vita3K 공식 빌드가 아닙니다. Sony Interactive Entertainment, Anbernic, Retroid와도 관계없습니다. 게임과 PS Vita 펌웨어는 들어 있지 않습니다.</sub></p>

<p align="center">
  <a href="assets/screenshots/library.jpg"><img src="assets/screenshots/library.jpg" width="23%" alt="위 화면에 고른 게임의 그림이 나오는 게임 목록"></a>
  <a href="assets/screenshots/detail.jpg"><img src="assets/screenshots/detail.jpg" width="23%" alt="게임 정보"></a>
  <a href="assets/screenshots/carousel.jpg"><img src="assets/screenshots/carousel.jpg" width="23%" alt="캐러셀 보기"></a>
  <a href="assets/screenshots/white.jpg"><img src="assets/screenshots/white.jpg" width="23%" alt="화이트 테마"></a>
</p>

<p align="center"><sub>그림마다 위쪽이 위 화면, 아래쪽이 아래 화면입니다. LeVita의 실제 화면 코드를 PC에서 돌려 그렸습니다. 게임은 모두 지어낸 것이며 이름이 같은 실제 게임과는 관계없습니다. 게임 그림은 AI로 만들었고, 플레이 시간과 설정 값은 예시입니다. 실제 게임은 표지 대신 네모난 아이콘과 제목으로 나옵니다.</sub></p>

<details>
<summary>화면 더 보기: 목록 보기, 검색, 설정, 블랙 테마, 게임 중 아래 화면</summary>

<p align="center">
  <a href="assets/screenshots/list.jpg"><img src="assets/screenshots/list.jpg" width="18%" alt="목록 보기"></a>
  <a href="assets/screenshots/search.jpg"><img src="assets/screenshots/search.jpg" width="18%" alt="검색과 화면 키보드"></a>
  <a href="assets/screenshots/settings.jpg"><img src="assets/screenshots/settings.jpg" width="18%" alt="라이브러리 설정"></a>
  <a href="assets/screenshots/game-settings.jpg"><img src="assets/screenshots/game-settings.jpg" width="18%" alt="게임별 설정"></a>
  <a href="assets/screenshots/black.jpg"><img src="assets/screenshots/black.jpg" width="18%" alt="블랙 테마"></a>
  <br>
  <a href="assets/screenshots/touchpad.png"><img src="assets/screenshots/touchpad.png" width="27%" alt="게임 중 아래 화면의 뒷면 터치패드"></a>
  <a href="assets/screenshots/pause.png"><img src="assets/screenshots/pause.png" width="27%" alt="게임 중 아래 화면의 일시정지 메뉴"></a>
</p>

<p align="center"><sub>마지막 두 장은 Duo Lite에서 게임을 켠 채 저장한 아래 화면입니다.</sub></p>

</details>

## 기기 고르기

| 기기 | 시험한 시스템 | 상태 | 내려받기 |
| --- | --- | --- | --- |
| Retroid Pocket **Duo Lite** | [BananaOS Duo](https://github.com/dj5927/BananaLinux-Duo) 0.8.0.42 베타 33 | 시험판. 기기 한 대에서 시험 | [ZIP (31MB)](https://github.com/ievy3/LeVita/releases/download/v0.1.1/LeVita-0.1.1-DuoLite.zip) |
| Anbernic **RG DS** | [BananaOS](https://github.com/Bananalinux/BananaLinux) 0.8.3 | 시험판. 기기 한 대에서 시험 | [ZIP (38MB)](https://github.com/ievy3/LeVita/releases/download/v0.1.1/LeVita-0.1.1-RGDS.zip) |
| Anbernic **RG DS Plus** | | 개발 중. 아직 내려받을 수 없음 | |

다른 BananaOS 버전에서도 될 수 있지만 이 판으로 시험하지는 않았습니다. ZIP은 적힌 기기에서만 씁니다. Duo Lite용은 Retroid Pocket Duo나 Duo Lite Plus에서 쓸 수 없습니다.

[설치](#설치하기) · [업데이트](#업데이트하기) · [문제 해결](#문제-해결) · [알려진 한계](#알려진-한계)

## 0.1.1에서 새로운 점

- **RG DS용 첫 판입니다.**
- **LeVita 안에서 업데이트합니다.** 켤 때 새 판이 있는지 확인합니다. 0.1.0에는 이 기능이 없어 0.1.1은 직접 설치해야 합니다.

[릴리스 글](https://github.com/ievy3/LeVita/releases/tag/v0.1.1) · [모든 릴리스](https://github.com/ievy3/LeVita/releases)

## 먼저 알아 두세요

- **시험판입니다.** Duo Lite용과 RG DS용을 내려받을 수 있습니다. RG DS Plus용은 아직 없습니다.
- **상용 게임은 두 편의 일부만 시험했습니다.** RPG는 첫 전투를 조금 지난 곳까지, 3D 액션 게임은 여러 챕터의 짧은 장면을 시험했습니다. 두 게임이 끝까지 되는지, 다른 게임도 되는지는 아직 모릅니다.
- **메뉴는 한국어뿐입니다.** 언어를 바꾸는 기능은 아직 없습니다.
- 본인의 PS Vita에서 직접 추출한 게임이 필요합니다. PS Vita 펌웨어도 필요하며, 펌웨어는 LeVita 메뉴에서 설치합니다. 게임을 설치하는 메뉴는 아직 없어서 PC의 Vita3K로 설치한 게임 폴더를 옮겨 씁니다.

## 설치하기

BananaOS가 깔린 Duo Lite나 RG DS가 필요합니다.

1. [0.1.1 릴리스](https://github.com/ievy3/LeVita/releases/tag/v0.1.1)에서 Duo Lite는 `LeVita-0.1.1-DuoLite.zip`, RG DS는 `LeVita-0.1.1-RGDS.zip`을 받아, 압축을 푼 `LeVita`와 `store` 폴더를 저장 카드의 맨 위 폴더에 복사합니다. 같은 이름의 폴더가 있으면 합칩니다.
2. 기본 펌웨어 `PSVUPDAT.PUP`은 [PlayStation 안내 페이지](https://www.playstation.com/ko-kr/support/hardware/psvita/system-software/)에서, 글꼴 패키지 `PSP2UPDAT.PUP`은 [PlayStation 서버의 이 주소](http://dus01.psp2.update.playstation.net/update/psp2/image/2022_0209/sd_59dcf059d3328fb67be7e51f8aa33418/PSP2UPDAT.PUP?dest=us)에서 받아 카드의 `LeVita/firmware`에 넣습니다.
3. PC의 Vita3K로 설치한 게임의 `ux0/app/<게임 ID>` 폴더를 카드의 `LeVita/ux0/app`에, `ux0/license/<게임 ID>` 폴더를 `LeVita/ux0/license`에 복사합니다.
4. 게임기에서 **Apps → LeVita**를 켭니다. 처음에는 **펌웨어 설치** 화면이 나옵니다. 찾은 파일 두 개를 하나씩 설치하고 뒤로 가면 게임 목록이 나옵니다.

지우려면 카드에서 `store/tiles/LeVita.sh`와 `LeVita` 폴더를 지웁니다. `LeVita` 폴더에는 세이브도 들어 있으니 필요하면 먼저 `LeVita/ux0/user`를 복사해 두세요.

## 업데이트하기

**0.1.1부터.** Wi-Fi에 연결하고 LeVita를 켭니다. 새 판이 있으면 설치할지 묻습니다. **설치**를 누르면 받아서 검사한 뒤 새 판으로 다시 켜집니다. **취소**한 판은 켤 때 다시 묻지 않습니다. 나중에 **START → LeVita 업데이트**에서 설치할 수 있습니다.

**직접 할 때.** 위의 1번처럼 새 ZIP을 풀어 덮어씁니다. 게임, 세이브와 설정은 그대로입니다.

판마다 `LeVita/0.1.1`처럼 폴더가 따로 있습니다. 이전 판의 폴더는 카드에 남으며 지워도 됩니다. 이전 판으로 돌아가려면 그 판의 ZIP을 카드에 다시 풀어 덮어씁니다.

## 카드 안의 파일

| 폴더나 파일 | 내용 |
| --- | --- |
| `LeVita/ux0/app/<게임 ID>` | 게임 |
| `LeVita/ux0/license/<게임 ID>` | 게임 라이선스 |
| `LeVita/firmware` | 설치할 펌웨어 파일을 넣는 곳 |
| `LeVita/ux0/user` | 게임 안에서 저장한 세이브와 플레이 시간 |
| `LeVita/LeVita/backups` | 일시정지 메뉴에서 만든 세이브 백업. 오래된 것도 저절로 지워지지 않습니다 |
| `LeVita/home` | LeVita의 설정과 캐시 |
| `LeVita/home/cache/Vita3K/vita3k.log` | 에뮬레이터 로그. 문제를 알릴 때 도움이 됩니다 |

## 문제 해결

- **펌웨어 파일을 찾지 못합니다.** 두 파일이 모두 `LeVita/firmware`에 있는지 확인하고 **다시 찾기**를 누릅니다. **쓸 수 없는 파일**은 덜 받았거나 PS Vita 업데이트 파일이 아닌 것입니다. 다시 내려받으세요.
- **게임이 목록에 없습니다.** 게임 폴더에 `eboot.bin`과 `sce_sys/param.sfo`가 있어야 합니다. 확인한 뒤 **START → 목록 새로고침**을 누릅니다.
- **게임이 켜지지 않거나 저절로 꺼집니다.** 오류 화면이나 게임 정보에서 **안전 설정으로 실행**을 고릅니다. 이번 실행에만 적용되고 저장한 설정은 그대로입니다.
- **그림이나 소리가 이상합니다.** **Y**로 게임 정보를 열고 **게임 설정**을 고릅니다. 맨 아래의 **처음 값으로**를 누르면 바꾼 값을 되돌립니다.
- **LeVita 업데이트에 확인하지 못함이 나옵니다.** GitHub에 연결하지 못한 것입니다. Wi-Fi와 게임기의 날짜를 확인하세요.

그래도 안 되면 [문제를 알려 주세요](https://github.com/ievy3/LeVita/issues/new/choose). 기기, BananaOS 버전, LeVita 버전, 게임 ID와 무엇을 했는지 적어 주세요. 문제가 생긴 직후에 복사한 로그도 도움이 됩니다. 게임, 펌웨어, 라이선스 파일은 올리지 마세요.

## 주요 기능

- **두 화면을 쓰는 게임 목록.** 위 화면에는 고른 게임의 그림, 플레이 시간, 마지막 실행일, 그래픽 설정이 나오고 아래 화면에는 목록이 나옵니다. 그리드, 목록, 캐러셀로 바꿔 볼 수 있고 전체, 최근, 즐겨찾기 탭이 있습니다.
- **아래 화면으로 터치.** Duo Lite와 RG DS에서는 게임 중에 아래 화면이 PS Vita의 뒷면 터치패드나 앞면 터치스크린이 됩니다. 아래에도 게임 화면을 띄우고 **앞면 터치**를 고르면 보이는 곳을 바로 누를 수 있습니다.
- **성능 현황판.** Duo Lite와 RG DS에서는 게임 중 아래 화면의 **성능**을 누르면 FPS, CPU와 GPU의 사용률과 온도, 남은 메모리가 나옵니다. RG DS에서는 GPU 사용률이 나오지 않습니다.
- **업데이트.** LeVita를 켤 때 새 판이 있는지 이 저장소에서 확인하고, 있으면 설치할지 묻습니다. 게임, 세이브와 설정은 그대로입니다. 기기나 게임 정보는 보내지 않습니다. 0.1.0에는 이 기능이 없어 0.1.1은 직접 설치해야 합니다.
- **모든 게임 또는 한 게임만의 설정.** 목록이나 일시정지 메뉴에서 화면, 속도, 소리, 게임 언어와 버튼을 바꿉니다. 항목마다 짧은 설명이 나옵니다. 일부는 게임을 다시 시작해야 적용됩니다.
- **버튼 바꾸기.** PS Vita의 버튼마다 게임기의 어느 버튼을 쓸지 고릅니다.
- **내부 해상도 여덟 단계.** 0.5배부터 2배까지 고릅니다.
- **세이브 백업과 복원.** 게임 안에서 저장한 세이브를 백업했다가 나중에 복원합니다. 복원 직전의 세이브도 따로 남깁니다.
- **정렬과 검색.** 제목순, 최근 실행순, 플레이 시간순으로 정렬합니다. 제목이 일본어로 나오는 게임도 게임 데이터 안에 영어 제목이 있으면 영어로 찾을 수 있습니다.
- **테마 3종.** 블루, 화이트, 블랙. 게임 중 메뉴도 같은 색을 씁니다.
- **게임 코드를 바로 실행.** PS Vita 게임은 32비트 ARM 코드입니다. Duo Lite와 RG DS에서는 이 코드를 변환하지 않고 게임기의 CPU에서 바로 실행합니다. 바로 실행할 수 없을 때만 Vita3K의 변환 방식을 씁니다.
- **기기마다 맞춘 그래픽.** GPU나 화면이 서로 달라 설정을 기기별로 나눴습니다. RG DS에서는 3DS 에뮬레이터 [Peel](https://github.com/ievy3/Peel)에 쓴 Mesa 그래픽 드라이버를 앱 안에 넣어 쓰고, 시스템 드라이버는 그대로 둡니다.

## 기본 조작

| 화면 | 버튼 | 동작 |
| --- | --- | --- |
| 게임 목록 | **A** / **X** / **Y** | 실행 / 즐겨찾기 / 게임 정보 |
| 게임 목록 | **L** · **R** / **L2** · **R2** | 탭 이동 / 페이지 이동 |
| 게임 목록 | **START** / **L3** / **R3** | 설정 / 검색 / 보기 바꾸기 |
| 게임 중 | 아래 화면의 **일시정지** | 일시정지 메뉴 열기 |
| 게임 중 | 아래 화면의 **뒷면 터치** · **앞면 터치** | 터치할 면 고르기 |
| 게임 중 | 아래 화면의 **게임 화면** | 아래 화면에도 게임 띄우기 |
| 게임 중 | 아래 화면의 **성능** | 성능 현황판 띄우기 |
| 일시정지 메뉴 | **A** / **B** | 선택 / 뒤로 |

## 기기별 차이

| | Duo Lite | RG DS |
| --- | --- | --- |
| 기본 내부 해상도 | 1배 (960×544) | 2/3배 (640×362) |
| 그래픽 드라이버 | 시스템의 것 | ZIP에 든 Mesa |
| 현황판의 GPU 사용률 | 나옴 | 나오지 않음 |
| 스피커 소리 | 아직 확인하지 못함 | RPG로만 확인 |
| 터치 | 시험용 입력으로만 확인 | 시험용 입력으로만 확인 |

**RG DS Plus.** 초기판으로 RPG의 첫 이야기 장면까지 실행했습니다. 화면에 띄우지 않고 소리도 끈 시험이었습니다. 지금 판은 PC에서 게임 목록만 확인했습니다.

## 알려진 한계

- Duo Lite에서 3D 액션 게임을 103번 켜는 동안 한 번은 첫 화면이 나오기 전에 저절로 꺼졌습니다. 원인은 아직 모릅니다.
- Duo Lite에서는 일부 3D 장면을 한 줄 걸러 그리고 빈 줄을 채웁니다. 가는 선이 흐려지거나 떨릴 수 있습니다.
- 잔향과 필터 같은 일부 소리 처리가 아직 없어 게임 소리가 원래와 다를 수 있습니다.
- 아무 때나 저장하는 상태 저장 기능은 없습니다. 끄기 전에 게임 안에서 저장해야 합니다.
- 세이브 백업과 복원, 화이트와 블랙 테마는 PC에서만 시험했습니다.
- 게임 안의 버튼 배치를 기기에서 하나씩 눌러 확인한 기록은 아직 없습니다.
- 게임기의 화면 키보드로는 영문과 숫자만 검색할 수 있습니다.
- 이어서 실행한 기록은 Duo Lite에서 13분, RG DS에서 4분이 가장 깁니다. 더 오래 플레이해도 괜찮은지는 아직 모릅니다.

## 소스와 빌드

이 저장소에는 안내문, 그림과 업데이트 목록이 있습니다. 각 판의 소스 전체는 라이브러리까지 묶어 [릴리스](https://github.com/ievy3/LeVita/releases/tag/v0.1.1)에 `LeVita-<버전>-<기기>-source.tar.xz`로 올립니다.

빌드 방법은 Vita3K와 같고, 대상은 Qt를 뺀 ARM64 Linux입니다. 묶음 안의 `SOURCE.txt`와 `building.md`부터 보세요. 게임 목록 프로그램은 `vita3k/levita`에 있고 `bench/levita_release.py`가 ZIP을 만듭니다. 한 번에 빌드하는 스크립트는 아직 없습니다.

## 크레딧과 라이선스

LeVita는 [Noctil Patchworks (@ievy3)](https://github.com/ievy3)가 만듭니다. PS Vita 에뮬레이션은 [Vita3K](https://github.com/Vita3K/Vita3K) 팀과 기여자들이 쌓아 온 성과이며, LeVita는 그 소스를 고쳐 만든 프로그램입니다. [Vita3K-Plus](https://github.com/nckstwrt/Vita3K-Plus)의 수정도 골라 옮겼고, 그중 일부는 [Vita3K-nx](https://github.com/NaGaa95/Vita3K-nx)에서 온 것입니다. 실제 PS Vita와 맞는지는 [VitaAutotests](https://github.com/Vita3K/VitaAutotests)로 확인하고, 그래픽 드라이버는 [Mesa](https://mesa3d.org)를 씁니다.

시스템은 [BananaLinux](https://github.com/Bananalinux/BananaLinux) 프로젝트의 BananaOS입니다. Duo Lite용으로는 [@dj5927](https://github.com/dj5927)의 [BananaOS Duo](https://github.com/dj5927/BananaLinux-Duo)와 [@rzrbld](https://github.com/rzrbld)의 [Duo Lite 포트](https://github.com/rzrbld/bananaos_duo)가 있습니다. 모든 분께 감사드립니다.

LeVita의 문제는 위에 적은 프로젝트들이 아니라 [여기](https://github.com/ievy3/LeVita/issues/new/choose)에 알려 주세요.

LeVita의 소스는 Vita3K와 같이 [GNU GPL 2판](LICENSE)을 따릅니다. 각 릴리스에 그 판의 소스 전체를 함께 올립니다. 외부 구성 요소는 각자의 라이선스를 따릅니다.

<sub>PlayStation과 PS Vita는 Sony Interactive Entertainment의 상표입니다.</sub>
