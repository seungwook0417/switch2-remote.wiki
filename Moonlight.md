**English** · [한국어](Moonlight-ko)

Play from the [Moonlight](https://moonlight-stream.org) app instead of a browser tab. It is optional, and the browser keeps working next to it. You need the server from [Installation](Installation) and about five minutes.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-two-ways.svg" alt="Two ways to play: in a browser, with nothing to install, the touch controller, keyboard or a gamepad, HD rumble and links for friends; or in the Moonlight app, a native app made for a physical gamepad, paired with a PIN. Both reach the same Linux host, which talks to the Switch 2." width="100%">

**Contents:** [Browser or Moonlight?](#browser-or-moonlight) · [1. Turn it on](#1-turn-it-on) · [2. Install the app](#2-install-the-moonlight-app) · [3. Add the server](#3-add-the-server) · [4. Enter the PIN](#4-enter-the-pin) · [5. Connect a gamepad and play](#5-connect-a-gamepad-and-play) · [Seats](#seats) · [Paired devices](#paired-devices) · [Network and safety](#network-and-safety) · [What is different](#what-is-different-from-the-browser) · [If it does not work](#if-it-does-not-work)

## Browser or Moonlight?

- **Browser:** nothing to install. Touch controller, keyboard, HD rumble, and watch and seat links for friends. Start here: [User Guide](User-Guide#play-in-a-browser).
- **Moonlight:** a native app for Windows, macOS, Linux, Android, iOS, Apple TV, and Steam Deck. Pick it when you play with a physical gamepad and prefer an app. In our one test on a LAN, its picture came about 55 ms earlier than the browser's (median of 22 runs, relative comparison on one PC while `wolf` still re-encoded the video).
- **Both** can be on at the same time, and both drive the same Switch 2. Settings, pairing with the Switch, and Wake Switch stay in the browser.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight.svg" alt="Four steps: turn on the compose profile moonlight, add the host in the Moonlight app, which shows a 4-digit PIN, enter the PIN in Settings, Share links · Moonlight, then start the app Switch 2. Below, the path from the Moonlight app through wolf, moonlight-bridge and nxbt to the Switch 2." width="100%">

## 1. Turn it on

On the server, in the folder with `compose.yml`:

1. **Open `.env`** and remove the `#` in front of this line (add the line if your `.env` does not have it):

   ```sh
   COMPOSE_PROFILES=moonlight
   ```

2. **Set `TOKEN` in the same file** if it is not set yet (`openssl rand -hex 16` makes one). Without `TOKEN`, anyone who can open the web app can pair a Moonlight device.
3. **Start:**

   ```sh
   docker compose up -d
   ```

**You should see:** `docker compose ps` lists two more services, `wolf` and `moonlight-bridge`. In the web app, **Settings** has a new row, **Share links · Moonlight**.

**If not:** the row shows only for an admin. With `TOKEN` set, open the page once with `?k=<token>`. If `wolf` keeps restarting, run `sudo modprobe uinput uhid` on the host and check `docker compose logs wolf`.

## 2. Install the Moonlight app

Get it from [moonlight-stream.org](https://moonlight-stream.org) or your app store, on the device you want to play on. That device must be on the same LAN as the server, or on the same Tailscale tailnet.

## 3. Add the server

1. **Open Moonlight.**
2. **You should see** a computer named **Switch 2** within a few seconds when you are on the same LAN.
3. **If not,** add it by hand: press **+** (Add Host) and type the server's LAN address or its Tailscale address.
4. **Select Switch 2.** Moonlight shows a **4-digit PIN** and waits.

## 4. Enter the PIN

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight-pair.svg" alt="Add the server in the Moonlight app, which shows a 4-digit PIN. Type that PIN into the waiting request under Settings, Share links · Moonlight in the web app and press Pair. Then start the app Switch 2." width="100%">

1. **Open the web app** in any browser (`http://<server-ip>:8080`) and press the gear, then **Share links · Moonlight**.
2. **You should see** a waiting request with the address of your device, within a few seconds.
3. **Type the 4 digits** and press **Pair**.
4. **You should see** Moonlight leave the PIN screen, and the device appear under **Paired devices**.

**If not:** the PIN was mistyped, or Moonlight had already stopped waiting (its PIN window was closed, or the app was in the background too long). Select the server in Moonlight again. **If Moonlight shows error 400**, select it once more: the host refuses one attempt after an unfinished one. Then enter the new PIN while Moonlight still shows it.

**Tip:** keep Moonlight's PIN window open until you press **Pair**. A second device for the web app is the easy way. On one phone, switch to the browser, enter the PIN, and switch straight back.

## 5. Connect a gamepad and play

1. **Connect a gamepad** to the device that runs Moonlight (USB or Bluetooth). On a phone you can use Moonlight's own on-screen controls instead.
2. **Start the app Switch 2** in Moonlight.
3. **You should see** the Switch screen. Press a button: the gamepad joins on the first press, and that press already reaches the Switch. If nothing happens, press once more.

**Buttons** follow position, as on a Switch: the bottom button is **B**, the right one **A**. To use the letters printed on an Xbox gamepad instead, open **Settings → Share links · Moonlight → Moonlight button remapping** in the web app and press **Match Xbox letters**. HOME is the gamepad's guide button (PS, Xbox, or HOME), where the app and the system pass it on.

**To stop,** quit the session in Moonlight. On a PC that is `Ctrl+Alt+Shift+Q`.

## Seats

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-multipad.svg" alt="Gamepads get 1P, 2P and 3P in the order they connect. Rumble goes only to the gamepad on that seat. Follow the Turn moves an idle gamepad to its seat that rumbles." width="100%">

Seats follow the Moonlight controller number: controller 1 takes the first free seat, controller 2 the next, up to the number of Bluetooth adapters on the server. A gamepad that reconnects returns to its seat, and only the gamepad on a seat gets that seat's rumble. Seats that browsers hold are skipped while free ones remain.

- **One gamepad, several seats:** hold `−` and press `L` / `R` to reach a seat, then press any button there. The gamepad buzzes the seat number, and it moves to its seats by itself when they rumble. `TURN_FOLLOW=0` in `.env` stops that.
- **No tap to start:** unlike a browser, Moonlight needs no touch on the screen. On an iPad it is also the way to get gamepad rumble (Safari has none). Sideways Joy-Con seats work too. How seats work: [Multiple players](User-Guide#multiple-players).

## Paired devices

**Settings → Share links · Moonlight** lists every paired device. Press **Unpair** next to one and confirm: that device has to pair with a PIN again. A paired device can watch and play until you unpair it.

## Network and safety

- Use Moonlight **on your LAN or over Tailscale only**. Nothing needs to be opened on your router.
- **Do not forward the Moonlight ports** (`47984`, `47989`, `48010/tcp`; `47999`, `48100`, `48200/udp`) on your router.
- `TOKEN` and the watch and seat links do not apply to Moonlight. Access is by pairing, and the pairing screen belongs to the admin, so **set `TOKEN`**.

## What is different from the browser

- **Rumble:** two-motor rumble instead of HD rumble.
- **Touch:** Moonlight's own overlay instead of our on-screen controller. Keyboard and mouse are not sent to the Switch.
- **Access:** PIN pairing per device instead of an address or a link. There is no watch-only mode.
- **Buttons:** remapped in the web app, not in Moonlight: **Settings → Share links · Moonlight → Moonlight button remapping**, per controller number, with **Match Xbox letters** to swap A/B and X/Y in one press. Capture works only if the gamepad shows up as a Nintendo type.
- **Motion:** the gyro of a gamepad such as a DualSense, experimental.
- **Video:** it depends on **Video codec** in the Moonlight app's settings. With **H.264** the server sends its picture as it is, with no second encode: less delay and no extra quality loss, but the resolution and bitrate are fixed by the server (Moonlight's own values are ignored): 1080p60 at 10 Mbps when the server encodes on a GPU, and the quality preset in the web app when it encodes on the CPU, and after packet loss the picture can freeze for up to 2 seconds. With **HEVC** (what the automatic setting usually picks) the server encodes again for Moonlight: Moonlight's resolution and bitrate apply and lost frames recover at once. Pick H.264 on a good network, HEVC on one that drops packets.

## If it does not work

Open the web app first. If it does not show the game either, the Switch is asleep or the encoder is not running: use **Wake Switch** there.

Everything else is in one place in the repository, **[Connect with Moonlight: If it does not work](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md#if-it-does-not-work)**: the server is not found, no pairing request, pairing does not finish or shows error 400, a black screen in Moonlight only, a gamepad that does nothing, and how to start over.
