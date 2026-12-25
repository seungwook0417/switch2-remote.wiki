<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/hero.ko.svg" alt="독에 꽂힌 Switch 2의 HDMI 화면이 옆의 리눅스 박스를 거쳐 WebRTC 영상으로 폰에 가고, 폰의 화면 컨트롤러에서 A를 누르면 블루투스로 Switch에 닿아 폰 속 게임이 반응하는 모습" width="100%"></p>

[English](Home) · **한국어**

switch2-remote는 폰·태블릿·PC 브라우저에서, 또는 Moonlight 앱에서 Nintendo Switch 2를 원격으로 플레이하게 해 줍니다. 독 옆에 늘 켜 둔 작은 리눅스 PC가 HDMI 화면을 캡처해 WebRTC로 브라우저에 보내고, Switch에는 블루투스 컨트롤러로 붙습니다.

Switch에는 아무것도 설치하지 않습니다. 정식 펌웨어 그대로의 Switch 2에서 동작합니다. 영상은 HDMI 출력을 캡처카드로 받고, 입력은 평범한 블루투스 컨트롤러로 들어갑니다.

## 왜 switch2-remote인가

<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-why.ko.svg" alt="Switch 2 한 대는 독에 그대로 있고, 여러 사람이 각자 자기 기기로 플레이합니다. 폰 브라우저, PC의 Moonlight 앱, 태블릿과 게임패드, 그리고 링크로 구경하는 친구. 스위치 깨우기 버튼으로 절전 중인 본체를 켭니다." width="100%"></p>

- **Switch가 없는 친구도 함께 플레이합니다.** 각자 자기 폰, 태블릿, PC, TV로 접속합니다. [자리 링크나 관전 링크](User-Guide-ko#친구용-링크)를 보내 초대합니다. 자리 1~4는 자리마다 블루투스 어댑터가 하나씩 필요합니다(실험적).
- **절전 중인 Switch 2를 페이지에서 깨웁니다.** [스위치 깨우기](User-Guide-ko#switch-2-깨우기)를 누르면 본체까지 가지 않고 바로 플레이합니다.
- **Switch는 독에 그대로 둡니다.** 다른 방에서, 또는 Tailscale로 집 밖에서 플레이합니다. 들고 다니거나 충전할 것이 없습니다.
- **개조가 없습니다.** 정식 펌웨어 그대로의 Switch 2에서 동작하고, 본체에 아무것도 설치하지 않습니다.
- **브라우저만으로, 또는 Moonlight 앱으로.** 브라우저는 설치가 없습니다. 네이티브 앱과 실물 패드가 편하면 Moonlight를 씁니다.
- **쓰던 컨트롤러와 화면 그대로.** DualSense, Xbox 패드, 키보드, 터치를 쓰고, 폰, 태블릿, 모니터, TV에서 봅니다.
- **직접 운영합니다.** 클라우드 계정도, 우리가 운영하는 중계 서버도 없습니다.

Switch는 휴대용 기기지만 한 대뿐입니다. 집의 독에 두면 어느 방에서든, 다른 도시의 친구도, 각자 쓰던 화면과 컨트롤러로 플레이할 수 있습니다.

## 플레이하는 두 가지 방법

<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-two-ways.ko.svg" alt="플레이하는 두 가지 방법: 브라우저는 설치할 것이 없고 터치 컨트롤러 · 키보드 · 게임패드를 쓰며 HD 진동과 친구용 링크가 됩니다. Moonlight 앱은 실물 게임패드에 맞는 네이티브 앱이고 PIN으로 페어링합니다. 둘 다 같은 리눅스 호스트로 들어가 Switch 2와 이어집니다." width="100%"></p>

- **[브라우저로 플레이](User-Guide-ko#브라우저로-플레이):** 주소를 열고 **시작**을 누릅니다. 항상 켜져 있습니다.
- **[Moonlight 앱으로 플레이](Moonlight-ko):** `.env`에 한 줄을 넣고 PIN으로 페어링합니다. 선택 기능입니다.

둘을 함께 켜 둘 수 있습니다.

> **추천 구성: iPad + DualSense.** 컨트롤러를 iPad에 페어링하고, Safari에서 HTTPS 주소로 페이지를 연 뒤, 아무 버튼이나 누릅니다.
> 순서, 버튼 대응, 한계: [iPad + DualSense](User-Guide-ko#ipad--dualsense추천).

## 특징

- **저지연 영상.** 1080p60 영상과 소리를 H.264(Intel · AMD · NVIDIA GPU 또는 CPU)와 Opus로 인코딩해 WebRTC로 재생합니다. 유선 LAN인 저희 환경에서 앱이 잰 네트워크·디코드 구간 영상 지연은 약 10 ms, 서버까지 입력 지연은 약 1 ms입니다. 캡처, 인코딩, 화면 표시는 빠져 있고, 화면 끝까지의 전체 지연은 아직 재지 않았습니다([재는 방법](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.ko.md)).
- **수신기 없는 블루투스 컨트롤러.** 서버가 [NXBT](https://github.com/Brikwerk/nxbt)로 Pro 컨트롤러나 가로로 쥔 Joy-Con L/R을 흉내 냅니다. 블루투스 어댑터 하나에 자리 하나, 최대 4명(실험적).
- **실물 패드, 화면 터치 컨트롤러, 키보드.** 입력은 WebRTC DataChannel(UDP)로 가고, 막히면 스스로 WebSocket으로 넘어갑니다.
- **패드 여러 개.** 패드는 붙는 순서대로 1P · 2P · 3P 를 받고 그 자리를 기억합니다. 진동은 그 자리의 패드만 울리고, 패드 2개로 3~4명이 번갈아 할 때는 패드가 차례를 따라 맡은 자리로 옮겨 갑니다. [여러 명 플레이](User-Guide-ko#여러-명-플레이) 참고.
- **진동과 모션.** HD 진동을 패드와 폰에 전하고, 흔들기는 모든 입력에 버튼이 있고, 기울이기는 폰 센서를 씁니다.
- **설치 없는 웹 앱.** 전체 화면 PWA, 한국어·영어 화면. 설정은 브라우저에 저장됩니다.
- **나쁜 네트워크를 고려.** 스스로 다시 연결하고, 네트워크가 불안하면 표시를 띄우고, 영상을 받지 않고 패드로만 쓰는 모드가 있습니다. 자동 화질은 패킷 손실이 나면 프리셋을 낮춥니다.
- **페이지에서 Switch 2 깨우기.** 갖고 있는 Switch 2 컨트롤러로 한 번 등록하면 됩니다.
- **친구용 링크.** 접속 토큰을 켜면 보기만 하는 링크나 한 자리만 조작하는 링크를 줄 수 있고, 서버가 그 권한을 지킵니다.
- **앱이 편하면 Moonlight로.** `.env`에 한 줄을 넣으면 브라우저 옆에 Moonlight 호스트가 함께 뜨고, 기기는 PIN으로 페어링합니다. [Moonlight](Moonlight-ko) 참고.
- **진단.** 캡처 장치, 블루투스, Switch 연결, 인코더, 송출, 입력 경로, 지연을 한 화면에서 정상·주의·문제로 보여 줍니다.


## 화면

| 폰에서 플레이 | 진단 |
|---|---|
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/play-phone-landscape.webp" alt="가로로 놓은 폰에 Switch 2 HOME 메뉴가 나오고 그 위에 화면 컨트롤러가 겹쳐 있는 모습" width="420"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/diagnostics.ko.webp" alt="세로 폰의 진단 화면: 캡처 장치부터 버전까지 모든 줄이 정상이고 영상 지연과 입력 지연이 ms로 나옴" width="200"> |
| **통계 오버레이** | **설정** |
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/stats-overlay.webp" alt="왼쪽 위에 해상도, 프레임, 비트레이트, 지연, 패킷 손실, 입력 왕복 시간이 나오는 통계 오버레이" width="420"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/settings-home.webp" alt="두 열로 나온 설정 첫 화면: 왼쪽에 화질, 자동 화질, 영상 끄고 패드만, 다시 연결, 오른쪽에 묶음 네 개" width="420"> |

스크린샷의 화면 글자는 대부분 영어입니다. 한국어 화면도 배치는 같습니다.

## 동작 구조

<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/architecture.ko.svg" alt="영상: Switch 2 HDMI → 캡처카드 → encoder 컨테이너 → mediamtx → WebRTC로 브라우저. 입력: 브라우저가 UDP DataChannel이나 WebSocket으로 nxbt 컨테이너에 보내고, nxbt가 블루투스 컨트롤러로 Switch에 전달. 진동은 반대 방향." width="100%"></p>

`compose.yml` 하나가 컨테이너 세 개를 띄웁니다. `encoder`는 ffmpeg로 캡처·인코딩, `mediamtx`는 WebRTC(WHEP)로 영상 송출, `nxbt`는 웹 앱·입력 중계·블루투스 컨트롤러를 맡습니다. `COMPOSE_PROFILES=moonlight`를 켜면 둘이 더 뜹니다(그림에는 없음): Moonlight 호스트인 `wolf`와, 그 패드를 `nxbt`로 넘기는 `moonlight-bridge`입니다. 그 경로는 [Moonlight](Moonlight-ko) 페이지 그림에 있습니다. 서비스, NXBT 패치, 파일 구성은 [아키텍처](https://github.com/seungwook0417/switch2-remote/blob/main/docs/architecture.ko.md)에 있습니다.

## 다음으로

- **[설치](Installation-ko):** 준비물, 미리 빌드한 이미지로 설치, 첫 페어링, HTTPS·원격 접속, 설치 문제.
- **[사용 설명서](User-Guide-ko):** 브라우저로 플레이하는 단계별 안내, 화면과 설정, 컨트롤러, 진동·모션, Switch 깨우기, 친구용 링크, 상황별 구성, 단축키, 자주 묻는 질문.
- **[Moonlight](Moonlight-ko):** 켜기, 서버 추가, PIN 페어링, 패드와 자리, 안 될 때.
- 저장소 문서: [설정](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md)(환경 변수, 볼륨, 포트), [문제 해결](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.ko.md), [지연 재기](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.ko.md), [변경 내역](https://github.com/seungwook0417/switch2-remote/blob/main/CHANGELOG.md).
- 버그를 찾았다면 **설정 → 진단**의 복사한 글을 [버그 신고](https://github.com/seungwook0417/switch2-remote/issues/new/choose)에 붙여 주세요.

---

MIT 라이선스. 단 `nxbt/hd_rumble.py`는 GPL-2.0-only 입니다([README](https://github.com/seungwook0417/switch2-remote/blob/main/README.ko.md#라이선스와-감사)). Nintendo Switch, Joy-Con, Pro Controller는 Nintendo의 상표입니다. 이 프로젝트는 Nintendo와 관계가 없고 Nintendo의 보증이나 후원을 받지 않습니다.
