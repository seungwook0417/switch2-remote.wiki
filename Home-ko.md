<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/hero.ko.svg" alt="독에 꽂힌 Switch 2 의 HDMI 화면이 옆의 리눅스 박스를 거쳐 WebRTC 영상으로 폰에 가고, 폰의 화면 컨트롤러에서 A 를 누르면 블루투스로 Switch 에 닿아 폰 속 게임이 반응하는 모습" width="100%"></p>

[English](Home) · **한국어**

switch2-remote 는 폰·태블릿·PC 브라우저에서 Nintendo Switch 2 를 원격으로 플레이하게 해 줍니다. 독 옆에 늘 켜 둔 작은 리눅스 PC 가 HDMI 화면을 캡처해 WebRTC 로 브라우저에 보내고, Switch 에는 블루투스 컨트롤러로 붙습니다.

Switch 에는 아무것도 설치하지 않습니다. 정식 펌웨어 그대로의 Switch 2 에서 동작합니다. 영상은 HDMI 출력을 캡처카드로 받고, 입력은 평범한 블루투스 컨트롤러로 들어갑니다.

## 특징

- **저지연 영상.** 1080p60 영상과 소리를 Intel VAAPI H.264 와 Opus 로 인코딩해 WebRTC 로 재생합니다. 유선 LAN 인 저희 환경에서 앱이 잰 값은 영상 지연 약 10 ms, 서버까지 입력 지연 약 1 ms 입니다([재는 방법](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.ko.md)).
- **수신기 없는 블루투스 컨트롤러.** 서버가 [NXBT](https://github.com/Brikwerk/nxbt) 로 Pro 컨트롤러나 가로로 쥔 Joy-Con L/R 을 흉내 냅니다. 블루투스 어댑터 하나에 자리 하나, 최대 4명(실험적).
- **실물 패드, 화면 터치 컨트롤러, 키보드.** 입력은 WebRTC DataChannel(UDP)로 가고, 막히면 스스로 WebSocket 으로 넘어갑니다.
- **진동과 모션.** HD 진동을 패드와 폰에 전하고, 흔들기는 모든 입력에 버튼이 있고, 기울이기는 폰 센서를 씁니다.
- **설치 없는 웹 앱.** 전체 화면 PWA, 한국어·영어 화면. 설정은 브라우저에 저장됩니다.
- **나쁜 네트워크를 고려.** 스스로 다시 연결하고, 네트워크가 불안하면 표시를 띄우고, 영상을 받지 않는 컨트롤러 전용 모드가 있습니다. 자동 화질은 패킷 손실이 나면 프리셋을 낮춥니다.
- **페이지에서 Switch 2 깨우기.** 갖고 있는 Switch 2 컨트롤러로 한 번 등록하면 됩니다.
- **친구용 링크.** 접속 토큰을 켜면 보기만 하는 링크나 한 자리만 조작하는 링크를 줄 수 있고, 서버가 그 권한을 지킵니다.
- **진단.** 캡처 장치, 블루투스, Switch 연결, 인코더, 송출, 입력 경로, 지연을 한 화면에서 정상·주의·문제로 보여 줍니다.

> **참고:** 자동 화질, Switch 깨우기, 친구용 링크, 진단, 버튼 재지정, 집 밖 접속용 STUN/TURN 설정은 `main` 에 있고 [변경 내역](https://github.com/seungwook0417/switch2-remote/blob/main/CHANGELOG.md)의 *Unreleased* 에 있습니다. v0.3.0 이미지에는 아직 없습니다. 지금 쓰려면 [소스에서 빌드](Installation-ko#소스에서-빌드)하세요.

## 화면

| 폰에서 플레이 | 진단 |
|---|---|
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/play-phone-landscape.webp" alt="가로로 놓은 폰에 Switch 2 HOME 메뉴가 나오고 그 위에 화면 컨트롤러가 겹쳐 있는 모습" width="420"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/diagnostics.ko.webp" alt="세로 폰의 진단 화면: 캡처 장치부터 버전까지 모든 줄이 정상이고 영상 지연과 입력 지연이 ms 로 나옴" width="200"> |
| **통계 오버레이** | **설정 홈** |
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/stats-overlay.webp" alt="왼쪽 위에 해상도, 프레임, 비트레이트, 지연, 패킷 손실, 입력 왕복 시간이 나오는 통계 오버레이" width="420"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/settings-home.webp" alt="두 칸으로 나뉜 설정 홈: 왼쪽은 빠른 설정, 오른쪽은 현재 값이 보이는 항목 목록" width="420"> |

스크린샷의 화면 글자는 대부분 영어입니다. 한국어 화면도 배치는 같습니다.

## 동작 구조

<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/architecture.ko.svg" alt="영상: Switch 2 HDMI → 캡처카드 → encoder 컨테이너 → mediamtx → WebRTC 로 브라우저. 입력: 브라우저가 UDP DataChannel 이나 WebSocket 으로 nxbt 컨테이너에 보내고, nxbt 가 블루투스 컨트롤러로 Switch 에 전달. 진동은 반대 방향." width="100%"></p>

`compose.yml` 하나가 컨테이너 세 개를 띄웁니다. `encoder` 는 ffmpeg 로 캡처·인코딩, `mediamtx` 는 WebRTC(WHEP)로 영상 송출, `nxbt` 는 웹 앱·입력 중계·블루투스 컨트롤러를 맡습니다. 서비스, NXBT 패치, 파일 구성은 [아키텍처](https://github.com/seungwook0417/switch2-remote/blob/main/docs/architecture.ko.md)에 있습니다.

## 다음으로

- **[설치](Installation-ko):** 준비물, 미리 빌드한 이미지로 설치, 첫 페어링, HTTPS·원격 접속, 설치 문제.
- **[사용 설명서](User-Guide-ko):** 화면과 설정, 컨트롤러, 진동·모션, Switch 깨우기, 친구용 링크, 상황별 구성, 단축키, 자주 묻는 질문.
- 저장소 문서: [설정](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.ko.md)(환경 변수, 볼륨, 포트), [문제 해결](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.ko.md), [지연 재기](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.ko.md), [변경 내역](https://github.com/seungwook0417/switch2-remote/blob/main/CHANGELOG.md).
- 버그를 찾았다면 **설정 → 진단** 의 복사한 글을 [버그 신고](https://github.com/seungwook0417/switch2-remote/issues/new/choose)에 붙여 주세요.

---

MIT 라이선스. 단 `nxbt/hd_rumble.py` 는 GPL-2.0-only 입니다([README](https://github.com/seungwook0417/switch2-remote/blob/main/README.ko.md#라이선스와-감사)). Nintendo Switch, Joy-Con, Pro Controller 는 Nintendo 의 상표입니다. 이 프로젝트는 Nintendo 와 관계가 없고 Nintendo 의 보증이나 후원을 받지 않습니다.
