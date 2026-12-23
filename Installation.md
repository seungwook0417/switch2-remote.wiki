**English** · [한국어](Installation-ko)

This page covers setting up the server next to the Switch 2 and opening the page from a phone, tablet, or PC. The longer reference is in the repository: [Configuration](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md) and [Troubleshooting](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.md).

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-hardware.svg" alt="The Switch 2 sits in its dock. An HDMI cable goes from the dock to a capture card, the capture card plugs into a USB 3 port on the Linux host, and a Bluetooth adapter on the host stays within a few meters of the Switch. Phones, tablets and PCs reach the host over the LAN or Tailscale." width="100%">

## What you need

### Server side

| | Item | Notes |
|---|---|---|
| Required | Nintendo Switch 2 + dock | Docked (TV) mode, for HDMI output |
| Required | HDMI capture card | UVC device with 1080p60 output, on a **USB 3 port**. Tested: Genki ShadowCast 3 Pro |
| Required | Bluetooth adapter | Built in, or a BlueZ-compatible USB dongle within a few meters of the Switch. Tested: Intel AX201 |
| Required | Linux host with Docker Compose | An always-on **x86-64** or **arm64** machine next to the Switch. arm64 is not tested on real hardware and cannot run the Moonlight profile. Tested: Ubuntu, Intel i7-10700 |
| Recommended | GPU with H.264 encoding | Intel iGPU (tested), AMD, or NVIDIA. The encoder picks it by itself; without a GPU the CPU encodes (x264). See [Video Encoder](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md#video-encoder) |
| Recommended | HTTPS | Needed by browsers for physical gamepads, screen wake lock, and tilt control. See [HTTPS and remote access](#https-and-remote-access) |
| Optional | Bluetooth 5.0 adapter with extended advertising | Only for [Wake Switch](User-Guide#wake-the-switch-2) |
| Optional | More Bluetooth adapters | One per extra player, up to 4 (experimental). The ASUS USB-BT400 is recommended; see [Multiple players](User-Guide#multiple-players) |

Things to know before you pick the host:

- The `nxbt` container runs its own `bluetoothd` and takes the adapter over completely. Other Bluetooth devices on that host disconnect, so use a dedicated host or adapter.
- `nxbt` runs with `network_mode: host` and `privileged: true` so it can reach the Bluetooth HCI socket.
- You do not need a third-party controller adapter, an HDMI dummy plug, or a gaming PC running Sunshine. Moonlight is optional and its host runs in the same stack: see [Moonlight](#moonlight-optional).

### Client side

Any current browser plays the video. What else works depends on the browser and on HTTPS:

| | Plain `http://` on the LAN | HTTPS |
|---|---|---|
| Video and audio | Yes | Yes |
| On-screen controller, keyboard | Yes | Yes |
| Physical gamepad (Gamepad API) | No | Yes |
| Screen stays on (wake lock) | No | Yes |
| Tilt control (`DeviceMotionEvent`) | No | Yes |

| Browser | Gamepad rumble | Without a gamepad |
|---|---|---|
| Android Chrome | Yes | Phone vibration (fixed strength) |
| PC Chrome or Edge, macOS Safari | Yes | — |
| iPad Safari | No (WebKit has no `vibrationActuator`) | Show rumble on screen turns on by itself |

A DualSense on an iPad needs iPadOS 14.5 or later.

## Install with the prebuilt images

Images for x86-64 and arm64 are published to the GitHub Container Registry, so there is nothing to clone or build.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-install-steps.svg" alt="Download compose.yml and .env, set devices in .env if needed, run the environment check, start the stack, pair on the Switch, and open the page on port 8080." width="100%">

1. **Download two files** into an empty folder: the compose file and the settings file.

   ```sh
   mkdir switch2-remote && cd switch2-remote
   curl -fsSL -o compose.yml https://raw.githubusercontent.com/seungwook0417/switch2-remote/v0.8.0/compose.image.yml -o .env https://raw.githubusercontent.com/seungwook0417/switch2-remote/v0.8.0/.env.example
   ```

   **You should see** `compose.yml` and `.env` in the folder (`ls -a`).

2. **Edit `.env` if you need to.** Every line is commented out and explained, so the defaults work as they are. The usual change is the capture card: the defaults are `/dev/video0` for video and `hw:CARD=S3,DEV=0` for audio (a ShadowCast). If yours differ, list them:

   ```sh
   v4l2-ctl --list-devices
   arecord -l
   ```

   then remove the `#` on these lines in `.env` and put your values:

   ```sh
   VIDEO_DEVICE=/dev/video2
   AUDIO_DEVICE=hw:CARD=S3,DEV=0
   ```

   Set `TOKEN` there too when anyone else can reach the server.

3. **Check the environment.** This tests Bluetooth, the capture card, and the GPU (and Tailscale, if present). Run it while the services are stopped, because it needs the same devices.

   ```sh
   docker compose run --rm nxbt check
   ```

   Each line reads `[OK]`, `[FAIL]`, `[WAIT]` (hardware not plugged in yet), or `[SKIP]`, and the last line is `RESULT: PASS` or `RESULT: FAIL`.

4. **Start.**

   ```sh
   docker compose up -d
   ```

5. **Pair** (see the next section).

6. **Open** `http://<server-ip>:8080` in a browser and press **Start**. Add the page to the home screen to launch it fullscreen like an app.

## First pairing

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-pairing.svg" alt="On the Switch 2 open System Settings, Controllers and Accessories, Change Grip/Order. The server joins as a Pro Controller; if it does not appear, press L and R together on the page. Press A on the Switch to close the screen. Later restarts reconnect by themselves." width="100%">

1. On the Switch 2, open **System Settings → Controllers and Accessories → Change Grip/Order**.
2. The first start waits for pairing as a Pro Controller. When it shows up on the Switch, press **A** to close the screen.
3. Later restarts reconnect by themselves, using the Switch address saved in the `bt` volume.

To pair again later, open **Change Grip/Order** on the Switch and use **Settings → Switch connection → Re-pair** in the web app, or run this once:

```sh
PAIR=1 docker compose up -d
```

When it registers, run `docker compose up -d` again without `PAIR`.

Two things to avoid on the Switch while this controller is connected: do not run **Update Controllers** (it stalls at 0%; `docker compose stop nxbt` cancels it), and do not hold `−` or `+` on the **Search for Controllers** screen, which can drop the registration.

## Settings in `.env`

Docker Compose reads `.env` from the same folder. The `.env` you downloaded ([`.env.example`](https://github.com/seungwook0417/switch2-remote/blob/main/.env.example)) lists every value, commented out, with its default and an example. Remove the `#` only on the lines you need.

| Variable | Default | What it does |
|---|---|---|
| `VIDEO_DEVICE` | `/dev/video0` | V4L2 capture device |
| `AUDIO_DEVICE` | `hw:CARD=S3,DEV=0` | ALSA capture device (`arecord -l`) |
| `ENCODER` | `auto` | H.264 encoder: `auto` (VAAPI → NVENC → x264), `vaapi`, `nvenc`, or `x264` |
| `VAAPI_DEVICE` | `/dev/dri/renderD128` | VAAPI render node (Intel, AMD) |
| `CAPTURE_FORMAT` | `auto` | `auto` tries `nv12`, `yuyv422`, then `mjpeg` at 1080p60 and remembers the result; or force one of them |
| `HOST` | `0.0.0.0` | Address the web app listens on. Use `127.0.0.1` when only a local reverse proxy or Tailscale should reach it |
| `PORT` | `8080` | Port for the web app, `/ws`, and `/whep` |
| `TOKEN` | (unset) | Access token. With it set, only devices that opened the page with `?k=<token>` can watch and control |
| `PAIR` | (unset) | `1` ignores the saved Switch address and waits for pairing |
| `SLOTS` | `4` | Maximum number of seats (one per Bluetooth adapter) |
| `ICE_URL` | (unset) | One `stun:`, `turn:`, or `turns:` server for playing away from home. |
| `ICE_USERNAME`, `ICE_PASSWORD` | (unset) | Credentials for a TURN server in `ICE_URL`. |
| `PUBLIC_HOST` | (unset) | Your router's public IP or DNS name when you forward `8189/udp`. |
| `COMPOSE_PROFILES` | (unset) | `moonlight` also starts the Moonlight host. See [Moonlight](Moonlight) |
| `TURN_FOLLOW` | (on) | `0` stops an idle Moonlight gamepad from moving to its seat that rumbles |

The full table, with volumes and ports, is in [Configuration](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md#environment-variables).

To set an access token, pick a hard-to-guess value (for example `openssl rand -hex 16`), put `TOKEN=<token>` in `.env`, and run `docker compose up -d`. Then open `http://<server-ip>:8080/?k=<token>` once on each device. The browser stores the token and removes it from the address bar.

## Build from source

To change the code, or to use features that are newer than the last release, clone the repository and use its `compose.yml`, which builds the images locally:

```sh
git clone https://github.com/seungwook0417/switch2-remote.git
cd switch2-remote
docker compose up -d --build --remove-orphans
```

The `.env` file and the pairing steps are the same.

## Moonlight (optional)

To also play from the Moonlight app, remove the `#` in front of `COMPOSE_PROFILES=moonlight` in `.env`, set `TOKEN`, and run `docker compose up -d`. Then follow **[Moonlight](Moonlight)**: add the server in the app and enter its PIN under **Settings → Share links · Moonlight**. The browser keeps working next to it.

## Update

For the prebuilt images, download only the compose file of the new version and run `docker compose up -d` again:

```sh
curl -fsSL -o compose.yml https://raw.githubusercontent.com/seungwook0417/switch2-remote/<new tag>/compose.image.yml
docker compose up -d
```

The image tag is pinned to the release (for example `0.8.0`), never `latest`. Do not download `.env` again: that would overwrite your settings. The compose file needs Docker Compose 2.23.1 or newer (check with `docker compose version`). For a source checkout, `git pull` and run the build command above again.

The Switch address and the settings are kept in the `bt` and `config` volumes, so an update does not need pairing again. Do not run `docker compose down -v`: it deletes those volumes.

## HTTPS and remote access

Over plain `http://` on your LAN, video, the on-screen controller, and the keyboard work. Gamepads, screen wake lock, and tilt control need HTTPS.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-remote-access.svg" alt="Plain http on the LAN gives video, the on-screen controller and the keyboard. Tailscale serve or a reverse proxy adds HTTPS, which browsers need for gamepads, screen wake lock and tilt control." width="100%">

**Tailscale (recommended).** Install [Tailscale](https://tailscale.com) on the host and on each device, then run on the host:

```sh
sudo tailscale serve --bg http://127.0.0.1:8080
```

Open `https://<host>.<tailnet>.ts.net` from any device in your tailnet. The certificate is automatic. If Tailscale is the only way in, set `HOST=127.0.0.1` so port `8080` stays off the LAN.

**Reverse proxy** (Caddy, nginx, …). Proxy HTTPS, including WebSocket upgrades on `/ws`, to `http://127.0.0.1:8080`. Pass the original `Host` header through (nginx: `proxy_set_header Host $host;`) or add `X-Forwarded-Host`: the server refuses `/ws`, `/whep`, and `/ice` when `Origin` and `Host` differ. Keep `8189/udp` (video) and host UDP (input) reachable. If the proxy is reachable from outside your LAN, require authentication there.

**Away from home without Tailscale.** Forward `8189/udp` to the host and set `PUBLIC_HOST`, optionally with a STUN server in `ICE_URL` so input can use UDP too. Behind carrier-grade NAT or strict firewalls, use a TURN relay in `ICE_URL`. Steps and a coturn example are in [Access from outside your home](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md#access-from-outside-your-home).

> **Warning:** There is no login by default. Anyone who can reach port `8080` can watch the screen, send input, change quality, and start re-pairing. Keep it on a trusted LAN or a private tailnet, do not expose the port to the internet, and set `TOKEN` if others share the network.

Ports used: `8080/tcp` (web app, `/ws`, `/whep`), `8189/udp` (WebRTC media), and OS-assigned UDP ports for the input DataChannel. Everything else stays on loopback.

## Install problems

Start with `docker compose run --rm nxbt check` before the first start, and **Settings → Diagnostics** once it runs.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-troubleshooting.svg" alt="Start with Settings, Diagnostics. Then match the symptom: no picture, the Switch does not see the controller, gamepad not detected, input says WS, audio slightly off, or the check fails while running, each with its fix." width="100%">

| Symptom | What to do |
|---|---|
| `nxbt check` fails while the stack is running | The adapter and the capture card can only be used by one process. Run `docker compose down` first |
| No picture | Plug the capture card into a USB 3 port. Check `v4l2-ctl --list-devices` and `arecord -l` and set `VIDEO_DEVICE` / `AUDIO_DEVICE` |
| Check says VAAPI is skipped, or the video stutters | Without Intel VAAPI the encoder uses NVENC or the CPU (x264). **Settings → Diagnostics** shows the encoder in use. For NVIDIA setup and CPU limits see [Video Encoder](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md#video-encoder) |
| The Switch does not see the controller | Keep the adapter within a few meters. Open **Change Grip/Order**, then **Settings → Switch connection → Re-pair** (or `PAIR=1 docker compose up -d`), and press **L+R** |
| Other Bluetooth devices on the host disconnect | Expected: `nxbt` takes the adapter over. Use a dedicated adapter or host |
| Gamepad not detected | Open the page over HTTPS and press a button on the gamepad to wake it |
| Stats show input `WS` instead of `UDP` | A firewall blocks UDP to the host's ephemeral ports. Allow UDP between client and host. Input still works over the WebSocket |
| Diagnostics shows "Video stream: Unknown" | Your compose file predates the Diagnostics screen. Add `MTX_API: "yes"` and `MTX_APIADDRESS: 127.0.0.1:9997` to `mediamtx` (or use the current compose file) and run `docker compose up -d` |
| `Access token required` at the top left | Open the address once with `?k=<token>` on that device |

More cases are in [Troubleshooting](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.md).
