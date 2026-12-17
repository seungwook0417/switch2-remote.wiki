[English](Moonlight) · **한국어**

브라우저 탭 대신 [Moonlight](https://moonlight-stream.org) 앱으로 플레이합니다. 선택 기능이고, 켜도 브라우저 접속은 그대로 함께 됩니다. [설치](Installation-ko)를 마친 서버와 5분쯤이 필요합니다.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-two-ways.ko.svg" alt="플레이하는 두 가지 방법: 브라우저는 설치할 것이 없고 터치 컨트롤러 · 키보드 · 게임패드를 쓰며 HD 진동과 친구용 링크가 됩니다. Moonlight 앱은 실물 게임패드에 맞는 네이티브 앱이고 PIN으로 페어링합니다. 둘 다 같은 리눅스 호스트로 들어가 Switch 2와 이어집니다." width="100%">

**목차:** [브라우저와 Moonlight](#브라우저와-moonlight) · [1. 켜기](#1-켜기) · [2. 앱 설치](#2-moonlight-앱-설치) · [3. 서버 추가](#3-서버-추가) · [4. PIN 넣기](#4-pin-넣기) · [5. 패드를 연결하고 플레이](#5-패드를-연결하고-플레이) · [자리](#자리) · [페어링된 기기](#페어링된-기기) · [네트워크와 안전](#네트워크와-안전) · [달라지는 점](#브라우저와-달라지는-점) · [안 될 때](#안-될-때)

## 브라우저와 Moonlight

- **브라우저:** 설치할 것이 없습니다. 터치 컨트롤러, 키보드, HD 진동, 친구용 관전 · 자리 링크가 됩니다. 여기서 시작하세요: [사용 설명서](User-Guide-ko#브라우저로-플레이).
- **Moonlight:** Windows, macOS, Linux, Android, iOS, Apple TV, Steam Deck용 네이티브 앱입니다. 실물 패드로 하고 앱이 편할 때 고릅니다. LAN에서 한 번 잰 결과로는 브라우저보다 화면이 약 55ms 먼저 나왔습니다(22회 중앙값, 상대 비교).
- **둘을 함께** 켜 둘 수 있고, 둘 다 같은 Switch 2를 조작합니다. 설정, 스위치와의 페어링, 스위치 깨우기는 브라우저에서 합니다.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight.ko.svg" alt="네 단계: compose 프로필 moonlight를 켜고, Moonlight 앱에서 호스트를 추가하면 PIN 4자리가 나오고, 설정 → Moonlight 페어링에 PIN을 넣은 뒤, 앱 Switch 2를 시작합니다. 아래는 Moonlight 앱에서 wolf, moonlight-bridge, nxbt를 거쳐 Switch 2로 가는 경로." width="100%">

## 1. 켜기

서버에서 `compose.yml`이 있는 폴더로 갑니다.

1. **`.env`를 열어** 이 줄 앞의 `#`을 지웁니다(`.env`에 이 줄이 없으면 넣습니다).

   ```sh
   COMPOSE_PROFILES=moonlight
   ```

2. **같은 파일에 `TOKEN`을 넣습니다**(아직 없다면. `openssl rand -hex 16`으로 만듭니다). `TOKEN`이 없으면 웹 앱을 열 수 있는 누구나 Moonlight 기기를 페어링할 수 있습니다.
3. **시작합니다.**

   ```sh
   docker compose up -d
   ```

**이렇게 보입니다:** `docker compose ps`에 `wolf`와 `moonlight-bridge` 두 서비스가 더 나옵니다. 웹 앱의 **설정**에 **Moonlight 페어링** 줄이 생깁니다.

**안 보이면:** 이 줄은 관리자에게만 보입니다. `TOKEN`을 넣었다면 `?k=<토큰>`을 붙인 주소로 한 번 엽니다. `wolf`가 계속 다시 시작하면 호스트에서 `sudo modprobe uinput uhid`를 실행하고 `docker compose logs wolf`를 봅니다.

## 2. Moonlight 앱 설치

플레이할 기기에 [moonlight-stream.org](https://moonlight-stream.org)나 앱 스토어에서 받습니다. 그 기기는 서버와 같은 LAN에 있거나, 같은 Tailscale tailnet에 있어야 합니다.

## 3. 서버 추가

1. **Moonlight를 엽니다.**
2. **이렇게 보입니다:** 같은 LAN이면 몇 초 안에 **Switch 2**라는 컴퓨터가 나옵니다.
3. **안 보이면** 직접 추가합니다. **+**(호스트 추가)를 누르고 서버의 LAN 주소나 Tailscale 주소를 넣습니다.
4. **Switch 2를 고릅니다.** Moonlight가 **PIN 4자리**를 보여 주고 기다립니다.

## 4. PIN 넣기

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight-pair.ko.svg" alt="Moonlight 앱에서 서버를 추가하면 PIN 4자리가 나옵니다. 웹 앱의 설정 → Moonlight 페어링에서 기다리는 요청에 그 PIN을 넣고 페어링을 누른 뒤, 앱 Switch 2를 시작합니다." width="100%">

1. 아무 브라우저에서 **웹 앱을 열고**(`http://<서버-IP>:8080`) 톱니바퀴를 누른 뒤 **Moonlight 페어링**을 누릅니다.
2. **이렇게 보입니다:** 몇 초 안에 내 기기의 주소가 적힌 요청이 뜹니다.
3. **숫자 4자리를 넣고** **페어링**을 누릅니다.
4. **이렇게 보입니다:** Moonlight가 PIN 화면에서 넘어가고, 기기가 **페어링된 기기**에 나옵니다.

**안 되면:** PIN을 잘못 넣었거나, Moonlight가 이미 기다리기를 그만둔 뒤였습니다(PIN 창을 닫았거나 앱을 오래 뒤로 보냈을 때). Moonlight에서 서버를 다시 고릅니다. **Moonlight에 오류 400이 나오면** 한 번 더 고릅니다. 호스트는 끝나지 않은 시도 뒤의 한 번을 거절합니다. 그다음 Moonlight에 PIN이 떠 있는 동안 새 PIN을 넣습니다.

**팁:** **페어링**을 누를 때까지 Moonlight의 PIN 창을 닫지 마세요. 웹 앱은 다른 기기에서 여는 것이 쉽습니다. 폰 한 대로 한다면 브라우저로 넘어가 PIN을 넣고 바로 Moonlight로 돌아옵니다.

## 5. 패드를 연결하고 플레이

1. Moonlight를 돌리는 기기에 **패드를 연결합니다**(USB나 블루투스). 폰에서는 Moonlight의 화면 컨트롤러를 써도 됩니다.
2. Moonlight에서 **앱 Switch 2를 시작합니다.**
3. **이렇게 보입니다:** 스위치 화면이 나옵니다. 버튼을 누릅니다. 패드는 첫 입력 때 붙으므로 아주 짧은 첫 입력은 빠질 수 있습니다. 한 번 더 누르세요.

**버튼**은 스위치처럼 위치를 따릅니다. 아래 버튼이 **B**, 오른쪽이 **A**입니다. HOME은 패드의 가이드 버튼(PS, Xbox, HOME)이고, 앱과 시스템이 넘겨줄 때 됩니다.

**끝낼 때는** Moonlight에서 세션을 종료합니다. PC에서는 `Ctrl+Alt+Shift+Q`입니다.

## 자리

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-multipad.ko.svg" alt="패드는 붙는 순서대로 1P, 2P, 3P 를 받습니다. 진동은 그 자리의 패드만 울립니다. 차례 따라가기를 켜면 쉬고 있는 패드 하나가 울리는 자리로 넘어갑니다." width="100%">

> v0.6.0 부터 됩니다(아직 릴리스 전). v0.5.0 에서는 패드가 붙는 순서대로 빈 자리를 맡고, 자리 단축키와 `TURN_FOLLOW`는 없습니다.

자리는 Moonlight 컨트롤러 번호를 따릅니다. 1번 컨트롤러가 첫 빈 자리, 2번이 그다음이고 서버의 블루투스 어댑터 수까지입니다. 패드를 다시 연결하면 같은 자리로 돌아오고, 진동은 그 자리의 패드만 울립니다. 빈 자리가 남아 있으면 브라우저가 맡은 자리는 건너뜁니다.

- **패드 하나로 여러 자리:** `−` + 왼쪽 스틱 누르기를 누른 채 `L` / `R` 로 자리를 바꾸거나, `.env`에 `TURN_FOLLOW=1`을 넣어 쉬고 있는 패드가 울리는 자리로 넘어가게 합니다.
- **누르지 않고 시작:** 브라우저와 달리 화면을 누를 필요가 없습니다. iPad 에서 패드 진동을 받는 방법이기도 합니다(Safari 는 진동이 없음). 가로 Joy-Con 자리도 됩니다. 자리가 동작하는 방식: [여러 명 플레이](User-Guide-ko#여러-명-플레이).

## 페어링된 기기

**설정 → Moonlight 페어링**에 페어링된 기기가 모두 나옵니다. 옆의 **해제**를 누르고 확인하면 그 기기는 PIN으로 다시 페어링해야 합니다. 페어링된 기기는 해제할 때까지 보고 조작할 수 있습니다.

## 네트워크와 안전

- Moonlight는 **집 안 네트워크(LAN)나 Tailscale에서만** 씁니다. 공유기에서 열 것은 없습니다.
- 공유기에서 **Moonlight 포트를 포트포워딩하지 마세요**(`47984`, `47989`, `48010/tcp`, `47999`, `48100`, `48200/udp`).
- `TOKEN`과 관전 · 자리 링크는 Moonlight에 적용되지 않습니다. 접속은 페어링으로 정해지고 페어링 화면은 관리자의 것이므로, **`TOKEN`을 넣으세요.**

## 브라우저와 달라지는 점

- **진동:** HD 진동 대신 모터 2개 진동입니다.
- **터치:** 우리 화면 컨트롤러 대신 Moonlight의 오버레이를 씁니다. 키보드와 마우스는 스위치로 가지 않습니다.
- **접속:** 주소나 링크 대신 기기마다 PIN으로 페어링합니다. 관전 전용은 없습니다.
- **버튼:** 재지정이 없습니다. 캡처는 패드가 Nintendo 타입으로 잡힐 때만 됩니다.
- **모션:** DualSense 같은 패드의 자이로를 씁니다. 실험적입니다.
- **영상:** 해상도 · 프레임 · 비트레이트는 Moonlight 설정을 따릅니다. 웹 앱의 화질 프리셋이 여전히 상한입니다. H.264는 확인했습니다.

## 안 될 때

**Moonlight가 서버를 못 찾습니다.**
`docker compose ps`에 `wolf`가 있는지 보고, 주소로 호스트를 추가합니다. 기기와 서버가 같은 LAN이나 tailnet에 있어야 합니다.

**설정에 Moonlight 페어링 줄이 없습니다.**
서버를 프로필 없이 시작했거나, 관리자가 아닙니다. `.env`를 확인하고 `docker compose up -d`를 실행한 뒤 `?k=<토큰>`을 붙인 주소로 엽니다.

**요청이 안 뜨거나 페어링이 끝나지 않습니다.**
Moonlight에서 서버를 다시 골라 새 PIN을 받고 바로 넣습니다.

**화면은 나오는데 패드가 안 먹습니다.**
버튼을 한 번 더 누릅니다. 그래도 안 되면 `docker compose logs moonlight-bridge`를 봅니다. `nxbt 연결됨`이 있고, 버튼을 누른 뒤 `패드 연결`로 시작하는 줄이 나와야 합니다. `TOKEN` · `HOST` · `PORT`는 두 서비스가 같아야 하고, 같은 `.env`를 읽으면 같습니다.

**화면이 검거나 영상이 없다고 나옵니다.**
먼저 웹 앱을 열어 보세요. 거기서도 게임이 안 보이면 스위치가 절전 중이거나 인코더가 돌지 않는 것입니다. 절전이면 웹 앱의 **스위치 깨우기**를 누릅니다.

웹 앱에서는 게임이 보이는데 Moonlight만 검다면 호스트의 HEVC(H.265) 인코더가 실패한 것입니다. 0.5.0에서는 기본 설정이 UHD 630 같은 일부 Intel GPU에서 동작하지 않습니다. 업데이트하세요. 새 버전의 compose 파일을 받아 `docker compose up -d`를 실행하면 다음 시작 때 설정이 고쳐집니다. 그 전에는 Moonlight 앱 설정에서 **비디오 코덱**을 **H.264**로 바꿉니다.

**처음부터 다시.**
`docker compose down` 뒤 `docker volume rm <프로젝트>_wolf`를 실행하면 호스트 인증서와 페어링이 모두 지워집니다.

더 보기: 저장소의 [Moonlight로 연결](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md#moonlight로-연결-선택)과 [문제 해결](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.ko.md).
