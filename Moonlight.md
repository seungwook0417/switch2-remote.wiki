**English** · [한국어](Moonlight-ko)

Play from the [Moonlight](https://moonlight-stream.org) app instead of a browser tab. It is optional, and the browser keeps working next to it. You need the server from [Installation](Installation) and about five minutes.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-two-ways.svg" alt="Two ways to play: in a browser, with nothing to install, the touch controller, keyboard or a gamepad, HD rumble and links for friends; or in the Moonlight app, a native app made for a physical gamepad, paired with a PIN. Both reach the same Linux host, which talks to the Switch 2." width="100%">

**Contents:** [Browser or Moonlight?](#browser-or-moonlight) · [1. Turn it on](#1-turn-it-on) · [2. Install the app](#2-install-the-moonlight-app) · [3. Add the server](#3-add-the-server) · [4. Enter the PIN](#4-enter-the-pin) · [5. Connect a gamepad and play](#5-connect-a-gamepad-and-play) · [Seats](#seats) · [Paired devices](#paired-devices) · [Network and safety](#network-and-safety) · [What is different](#what-is-different-from-the-browser) · [If it does not work](#if-it-does-not-work)

## Browser or Moonlight?

- **Browser:** nothing to install. Touch controller, keyboard, HD rumble, and watch and seat links for friends. Start here: [User Guide](User-Guide#play-in-a-browser).
- **Moonlight:** a native app for Windows, macOS, Linux, Android, iOS, Apple TV, and Steam Deck. Pick it when you play with a physical gamepad and prefer an app. In our one test on a LAN, its picture came about 55 ms earlier than the browser's (median of 22 runs, relative only).
- **Both** can be on at the same time, and both drive the same Switch 2. Settings, pairing with the Switch, and Wake Switch stay in the browser.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight.svg" alt="Four steps: turn on the compose profile moonlight, add the host in the Moonlight app, which shows a 4-digit PIN, enter the PIN in Settings, Moonlight Pairing, then start the app Switch 2. Below, the path from the Moonlight app through wolf, moonlight-bridge and nxbt to the Switch 2." width="100%">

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

**You should see:** `docker compose ps` lists two more services, `wolf` and `moonlight-bridge`. In the web app, **Settings** has a new row, **Moonlight Pairing**.

**If not:** the row shows only for an admin. With `TOKEN` set, open the page once with `?k=<token>`. If `wolf` keeps restarting, run `sudo modprobe uinput uhid` on the host and check `docker compose logs wolf`.

## 2. Install the Moonlight app

Get it from [moonlight-stream.org](https://moonlight-stream.org) or your app store, on the device you want to play on. That device must be on the same LAN as the server, or on the same Tailscale tailnet.

## 3. Add the server

1. **Open Moonlight.**
2. **You should see** a computer named **Switch 2** within a few seconds when you are on the same LAN.
3. **If not,** add it by hand: press **+** (Add Host) and type the server's LAN address or its Tailscale address.
4. **Select Switch 2.** Moonlight shows a **4-digit PIN** and waits.

## 4. Enter the PIN

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-moonlight-pair.svg" alt="Add the server in the Moonlight app, which shows a 4-digit PIN. Type that PIN into the waiting request under Settings, Moonlight Pairing in the web app and press Pair. Then start the app Switch 2." width="100%">

1. **Open the web app** in any browser (`http://<server-ip>:8080`) and press the gear, then **Moonlight Pairing**.
2. **You should see** a waiting request with the address of your device, within a few seconds.
3. **Type the 4 digits** and press **Pair**.
4. **You should see** Moonlight leave the PIN screen, and the device appear under **Paired devices**.

**If not:** the PIN was mistyped, or Moonlight had already stopped waiting (its PIN window was closed, or the app was in the background too long). Select the server in Moonlight again. **If Moonlight shows error 400**, select it once more: the host refuses one attempt after an unfinished one. Then enter the new PIN while Moonlight still shows it.

**Tip:** keep Moonlight's PIN window open until you press **Pair**. A second device for the web app is the easy way. On one phone, switch to the browser, enter the PIN, and switch straight back.

## 5. Connect a gamepad and play

1. **Connect a gamepad** to the device that runs Moonlight (USB or Bluetooth). On a phone you can use Moonlight's own on-screen controls instead.
2. **Start the app Switch 2** in Moonlight.
3. **You should see** the Switch screen. Press a button: the gamepad joins on the first press, so the very first short press can be missed. Press again.

**Buttons** follow position, as on a Switch: the bottom button is **B**, the right one **A**. HOME is the gamepad's guide button (PS, Xbox, or HOME), where the app and the system pass it on.

**To stop,** quit the session in Moonlight. On a PC that is `Ctrl+Alt+Shift+Q`.

## Seats

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-multipad.svg" alt="Gamepads get 1P, 2P and 3P in the order they connect. Rumble goes only to the gamepad on that seat. With Follow the Turn on, one idle gamepad moves to the seat that rumbles." width="100%">

> From v0.6.0, which is not released yet. On v0.5.0 each gamepad takes the first free seat in the order it connects, and there is no seat shortcut or `TURN_FOLLOW`.

Seats follow the Moonlight controller number: controller 1 takes the first free seat, controller 2 the next, up to the number of Bluetooth adapters on the server. A gamepad that reconnects returns to its seat, and only the gamepad on a seat gets that seat's rumble. Seats that browsers hold are skipped while free ones remain.

- **One gamepad, every seat:** hold `−` + left stick click and press `L` / `R` to change seat, or put `TURN_FOLLOW=1` in `.env` so an idle gamepad moves to the seat that rumbles.
- **No tap to start:** unlike a browser, Moonlight needs no touch on the screen. On an iPad it is also the way to get gamepad rumble (Safari has none). Sideways Joy-Con seats work too. How seats work: [Multiple players](User-Guide#multiple-players).

## Paired devices

**Settings → Moonlight Pairing** lists every paired device. Press **Unpair** next to one and confirm: that device has to pair with a PIN again. A paired device can watch and play until you unpair it.

## Network and safety

- Use Moonlight **on your LAN or over Tailscale only**. Nothing needs to be opened on your router.
- **Do not forward the Moonlight ports** (`47984`, `47989`, `48010/tcp`; `47999`, `48100`, `48200/udp`) on your router.
- `TOKEN` and the watch and seat links do not apply to Moonlight. Access is by pairing, and the pairing screen belongs to the admin, so **set `TOKEN`**.

## What is different from the browser

- **Rumble:** two-motor rumble instead of HD rumble.
- **Touch:** Moonlight's own overlay instead of our on-screen controller. Keyboard and mouse are not sent to the Switch.
- **Access:** PIN pairing per device instead of an address or a link. There is no watch-only mode.
- **Buttons:** no remapping. Capture works only if the gamepad shows up as a Nintendo type.
- **Motion:** the gyro of a gamepad such as a DualSense, experimental.
- **Video:** resolution, frame rate, and bitrate come from Moonlight's settings. The quality preset in the web app is still the upper limit. H.264 is tested.

## If it does not work

**Moonlight does not find the server.**
Check `docker compose ps` for `wolf`, then add the host by its address. The device and the server must be on the same LAN or tailnet.

**There is no Moonlight Pairing row in Settings.**
The server was started without the profile, or you are not the admin. Check `.env`, run `docker compose up -d`, and open the page with `?k=<token>`.

**No request shows up, or pairing does not finish.**
Select the server in Moonlight again for a new PIN and enter it right away.

**The picture shows but the gamepad does nothing.**
Press a button again. Then check `docker compose logs moonlight-bridge`: it must print `nxbt 연결됨` (connected to nxbt) and, after a button press, a line that starts with `패드 연결` (gamepad attached). `TOKEN`, `HOST`, and `PORT` must be the same for both services, which they are when both read the same `.env`.

**The picture is black or says no video.**
Open the web app first. If it does not show the game either, the Switch is asleep or the encoder is not running: use **Wake Switch** there.

If the web app shows the game and only Moonlight is black, the host's HEVC (H.265) encoder failed. In 0.5.0 its default setting does not work on some Intel GPUs, such as UHD 630. Update: download the compose file of a newer version and run `docker compose up -d`, which corrects the setting at the next start. Until then, open the Moonlight app's settings and set **Video codec** to **H.264**.

**Start over.**
`docker compose down`, then `docker volume rm <project>_wolf` removes the host certificate and every pairing.

More: [Connect with Moonlight](https://github.com/seungwook0417/switch2-remote/blob/main/docs/configuration.md#connect-with-moonlight-optional) and [Troubleshooting](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.md) in the repository.
