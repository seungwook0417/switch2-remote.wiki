[English](Moonlight) · **한국어**

브라우저 탭 대신 [Moonlight](https://moonlight-stream.org) 앱으로 플레이합니다. 선택 기능이고, 켜도 브라우저 접속은 그대로 함께 됩니다. [설치](Installation-ko)를 마친 서버와 5분쯤이 필요합니다.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-two-ways.ko.svg" alt="플레이하는 두 가지 방법: 브라우저는 설치할 것이 없고 터치 컨트롤러 · 키보드 · 게임패드를 쓰며 HD 진동과 친구용 링크가 됩니다. Moonlight 앱은 실물 게임패드에 맞는 네이티브 앱이고 PIN으로 페어링합니다. 둘 다 같은 리눅스 호스트로 들어가 Switch 2와 이어집니다." width="100%">

**목차:** [브라우저와 Moonlight](#브라우저와-moonlight) · [1. 켜기](#1-켜기) · [2. 앱 설치](#2-moonlight-앱-설치) · [3. 서버 추가](#3-서버-추가) · [4. PIN 넣기](#4-pin-넣기) · [5. 패드를 연결하고 플레이](#5-패드를-연결하고-플레이) · [자리](#자리) · [페어링된 기기](#페어링된-기기) · [네트워크와 안전](#네트워크와-안전) · [달라지는 점](#브라우저와-달라지는-점) · [안 될 때](#안-될-때)

## 브라우저와 Moonlight

- **브라우저:** 설치할 것이 없습니다. 터치 컨트롤러, 키보드, HD 진동, 친구용 관전 · 자리 링크가 됩니다. 여기서 시작하세요: [사용 설명서](User-Guide-ko#브라우저로-플레이).
- **Moonlight:** Windows, macOS, Linux, Android, iOS, Apple TV, Steam Deck용 네이티브 앱입니다. 실물 패드로 하고 앱이 편할 때 고릅니다. LAN에서 한 번 잰 결과로는 브라우저보다 화면이 약 55ms 먼저 나왔습니다(22회 중앙값, PC 한 대에서 잰 상대 비교이며 `wolf`가 다시 인코딩하던 때의 값).
- **둘을 함께** 켜 둘 수 있고, 둘 다 같은 Switch 2를 조작합니다. 설정, 스위치와의 페어링, 스위치 깨우기는 브라우저에서 합니다.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight.ko.svg" alt="네 단계: compose 프로필 moonlight를 켜고, Moonlight 앱에서 호스트를 추가하면 PIN 4자리가 나오고, 설정 → 링크 공유 · Moonlight에 PIN을 넣은 뒤, 앱 Switch 2를 시작합니다. 아래는 Moonlight 앱에서 wolf, moonlight-bridge, nxbt를 거쳐 Switch 2로 가는 경로." width="100%">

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

**이렇게 보입니다:** `docker compose ps`에 `wolf`와 `moonlight-bridge` 두 서비스가 더 나옵니다. 웹 앱의 **설정**에 **링크 공유 · Moonlight** 줄이 생깁니다.

**안 보이면:** 이 줄은 관리자에게만 보입니다. `TOKEN`을 넣었다면 `?k=<토큰>`을 붙인 주소로 한 번 엽니다. `wolf`가 계속 다시 시작하면 호스트에서 `sudo modprobe uinput uhid`를 실행하고 `docker compose logs wolf`를 봅니다.

## 2. Moonlight 앱 설치

플레이할 기기에 [moonlight-stream.org](https://moonlight-stream.org)나 앱 스토어에서 받습니다. 그 기기는 서버와 같은 LAN에 있거나, 같은 Tailscale tailnet에 있어야 합니다.

## 3. 서버 추가

1. **Moonlight를 엽니다.**
2. **이렇게 보입니다:** 같은 LAN이면 몇 초 안에 **Switch 2**라는 컴퓨터가 나옵니다.
3. **안 보이면** 직접 추가합니다. **+**(호스트 추가)를 누르고 서버의 LAN 주소나 Tailscale 주소를 넣습니다.
4. **Switch 2를 고릅니다.** Moonlight가 **PIN 4자리**를 보여 주고 기다립니다.

## 4. PIN 넣기

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight-pair.ko.svg" alt="Moonlight 앱에서 서버를 추가하면 PIN 4자리가 나옵니다. 웹 앱의 설정 → 링크 공유 · Moonlight에서 기다리는 요청에 그 PIN을 넣고 페어링을 누른 뒤, 앱 Switch 2를 시작합니다." width="100%">

1. 아무 브라우저에서 **웹 앱을 열고**(`http://<서버-IP>:8080`) 톱니바퀴를 누른 뒤 **링크 공유 · Moonlight**을 누릅니다.
2. **이렇게 보입니다:** 몇 초 안에 내 기기의 주소가 적힌 요청이 뜹니다.
3. **숫자 4자리를 넣고** **페어링**을 누릅니다.
4. **이렇게 보입니다:** Moonlight가 PIN 화면에서 넘어가고, 기기가 **페어링된 기기**에 나옵니다.

**안 되면:** PIN을 잘못 넣었거나, Moonlight가 이미 기다리기를 그만둔 뒤였습니다(PIN 창을 닫았거나 앱을 오래 뒤로 보냈을 때). Moonlight에서 서버를 다시 고릅니다. **Moonlight에 오류 400이 나오면** 한 번 더 고릅니다. 호스트는 끝나지 않은 시도 뒤의 한 번을 거절합니다. 그다음 Moonlight에 PIN이 떠 있는 동안 새 PIN을 넣습니다.

**팁:** **페어링**을 누를 때까지 Moonlight의 PIN 창을 닫지 마세요. 웹 앱은 다른 기기에서 여는 것이 쉽습니다. 폰 한 대로 한다면 브라우저로 넘어가 PIN을 넣고 바로 Moonlight로 돌아옵니다.

## 5. 패드를 연결하고 플레이

1. Moonlight를 돌리는 기기에 **패드를 연결합니다**(USB나 블루투스). 폰에서는 Moonlight의 화면 컨트롤러를 써도 됩니다.
2. Moonlight에서 **앱 Switch 2를 시작합니다.**
3. **이렇게 보입니다:** 스위치 화면이 나옵니다. 버튼을 누릅니다. 패드는 첫 입력 때 붙고, 그 입력부터 Switch로 전달됩니다. 반응이 없으면 한 번 더 누르세요.

**버튼**은 스위치처럼 위치를 따릅니다. 아래 버튼이 **B**, 오른쪽이 **A**입니다. Xbox 패드에 적힌 글자대로 쓰려면 웹 앱의 **설정 → 링크 공유 · Moonlight → Moonlight 버튼 재지정**에서 **Xbox 글자대로**를 누릅니다. HOME은 패드의 가이드 버튼(PS, Xbox, HOME)이고, 앱과 시스템이 넘겨줄 때 됩니다.

**끝낼 때는** Moonlight에서 세션을 종료합니다. PC에서는 `Ctrl+Alt+Shift+Q`입니다.

## 자리

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-multipad.ko.svg" alt="패드는 붙는 순서대로 1P, 2P, 3P 를 받습니다. 진동은 그 자리의 패드만 울립니다. 차례 따라가기는 쉬고 있는 패드를 맡은 자리 가운데 울리는 자리로 옮깁니다." width="100%">

자리는 Moonlight 컨트롤러 번호를 따릅니다. 1번 컨트롤러가 첫 빈 자리, 2번이 그다음이고 서버의 블루투스 어댑터 수까지입니다. 패드를 다시 연결하면 같은 자리로 돌아오고, 진동은 그 자리의 패드만 울립니다. 빈 자리가 남아 있으면 브라우저가 맡은 자리는 건너뜁니다.

- **패드 하나로 여러 자리:** `−` 를 누른 채 `L` / `R` 로 자리를 옮겨 버튼을 한 번 누르면 그 자리도 맡습니다. 옮길 때 자리 번호만큼 떨리고, 맡은 자리가 울리면 저절로 넘어갑니다. `.env`에 `TURN_FOLLOW=0`을 넣으면 넘어가지 않습니다.
- **누르지 않고 시작:** 브라우저와 달리 화면을 누를 필요가 없습니다. iPad 에서 패드 진동을 받는 방법이기도 합니다(Safari 는 진동이 없음). 가로 Joy-Con 자리도 됩니다. 자리가 동작하는 방식: [여러 명 플레이](User-Guide-ko#여러-명-플레이).

## 페어링된 기기

**설정 → 링크 공유 · Moonlight**에 페어링된 기기가 모두 나옵니다. 옆의 **해제**를 누르고 확인하면 그 기기는 PIN으로 다시 페어링해야 합니다. 페어링된 기기는 해제할 때까지 보고 조작할 수 있습니다.

## 네트워크와 안전

- Moonlight는 **집 안 네트워크(LAN)나 Tailscale에서만** 씁니다. 공유기에서 열 것은 없습니다.
- 공유기에서 **Moonlight 포트를 포트포워딩하지 마세요**(`47984`, `47989`, `48010/tcp`, `47999`, `48100`, `48200/udp`).
- `TOKEN`과 관전 · 자리 링크는 Moonlight에 적용되지 않습니다. 접속은 페어링으로 정해지고 페어링 화면은 관리자의 것이므로, **`TOKEN`을 넣으세요.**

## 브라우저와 달라지는 점

- **진동:** HD 진동 대신 모터 2개 진동입니다.
- **터치:** 우리 화면 컨트롤러 대신 Moonlight의 오버레이를 씁니다. 키보드와 마우스는 스위치로 가지 않습니다.
- **접속:** 주소나 링크 대신 기기마다 PIN으로 페어링합니다. 관전 전용은 없습니다.
- **버튼:** Moonlight가 아니라 웹 앱에서 바꿉니다. **설정 → 링크 공유 · Moonlight → Moonlight 버튼 재지정**에서 컨트롤러 번호별로 고르고, **Xbox 글자대로**를 한 번 누르면 A/B와 X/Y가 맞바뀝니다. 캡처는 패드가 Nintendo 타입으로 잡힐 때만 됩니다.
- **모션:** DualSense 같은 패드의 자이로를 씁니다. 실험적입니다.
- **영상:** Moonlight 앱 설정의 **비디오 코덱**에 따라 다릅니다. **H.264**면 서버가 화면을 다시 인코딩하지 않고 그대로 보냅니다. 지연이 줄고 화질 손실이 더 생기지 않지만, 해상도와 비트레이트는 서버가 정하고(Moonlight에서 고른 값은 무시됨. 서버가 GPU로 인코딩하면 1080p60 · 10Mbps, CPU로 인코딩하면 웹 앱의 화질 프리셋) 패킷 손실 뒤 최대 2초 멈출 수 있습니다. **HEVC**(자동 설정이 대개 고르는 값)면 서버가 Moonlight용으로 다시 인코딩합니다. Moonlight의 해상도와 비트레이트가 적용되고 손실은 바로 복구됩니다. 망이 좋으면 H.264, 패킷이 자주 빠지면 HEVC를 고르세요.

## 안 될 때

먼저 웹 앱을 열어 보세요. 거기서도 게임이 안 보이면 스위치가 절전 중이거나 인코더가 돌지 않는 것입니다. 절전이면 웹 앱의 **스위치 깨우기**를 누릅니다.

나머지는 저장소 한 곳에 모아 두었습니다. **[Moonlight로 연결: 안 될 때](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md#안-될-때)**: 서버가 안 보임, 페어링 요청이 안 뜸, 페어링이 끝나지 않거나 오류 400, Moonlight만 화면이 검음, 패드가 안 먹음, 처음부터 다시 하는 방법.
