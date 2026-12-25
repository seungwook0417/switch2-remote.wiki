<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/hero.svg" alt="A Switch 2 in its dock sends HDMI to a small Linux box, which streams WebRTC video to a phone. Pressing A on the phone's on-screen controller goes back over Bluetooth to the Switch, and the game on the phone reacts." width="100%"></p>

**English** · [한국어](Home-ko)

switch2-remote lets you play a Nintendo Switch 2 from a browser on your phone, tablet, or PC, or from the Moonlight app. A small always-on Linux box sits next to the dock. It captures the HDMI picture, streams it to the browser over WebRTC, and connects to the Switch as a Bluetooth controller.

Nothing is installed on the Switch. It runs on a stock Switch 2 with official firmware: video comes from the HDMI output through a capture card, and input arrives as an ordinary Bluetooth controller.

## Why switch2-remote

<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-why.svg" alt="One Switch 2 stays in its dock and several people play it, each on their own device: a phone in a browser, a PC in the Moonlight app, a tablet with a gamepad, and a friend who watches through a link. A Wake Switch button turns the sleeping console on." width="100%"></p>

- **Friends without a Switch play along.** Each person joins from their own phone, tablet, PC, or TV. Send a [seat link or a watch link](User-Guide#links-for-friends). Seats 1–4 need one Bluetooth adapter each (experimental).
- **Wake the sleeping Switch 2 from the page.** Press [Wake Switch](User-Guide#wake-the-switch-2) and play, without walking to the console.
- **The Switch stays in its dock.** Play from another room, or away from home over Tailscale. Nothing to carry or charge.
- **No mods.** A stock Switch 2 on official firmware. Nothing is installed on the console.
- **Just a browser, or the Moonlight app.** The browser needs no install. Moonlight is there when you prefer a native app and a physical gamepad.
- **The controller and screen you already have.** DualSense, Xbox pad, keyboard, or touch, on a phone, tablet, monitor, or TV.
- **Self-hosted.** No cloud account and no relay server of ours.

A Switch is a handheld, but there is only one of it. Docked at home, it can be played from any room, by a friend in another city, on the screen and controller each person already has.

## Two ways to play

<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-two-ways.svg" alt="Two ways to play: in a browser, with nothing to install, the touch controller, keyboard or a gamepad, HD rumble and links for friends; or in the Moonlight app, a native app made for a physical gamepad, paired with a PIN. Both reach the same Linux host, which talks to the Switch 2." width="100%"></p>

- **[Play in a browser](User-Guide#play-in-a-browser):** open the address and press **Start**. Always on.
- **[Play in the Moonlight app](Moonlight):** one line in `.env`, then pair with a PIN. Optional.

Both can be on at the same time.

> **Recommended setup: iPad + DualSense.** Pair the controller with the iPad, open the page in Safari over HTTPS, and press any button.
> Steps, button mapping, and limits: [iPad + DualSense](User-Guide#ipad--dualsense-recommended).

## Features

- **Low-latency video.** 1080p60 with audio, encoded with H.264 (Intel, AMD, or NVIDIA GPU, or the CPU) and Opus and played over WebRTC. On our own wired LAN setup the app measures about 10 ms on the video network-and-decode leg and about 1 ms of input delay to the server; capture, encoding, and the display are left out, and end-to-end (glass-to-glass) delay has not been measured yet ([how these are measured](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.md)).
- **A Bluetooth controller with no receiver.** The server emulates a Pro Controller or a sideways Joy-Con L/R with [NXBT](https://github.com/Brikwerk/nxbt). Up to 4 seats, one Bluetooth adapter per seat (experimental).
- **A physical gamepad, the on-screen touch controller, or the keyboard.** Input goes over a WebRTC DataChannel (UDP) and falls back to a WebSocket by itself.
- **Several gamepads.** Gamepads take 1P, 2P, 3P in the order they connect and keep their seat, only the gamepad on a seat rumbles, and two gamepads can play for 3 or 4 people: each moves to its seat when the turn comes. See [Multiple players](User-Guide#multiple-players).
- **Rumble and motion.** HD Rumble is passed on to gamepads and phones, shake has a button on every input, and tilt control uses the phone's sensors.
- **A web app.** Fullscreen PWA in English and Korean. Nothing to install on the client; settings are kept in the browser.
- **Made for poor networks.** It reconnects by itself, shows a mark when the network is unstable, and has a Controller only mode that receives no video. Auto quality lowers the preset when packets are lost.
- **Wake the Switch 2 from the page**, after a one-time registration with one of your Switch 2 controllers.
- **Links for friends.** With an access token set, give a friend a link that only watches or one that plays a single seat. The server enforces both.
- **Moonlight, if you prefer an app.** One line in `.env` adds a Moonlight host next to the browser; devices pair with a PIN. See [Moonlight](Moonlight).
- **Diagnostics.** One screen shows the capture device, Bluetooth, Switch connection, encoder, stream, input path, and delay, each marked OK, Check, or Fail.


## Screens

| Playing on a phone | Settings |
|---|---|
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/play-phone-landscape.webp" alt="The Switch 2 HOME menu streamed to a phone in landscape, with the on-screen controller over the picture" width="420"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/settings-home.webp" alt="Settings first screen in two columns: quality, auto quality, video off, and reconnect on the left, four groups on the right" width="420"> |
| **Stats overlay** | **Diagnostics** |
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/stats-overlay.webp" alt="Stats overlay at the top left with resolution, frame rate, bitrate, delays, packet loss, and input round-trip time" width="420"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/diagnostics.webp" alt="Diagnostics screen on a phone in portrait: every line marked OK, from capture device to version, with video delay and input delay in milliseconds" width="200"> |

## How it works

<p align="center"><img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/architecture.svg" alt="Video path: Switch 2 HDMI to a capture card, the encoder container, mediamtx, and WebRTC to the browser. Input path: the browser sends input over a UDP DataChannel or WebSocket to the nxbt container, which reaches the Switch as a Bluetooth controller. Rumble goes the other way." width="100%"></p>

One `compose.yml` runs three containers. `encoder` captures and encodes with ffmpeg, `mediamtx` serves the video over WebRTC (WHEP), and `nxbt` serves the web app, bridges input, and acts as the Bluetooth controller. With `COMPOSE_PROFILES=moonlight`, two more start (not in the drawing): `wolf`, the Moonlight host, and `moonlight-bridge`, which passes its gamepads to `nxbt`; that path is drawn on the [Moonlight](Moonlight) page. Services, NXBT patches, and the file layout are in [Architecture](https://github.com/seungwook0417/switch2-remote/blob/main/docs/architecture.md).

## Where to go next

- **[Installation](Installation):** what you need, setting up with the prebuilt images, first pairing, HTTPS and remote access, install problems.
- **[User Guide](User-Guide):** playing in a browser step by step, every screen and setting, controllers, rumble and motion, Wake Switch, links for friends, common setups, shortcuts, FAQ.
- **[Moonlight](Moonlight):** turning it on, adding the server, PIN pairing, gamepads and seats, problems.
- In the repository: [Configuration](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md) (environment variables, volumes, ports), [Troubleshooting](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.md), [Measuring latency](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.md), [Changelog](https://github.com/seungwook0417/switch2-remote/blob/main/CHANGELOG.md).
- Found a bug? Copy the text from **Settings → Diagnostics** into a [bug report](https://github.com/seungwook0417/switch2-remote/issues/new/choose).

---

MIT license, except `nxbt/hd_rumble.py` (GPL-2.0-only), see the [README](https://github.com/seungwook0417/switch2-remote#license-and-credits). Nintendo Switch, Joy-Con, and Pro Controller are trademarks of Nintendo. This project is not affiliated with, endorsed by, or sponsored by Nintendo.
