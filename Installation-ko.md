[English](Installation) · **한국어**

Switch 2 옆에 서버를 꾸리고 폰·태블릿·PC에서 페이지를 여는 데까지를 다룹니다. 더 자세한 참고는 저장소의 [설정](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md)과 [문제 해결](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.ko.md)에 있습니다.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-hardware.ko.svg" alt="Switch 2는 독에 꽂아 둡니다. 독의 HDMI를 캡처카드에 잇고, 캡처카드는 리눅스 호스트의 USB 3 포트에 꽂습니다. 호스트의 블루투스 어댑터는 Switch에서 몇 미터 안에 둡니다. 폰·태블릿·PC는 LAN이나 Tailscale로 호스트에 접속합니다." width="100%">

## 준비물

### 서버 쪽

| | 항목 | 비고 |
|---|---|---|
| 필수 | Nintendo Switch 2 + 독 | HDMI 출력을 위해 독(TV) 모드 |
| 필수 | HDMI 캡처카드 | 1080p60을 내는 UVC 장치, **USB 3 포트**에 연결. 확인한 제품: Genki ShadowCast 3 Pro |
| 필수 | 블루투스 어댑터 | 내장 또는 BlueZ 호환 USB 동글, Switch에서 몇 미터 안. 확인한 제품: Intel AX201 |
| 필수 | Docker Compose가 되는 리눅스 호스트 | Switch 옆에 늘 켜 두는 **x86-64** 또는 **arm64** 기기. arm64는 실제 기기에서 검증하지 않았고 Moonlight 프로필을 쓸 수 없습니다. 확인한 환경: Ubuntu, Intel i7-10700 |
| 권장 | H.264 인코딩이 되는 GPU | Intel 내장 GPU(검증), AMD, NVIDIA. 인코더가 스스로 고르며, GPU가 없으면 CPU로 인코딩합니다(x264). [영상 인코더](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md#영상-인코더) 참고 |
| 권장 | HTTPS | 실물 패드, 화면 꺼짐 방지, 기울이기 조작에 브라우저가 요구. [HTTPS와 원격 접속](#https와-원격-접속) 참고 |
| 선택 | 확장 광고를 지원하는 블루투스 5.0 어댑터 | [Switch 깨우기](User-Guide-ko#switch-2-깨우기)에만 필요 |
| 선택 | 블루투스 어댑터 추가 | 사람 하나에 하나, 최대 4개(실험적). ASUS USB-BT400 권장, [여러 명 플레이](User-Guide-ko#여러-명-플레이) 참고 |

호스트를 고르기 전에 알아 둘 것:

- `nxbt` 컨테이너는 자체 `bluetoothd`를 띄우고 어댑터를 통째로 씁니다. 그 호스트의 다른 블루투스 기기는 끊기므로 전용 호스트나 전용 어댑터를 쓰세요.
- `nxbt`는 블루투스 HCI 소켓에 닿으려고 `network_mode: host`와 `privileged: true`로 돕니다.
- 별도 컨트롤러 어댑터, HDMI 더미 플러그, Sunshine을 돌리는 게임용 PC는 필요 없습니다. Moonlight는 선택 기능이고 호스트가 같은 스택에서 돕니다: [Moonlight](#moonlight-선택) 참고.

### 클라이언트 쪽

요즘 브라우저면 영상은 다 나옵니다. 나머지는 브라우저와 HTTPS 여부에 따라 다릅니다.

| | LAN의 평문 `http://` | HTTPS |
|---|---|---|
| 영상·소리 | 됨 | 됨 |
| 화면 컨트롤러, 키보드 | 됨 | 됨 |
| 실물 패드(Gamepad API) | 안 됨 | 됨 |
| 화면 꺼짐 방지(wake lock) | 안 됨 | 됨 |
| 기울이기 조작(`DeviceMotionEvent`) | 안 됨 | 됨 |

| 브라우저 | 패드 진동 | 패드 없을 때 |
|---|---|---|
| Android Chrome | 됨 | 폰 진동(세기 고정) |
| PC Chrome·Edge, macOS Safari | 됨 | — |
| iPad Safari | 안 됨(WebKit에 `vibrationActuator` 없음) | 진동을 화면에 표시가 저절로 켜짐 |

iPad에서 DualSense를 쓰려면 iPadOS 14.5 이상이 필요합니다.

## 미리 빌드한 이미지로 설치

x86-64 · arm64 이미지가 GitHub Container Registry에 올라가 있어 저장소를 받거나 빌드할 필요가 없습니다.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-install-steps.ko.svg" alt="compose.yml과 .env를 받고, 필요하면 .env에 장치를 적고, 환경을 점검하고, 실행하고, Switch에서 페어링한 뒤 8080 포트의 페이지를 엽니다." width="100%">

1. **파일 두 개 받기.** 빈 폴더에 compose 파일과 설정 파일을 받습니다.

   ```sh
   mkdir switch2-remote && cd switch2-remote
   curl -fsSL -o compose.yml https://raw.githubusercontent.com/seungwook0417/switch2-remote/v0.8.0/compose.image.yml -o .env https://raw.githubusercontent.com/seungwook0417/switch2-remote/v0.8.0/.env.example
   ```

   **이렇게 보입니다:** 폴더에 `compose.yml`과 `.env`가 있습니다(`ls -a`).

2. **필요하면 `.env` 고치기.** 모든 줄이 주석과 설명으로 들어 있어 그대로 두어도 기본값으로 동작합니다. 보통 바꾸는 것은 캡처카드입니다. 기본값은 영상 `/dev/video0`, 소리 `hw:CARD=S3,DEV=0`(ShadowCast)입니다. 다르면 찾아봅니다.

   ```sh
   v4l2-ctl --list-devices
   arecord -l
   ```

   그리고 `.env`에서 이 줄들의 `#`을 지우고 값을 넣습니다.

   ```sh
   VIDEO_DEVICE=/dev/video2
   AUDIO_DEVICE=hw:CARD=S3,DEV=0
   ```

   다른 사람이 서버에 닿을 수 있으면 `TOKEN`도 여기에 넣습니다.

3. **환경 점검.** 블루투스, 캡처카드, GPU(있으면 Tailscale도)를 확인합니다. 같은 장치를 쓰므로 서비스를 멈춘 상태에서 실행하세요.

   ```sh
   docker compose run --rm nxbt check
   ```

   줄마다 `[OK]`, `[FAIL]`, `[WAIT]`(하드웨어를 아직 안 꽂음), `[SKIP]` 중 하나가 붙고 마지막 줄이 `RESULT: PASS` 또는 `RESULT: FAIL` 입니다.

4. **실행.**

   ```sh
   docker compose up -d
   ```

5. **페어링**(다음 절).

6. 브라우저에서 `http://<서버-IP>:8080`을 열고 **시작**을 누릅니다. 홈 화면에 추가하면 앱처럼 전체 화면으로 열립니다.

## 첫 페어링

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-pairing.ko.svg" alt="Switch 2에서 설정 → 컨트롤러와 주변기기 → 컨트롤러 잡는 방법/순서 변경을 엽니다. 서버가 Pro 컨트롤러로 붙습니다. 나타나지 않으면 페이지에서 L과 R을 함께 누릅니다. Switch에서 A로 화면을 닫습니다. 그 뒤로는 다시 시작해도 저절로 붙습니다." width="100%">

1. Switch 2에서 **설정 → 컨트롤러와 주변기기 → 컨트롤러 잡는 방법/순서 변경**을 엽니다.
2. 처음 실행하면 Pro 컨트롤러로 페어링을 기다립니다. Switch에 나타나면 **A**로 화면을 닫습니다.
3. 그 뒤로 다시 시작하면 `bt` 볼륨에 저장된 Switch 주소로 저절로 다시 붙습니다.

나중에 다시 페어링하려면 Switch에서 **컨트롤러 잡는 방법/순서 변경**을 열고 웹 앱의 **설정 → 스위치 연결 → 다시 페어링**을 누르거나, 한 번 이렇게 실행합니다.

```sh
PAIR=1 docker compose up -d
```

등록되면 `PAIR` 없이 `docker compose up -d`를 다시 실행합니다.

이 컨트롤러가 붙어 있을 때 Switch에서 피할 것 두 가지: **"컨트롤러 업데이트"** 를 실행하지 마세요(0%에서 멈춥니다. `docker compose stop nxbt`로 취소). **컨트롤러 찾기** 화면에서 `−`나 `+`를 길게 누르지 마세요. 등록이 풀릴 수 있습니다.

## .env 설정

Docker Compose는 같은 폴더의 `.env`를 읽습니다. 모든 값에 기본값이 있으니 필요한 것만 적으세요.

| 변수 | 기본값 | 하는 일 |
|---|---|---|
| `VIDEO_DEVICE` | `/dev/video0` | V4L2 캡처 장치 |
| `AUDIO_DEVICE` | `hw:CARD=S3,DEV=0` | ALSA 캡처 장치(`arecord -l`) |
| `ENCODER` | `auto` | H.264 인코더: `auto`(VAAPI → NVENC → x264), `vaapi`, `nvenc`, `x264` |
| `VAAPI_DEVICE` | `/dev/dri/renderD128` | VAAPI 렌더 노드(Intel, AMD) |
| `CAPTURE_FORMAT` | `auto` | `auto`는 1080p60에서 `nv12` → `yuyv422` → `mjpeg` 순으로 시험해 결과를 기억. 하나를 지정할 수도 있음 |
| `HOST` | `0.0.0.0` | 웹 앱이 듣는 주소. 로컬 리버스 프록시나 Tailscale 로만 열 때는 `127.0.0.1` |
| `PORT` | `8080` | 웹 앱, `/ws`, `/whep` 포트 |
| `TOKEN` | (없음) | 접속 토큰. 켜면 `?k=<토큰>`으로 연 기기만 보고 조작 가능 |
| `PAIR` | (없음) | `1`이면 저장된 Switch 주소를 무시하고 페어링을 기다림 |
| `SLOTS` | `4` | 최대 자리 수(블루투스 어댑터 하나에 하나) |
| `ICE_URL` | (없음) | 집 밖 접속용 `stun:`, `turn:`, `turns:` 서버 하나. |
| `ICE_USERNAME`, `ICE_PASSWORD` | (없음) | `ICE_URL`의 TURN 서버 계정. |
| `PUBLIC_HOST` | (없음) | `8189/udp`를 포트포워딩할 때 공유기의 공인 IP나 DNS 이름. |
| `COMPOSE_PROFILES` | (없음) | `moonlight`로 두면 Moonlight 호스트도 함께 시작. [Moonlight](Moonlight-ko) 참고 |
| `TURN_FOLLOW` | (켬) | `0`이면 쉬는 Moonlight 패드가 울리는 자리로 저절로 넘어가지 않음 |

볼륨·포트까지 담은 전체 표는 [설정](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md#환경변수)에 있습니다.

접속 토큰은 추측하기 어려운 값(예: `openssl rand -hex 16`)을 `.env`에 `TOKEN=<토큰>`으로 적고 `docker compose up -d`를 실행합니다. 그다음 기기마다 `http://<서버-IP>:8080/?k=<토큰>`을 한 번 엽니다. 브라우저가 토큰을 저장하고 주소창에서 지웁니다.

## 소스에서 빌드

코드를 고치거나 마지막 릴리즈보다 새 기능을 쓰려면 저장소를 받아 로컬에서 빌드하는 `compose.yml`을 씁니다.

```sh
git clone https://github.com/seungwook0417/switch2-remote.git
cd switch2-remote
docker compose up -d --build --remove-orphans
```

`.env`와 페어링 절차는 같습니다.

## Moonlight (선택)

Moonlight 앱으로도 플레이하려면 `.env`에서 `COMPOSE_PROFILES=moonlight` 앞의 `#`을 지우고, `TOKEN`을 넣고, `docker compose up -d`를 실행합니다. 그다음 **[Moonlight](Moonlight-ko)**를 따라 앱에서 서버를 추가하고 **설정 → 링크 공유 · Moonlight**에 PIN을 넣습니다. 브라우저 접속은 그대로 함께 됩니다.

## 업데이트

미리 빌드한 이미지는 새 버전의 compose 파일만 받아 `docker compose up -d`를 다시 실행합니다.

```sh
curl -fsSL -o compose.yml https://raw.githubusercontent.com/seungwook0417/switch2-remote/<새 태그>/compose.image.yml
docker compose up -d
```

이미지 태그는 릴리즈 번호(예: `0.8.0`)로 고정돼 있고 `latest`는 쓰지 않습니다. `.env`는 다시 받지 않습니다. 받으면 설정이 덮어써집니다. compose 파일은 Docker Compose 2.23.1 이상이 필요합니다(`docker compose version`으로 확인). 소스로 받았다면 `git pull` 뒤 위의 빌드 명령을 다시 실행합니다.

Switch 주소와 설정은 `bt`, `config` 볼륨에 남으므로 업데이트해도 다시 페어링할 필요가 없습니다. `docker compose down -v`는 이 볼륨을 지우니 쓰지 마세요.

## HTTPS와 원격 접속

LAN의 평문 `http://`에서도 영상, 화면 컨트롤러, 키보드는 됩니다. 패드, 화면 꺼짐 방지, 기울이기 조작은 HTTPS가 필요합니다.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-remote-access.ko.svg" alt="LAN의 평문 http로는 영상, 화면 컨트롤러, 키보드가 됩니다. Tailscale serve나 리버스 프록시로 HTTPS를 더하면 브라우저가 패드, 화면 꺼짐 방지, 기울이기 조작도 허용합니다." width="100%">

**Tailscale(권장).** 호스트와 각 기기에 [Tailscale](https://tailscale.com)을 설치하고 호스트에서 실행합니다.

```sh
sudo tailscale serve --bg http://127.0.0.1:8080
```

tailnet 안의 어느 기기에서든 `https://<호스트>.<tailnet>.ts.net`을 엽니다. 인증서는 자동입니다. Tailscale 로만 접속한다면 `HOST=127.0.0.1`로 `8080` 포트를 LAN에서 닫으세요.

**리버스 프록시**(Caddy, nginx 등). `/ws`의 WebSocket 업그레이드를 포함해 HTTPS를 `http://127.0.0.1:8080`으로 넘깁니다. 원래 `Host` 헤더를 그대로 넘기거나(nginx: `proxy_set_header Host $host;`) `X-Forwarded-Host`를 붙이세요. `Origin`과 `Host`가 다르면 서버가 `/ws`, `/whep`, `/ice`를 거절합니다. `8189/udp`(영상)와 호스트 UDP(입력)는 닿게 둡니다. LAN 밖에서 프록시에 닿는다면 프록시에서 인증을 거세요.

**Tailscale 없이 집 밖에서.** `8189/udp`를 호스트로 포트포워딩하고 `PUBLIC_HOST`를 설정합니다. 입력도 UDP를 쓰게 하려면 `ICE_URL`에 STUN 서버를 더합니다. 통신사 NAT나 엄격한 방화벽 뒤라면 `ICE_URL`에 TURN 중계 서버를 씁니다. 절차와 coturn 예시는 [집 밖에서 접속하기](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md#집-밖에서-접속)에 있습니다.

> **주의:** 기본으로는 로그인이 없습니다. `8080` 포트에 닿는 누구나 화면을 보고, 입력을 보내고, 화질을 바꾸고, 다시 페어링을 시작할 수 있습니다. 믿을 수 있는 LAN이나 개인 tailnet에서만 쓰고, 포트를 인터넷에 열지 말고, 다른 사람과 네트워크를 함께 쓴다면 `TOKEN`을 설정하세요.

쓰는 포트: `8080/tcp`(웹 앱, `/ws`, `/whep`), `8189/udp`(WebRTC 미디어), 입력 DataChannel 용으로 OS가 정하는 UDP 포트. 나머지는 모두 루프백에만 있습니다.

## 설치 문제

처음 실행 전에는 `docker compose run --rm nxbt check`, 실행 뒤에는 **설정 → 진단**부터 보세요.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-troubleshooting.ko.svg" alt="설정 → 진단부터 엽니다. 그다음 증상에 맞춰: 화면이 안 나옴, Switch가 컨트롤러를 못 찾음, 패드가 안 잡힘, 입력이 WS, 소리가 조금 어긋남, 실행 중 점검 실패, 각각의 해결법." width="100%">

| 증상 | 할 일 |
|---|---|
| 스택이 돌고 있을 때 `nxbt check` 실패 | 어댑터와 캡처카드는 한 프로세스만 쓸 수 있습니다. 먼저 `docker compose down` |
| 화면이 안 나옴 | 캡처카드를 USB 3 포트에 꽂으세요. `v4l2-ctl --list-devices`, `arecord -l`로 확인해 `VIDEO_DEVICE` / `AUDIO_DEVICE` 설정 |
| 점검에서 VAAPI가 건너뜀으로 나오거나 영상이 끊김 | Intel VAAPI가 없으면 인코더가 NVENC나 CPU(x264)를 씁니다. 지금 쓰는 인코더는 **설정 → 진단**에 나옵니다. NVIDIA 설정과 CPU 인코딩의 한계는 [영상 인코더](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md#영상-인코더) 참고 |
| Switch가 컨트롤러를 못 찾음 | 어댑터를 몇 미터 안에 두세요. **컨트롤러 잡는 방법/순서 변경**을 열고 **설정 → 스위치 연결 → 다시 페어링**(또는 `PAIR=1 docker compose up -d`) 뒤 **L+R** |
| 호스트의 다른 블루투스 기기가 끊김 | 정상입니다. `nxbt`가 어댑터를 독점합니다. 전용 어댑터나 호스트를 쓰세요 |
| 패드가 안 잡힘 | HTTPS로 열고 패드 버튼을 눌러 깨우세요 |
| 통계에 입력이 `UDP`가 아니라 `WS` | 방화벽이 호스트의 임시 UDP 포트를 막고 있습니다. 클라이언트와 호스트 사이 UDP를 허용하세요. 입력은 WebSocket으로도 됩니다 |
| 진단에 "영상 송출 (mediamtx): 알 수 없음" | 진단 화면 이전의 compose 파일입니다. `mediamtx`에 `MTX_API: "yes"`, `MTX_APIADDRESS: 127.0.0.1:9997`을 더하고(또는 최신 compose 파일 사용) `docker compose up -d` |
| 왼쪽 위에 접속 토큰이 필요하다는 문구 | 그 기기에서 `?k=<토큰>`을 붙인 주소를 한 번 여세요 |

더 많은 경우는 [문제 해결](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.ko.md)에 있습니다.
