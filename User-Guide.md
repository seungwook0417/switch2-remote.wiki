**English** · [한국어](User-Guide-ko)

How to play once the server runs ([Installation](Installation)): in a browser, or in the [Moonlight](Moonlight) app. The screenshots show the English UI; Korean is the same layout.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-play-screen.svg" alt="Map of the play screen: status line at the top left, controller, fullscreen and settings buttons at the top right, the seat bar at the top center when there are two or more adapters, and the on-screen controller over the picture." width="100%">

**Contents:** **[Play in a browser, step by step](#play-in-a-browser)** · **[Play with Moonlight](#play-with-moonlight)** · [Start](#start-playing) · [Play screen](#the-play-screen) · [On-screen controller](#on-screen-controller) · [Gamepads](#gamepads) · [Keyboard](#keyboard) · [Button remapping](#button-remapping) · [Rumble](#rumble) · [Motion](#motion) · [Settings](#settings) · [Quality](#video-quality-and-auto-quality) · [Latency](#lower-latency) · [Diagnostics](#diagnostics-and-delay-numbers) · [Controller only](#controller-only-mode) · [Wake Switch](#wake-the-switch-2) · [Links for friends](#links-for-friends) · [Controller types](#controller-types) · [Multiple players](#multiple-players) · [Setups](#common-setups) · [Shortcuts](#shortcuts-and-options) · [FAQ](#faq)

## Play in a browser

New here? Follow these seven steps once. Each one says what to press, what you should see, and what to do if you do not. The sections after them explain every screen in detail.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-two-ways.svg" alt="Two ways to play: in a browser, with nothing to install, the touch controller, keyboard or a gamepad, HD rumble and links for friends; or in the Moonlight app, a native app made for a physical gamepad, paired with a PIN. Both reach the same Linux host, which talks to the Switch 2." width="100%">

### 1. Open the page

- **Press:** open `http://<server-ip>:8080` (or your HTTPS address) in a browser, then **Start**. In Chrome and Edge, any gamepad button starts it too.
- **You see:** the Switch screen, and a status line at the top left that reads `Switch: Connected`, `Video: Live`.
- **If not:** `Access token required` means the server has a token: open `http://<server-ip>:8080/?k=<token>` once. A **Wake Switch** button means the console sleeps: go to [step 5](#5-wake-the-switch). For anything else open the gear, then **Diagnostics**; each failing line says what to fix.

### 2. Go fullscreen

- **Press:** on a phone or tablet, **Start** already goes fullscreen. On a PC, press the fullscreen button at the top right, or `Shift+F`.
- **You see:** the picture fills the screen. After 3 seconds the buttons hide; a tap or a mouse move brings them back.
- **If not:** on an iPhone, add the page to the Home Screen (Share → Add to Home Screen) and open it from there. That also gives you an app icon on every device.

### 3. Choose how you control

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-touch-controller.svg" alt="Slide a finger across the D-pad for eight directions, drag a stick, press several buttons at once, and hold Shake. Size and opacity are under Settings, Controls, On-screen controller." width="100%">

- **Touch:** the on-screen controller is there by itself on a phone or tablet. Tap **A**.
- **Gamepad:** connect it to your device and press any button. The on-screen controller hides.
- **Keyboard:** `W` `A` `S` `D` moves, `Enter` is A, `Backspace` is B, `Home` is HOME. All keys: [Keyboard](#keyboard).
- **You see:** the cursor on the Switch moves. The status line shows `Input: UDP` (or `WS`).
- **If not:** a gamepad needs the **HTTPS** address ([HTTPS and remote access](Installation#https-and-remote-access)); press a button to wake it. If nothing reaches the Switch, the status line says why: **No answer (asleep or off)**, **Refused (pairing problem)**, or **Not accepted (player count or controller type)**.

### 4. Take a seat

Only when the server has two or more Bluetooth adapters. With one adapter everyone plays seat 1 and you can skip this.

- **Press:** the first visit asks for a seat: pick one. Later, use the **1P–4P** bar at the top center, or `[` and `]`.
- **Gamepads:** they get 1P · 2P · 3P by themselves in the order they connect, and the seat prompt closes once a gamepad has its seat.
- **You see:** your seat is highlighted, and seats used by other devices are marked.
- **If not:** no seat bar means one adapter. More in [Multiple players](#multiple-players).

### 5. Wake the Switch

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-wake.svg" alt="Register once: put the Switch 2 to sleep, press Register Switch Wake in Settings, Switch connection, and within 30 seconds press HOME on a Switch 2 controller registered on that console. Then the Wake Switch button turns the console on and the controller reconnects, usually within 10 seconds." width="100%">

- **Press:** **Wake Switch** in the middle of the screen. It shows when the Switch gives no answer (asleep), not when the connection is refused or not accepted.
- **You see:** the console turns on, the button disappears, and the picture comes back, usually within 10 seconds.
- **If not:** waking needs a one-time registration with one of your own Switch 2 controllers: [Wake the Switch 2](#wake-the-switch-2). If it is registered, press the button once more.

### 6. Change the quality

- **Press:** the gear, then **Quality**, and pick one.
- **You see:** the picture changes to the new quality after about a second, without a pause. (When the server encodes on the CPU, it pauses for 1 to 3 seconds instead.)
- **If it stutters:** leave **Auto quality** on, and try **Video & sound → Receive buffer → 40 ms**. More in [Video quality](#video-quality-and-auto-quality).

### 7. Invite a friend

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-why.svg" alt="One Switch 2 stays in its dock and several people play it, each on their own device: a phone in a browser, a PC in the Moonlight app, a tablet with a gamepad, and a friend who watches through a link. A Wake Switch button turns the sleeping console on." width="100%">

- **Press:** the gear, **Share links · Moonlight**, pick **Watch** or **Play 1P**–**Play 4P**, then **Create** and **Copy**. Send the link.
- **You see:** the link in the list. Your friend opens it in their own browser and needs no Switch.
- **If not:** no **Share links · Moonlight** row means the server has no `TOKEN`, or you did not open the page with it. More in [Links for friends](#links-for-friends).

## Play with Moonlight

Prefer an app and a physical gamepad? The [Moonlight](https://moonlight-stream.org) apps connect to the same server, next to the browser.

1. On the server, uncomment `COMPOSE_PROFILES=moonlight` in `.env` and run `docker compose up -d`.
2. In Moonlight, pick the computer **Switch 2**. It shows a 4-digit PIN.
3. In the web app, open **Settings → Share links · Moonlight**, type the PIN, and press **Pair**.
4. Start the app **Switch 2** in Moonlight and press a button on the gamepad.

Every step, with what you should see and what to do if you do not: **[Moonlight](Moonlight)**.

## Start playing

1. Open the server address (`http://<server-ip>:8080`, or your HTTPS address) and press **Start** (in Chrome and Edge, any gamepad button works too). Phones and tablets go fullscreen on Start; a PC opens in a window.
2. Add the page to the home screen (Safari: Share → Add to Home Screen, Chrome: Install app). It then opens fullscreen like an app.
3. If the server has an access token, open the address once with `?k=<token>` on each device. The browser keeps the token, so the plain address and the home screen icon work afterwards.

## The play screen

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/play-phone-landscape.webp" alt="Phone in landscape: the game picture with the on-screen controller over it, the status line at the top left, and three buttons at the top right" width="640">

- **Top right:** show or hide the on-screen controller, fullscreen, and settings (gear).
- **Status line (top left):** Switch connection, video, input path (`UDP` or `WS`), and the active pad.
- On landscape phones, tablets, and PC windows, the buttons, status line, and seat bar hide after 3 seconds of play. A tap, click, mouse move, or state change brings them back; the first tap only reveals them.
- In portrait and on near-square screens (4:3 or narrower, such as an unfolded Galaxy Fold), the video sits at the top and the controls go below it, so nothing covers the picture.
- A small **Unstable network** mark shows at the top left when video packet loss reaches 2%, or video or input round-trip time reaches 150 ms (checked every 5 seconds).
- If frames stop for more than 3 seconds while video data still arrives, the player reconnects the video by itself. After a short network outage the same connection goes on.

| Phone, portrait | Foldable, unfolded |
|---|---|
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/play-phone-portrait.webp" alt="Phone in portrait: video at the top, status line and buttons below it, and the on-screen controller underneath" width="200"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/play-fold-open.webp" alt="Unfolded foldable: video on the upper half, the on-screen controller below it" width="320"> |

## On-screen controller

It appears by itself on touch devices when no gamepad is connected and hides when one connects. The top-right controller button shows or hides it by hand (connecting a gamepad switches back to automatic).

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-touch-controller.svg" alt="Slide a finger across the D-pad for eight directions, drag a stick, press several buttons at once, and hold Shake. Size and opacity are under Settings, Controls, On-screen controller." width="100%">

- Multi-touch buttons, an 8-way D-pad you can slide across, two analog sticks, and a **Shake** button (a vibrating-phone icon) at the top center. Input is sent the moment you touch.
- **Settings → Controls → On-screen controller** sets the size (70–140%, default 100%) and opacity (20–100%, default 60%). The slider screen keeps the pad visible while you adjust it.
- **Edit Button Layout** on the same screen: drag a button, a stick, or the D-pad to move it, tap one to hide it or show it again, then press **Finish Editing** (or `Esc`). **Reset to Default** puts everything back. The layout is saved on this device, separately for landscape and portrait, and the on-screen controller and the keyboard send no input while you edit (a gamepad still does). With a keyboard: `Tab`, arrow keys, `Enter`.

## Gamepads

Gamepads need HTTPS. Press any button and the pad is picked up; the on-screen controller hides.

- Face buttons follow **position** by default: bottom = `B`, right = `A`, left = `Y`, top = `X`, like on a Switch. **Settings → Controls → Swap A/B layout** makes them follow the labels instead.
- **HOME** is `−` + `+` together (Create + Options on a DualSense, View + Menu on an Xbox pad), because Android and iPadOS keep the PS button for themselves.
- **Shake:** hold `−` + `R3`, or hold the DualSense touchpad click where the browser exposes it.
- **Stick deadzone:** **Settings → Controls → Stick deadzone**, 0–25% (default 8%).
- The pad is read 250 times a second.

## Keyboard

The keyboard works over plain HTTP too. It is ignored while a dialog or text field has focus, or while `Ctrl`, `Alt`, or `Meta` is held. Default keys:

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-keyboard.svg" alt="W A S D is the left stick, the arrow keys the right stick, T F G H the D-pad, L or Enter is A, K or Backspace is B, I is X, J is Y, Q and E are L and R, 1 and 3 are ZL and ZR, minus and equals are − and +, Home and End are HOME and Capture, C and V click the sticks, M shakes, and the brackets switch seats." width="100%">

| Switch | Key | Switch | Key |
|---|---|---|---|
| Left stick | `W` `A` `S` `D` | Right stick | `↑` `←` `↓` `→` |
| D-pad | `T` `F` `G` `H` | A / B | `Enter` or `L` / `Backspace` or `K` |
| X / Y | `I` / `J` | L / R | `Q` / `E` |
| ZL / ZR | `1` / `3` | Stick clicks | `C` / `V` |
| `+` / `−` | `=` / `-` | HOME / Capture | `Home` / `End` |
| Shake | `M` (hold) | Seat prev / next | `[` / `]` |

`Shift+F` or `Alt+Enter` toggles fullscreen. **Settings → Controls → Keyboard** turns keyboard input off and shows these keys as a drawing of the keyboard (it follows your remapping).

## Button remapping

**Settings → Controls → Button remapping** chooses which key and which gamepad button sends each Switch button.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/button-remap.webp" alt="Button remapping screen: a grid of Switch buttons with their current keys; the X row is highlighted and the hint asks to press a keyboard key or gamepad button" width="640">

1. Tap the row of a Switch button. It stays highlighted while it waits.
2. Press the key or gamepad button you want. A standard gamepad shows its own button names (`×` `○` `L1` on a DualSense, `A` `B` `LB` on Xbox).
3. `Esc`, `Tab`, or tapping the row again cancels.

- If the key or button already belongs to another Switch button, the two trade places, so no button is left without an input.
- Saved in this browser only: one table for the keyboard, and one per kind of gamepad, so a DualSense and an Xbox pad can differ. **Reset all to defaults** clears them all.
- Stick keys, shake, seat switching, `Esc`, `Tab`, modifier keys, and the DualSense touchpad click cannot be assigned. Sticks, the on-screen controller, motion, and rumble are not affected. Swap A/B layout still applies on top.
- While a row waits, gamepad input is not sent to the Switch.

## Rumble

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-rumble-motion.svg" alt="Rumble goes from the Switch through the server to the gamepad, or to phone vibration, or to a blue edge flash on iPad. Shake is a button on every input; tilt control sends the phone's sensors as controller motion over HTTPS." width="100%">

| Client | Gamepad | Without a gamepad |
|---|---|---|
| Android Chrome | Rumbles | Phone vibration, fixed strength (strong 100 ms, medium 20 ms, weak ignored) |
| PC Chrome or Edge, macOS Safari | Rumbles | — |
| iPad Safari | No rumble (WebKit has no `vibrationActuator`) | Show rumble on screen |

**Show rumble on screen** (**Settings → Video & sound**) flashes a blue edge around the screen, scaled by rumble strength. It turns on by itself where there is no hardware rumble.

The server decodes the Switch's HD Rumble and maps the low band to the strong motor and the high band to the weak motor. Browsers cannot set the vibration frequency, so Joy-Con HD Rumble textures are only approximated.

## Motion

- **Shake** (a 6 Hz shake while held): `−` + `R3` or the DualSense touchpad click on a gamepad, the **Shake** button (vibrating-phone icon) on the on-screen controller, or `M` on the keyboard.
- **Tilt control:** **Settings → Controls → Motion → Tilt device to control** (HTTPS, default off) sends the phone's or tablet's accelerometer and gyroscope as Pro Controller motion. **Calibrate zero** sets your current angle as level. On Android the screen locks to landscape while it is on; on iOS, turn on Orientation Lock in Control Center.
- **Gamepad gyro:** in Chrome or Edge on a PC or Mac, **Settings → Controls → Motion → Connect gamepad gyro** reads the gyro of a DualSense, DualShock 4 or Switch Pro Controller and sends it to that gamepad's seat. Put the gamepad down for a second to set its zero point. iPad and iPhone browsers, Firefox and Chrome on Android cannot do this: on an iPad, connect with [Moonlight](Moonlight) to use the DualSense gyro.
- Axis directions and sensitivity are still being tuned on real hardware; gamepad gyro is not yet checked with real controllers.

## Settings

The gear button opens settings. The first screen holds what you change most, four groups, diagnostics, and the language. A group's row shows what needs attention (for example `3P offline` or `PIN waiting`). Back (`Esc`, Android back, or a tap outside) goes up one level at a time. Wide screens use two columns.

| Settings first screen | Seats & Switch connection |
|---|---|
| <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/settings-home.webp" alt="Settings first screen in two columns: quality, auto quality, video off, and reconnect on the left, four groups on the right" width="420"> | <img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/settings-section.webp" alt="Seats & Switch connection screen: gamepads on this device and Assign seats on the left, four seats with state and Reconnect button on the right" width="420"> |

| Screen | What is there |
|---|---|
| First screen | Quality, Auto quality, Controller only (video off), Reconnect (only while a seat is lost), Language (Korean/English) |
| Seats & Switch connection | With 2+ adapters: gamepads on this device (current seat in bold; press a button to highlight its row), **Assign seats** (asks from 1P, saves together; running again starts over), Follow the Turn (turns on by itself when gamepads share seats). One line per seat with **Reconnect** or **Cancel** (while pairing). Controller type and re-pair (folded; not folded with one adapter, where the screen is called **Switch connection**), Register Switch Wake |
| Controls | On-screen controller (size, opacity, Edit Button Layout), Button remapping (one row per Switch button), Motion (tilt control, gamepad gyro, calibrate zero, how-to), Keyboard (on/off and drawing), Swap A/B layout, Stick deadzone |
| Video & sound | Receive buffer, Low-latency encoding, Keep sound and video in sync (default off), Fullscreen on start, Show rumble on screen, Sharpen (off by default, with strength slider; up to one screen refresh later), Stats overlay |
| Share links · Moonlight | Only for the admin when `TOKEN` or the `moonlight` profile is on: Watch and **Play 1P**–**Play 4P** links; Moonlight PIN pairing, paired devices, unpair, and **Moonlight button remapping**. See [Moonlight](Moonlight) |
| Diagnostics | Status of every part, Copy Diagnostics, Download Log Bundle |

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/settings-fold-open.webp" alt="Settings first screen in two columns on an unfolded foldable" width="320">

Quality, low-latency encoding, the auto quality switch, controller type, and pairing are kept on the server and apply to every device. The rest is saved per browser. Every setting with its default is listed in [Usage](https://github.com/seungwook0417/switch2-remote/blob/main/docs/usage.md#settings-panel).

While a seat is lost, pressing a button on that seat, opening the page, or pressing **Reconnect** on the first screen reconnects right away instead of waiting for the automatic retry (45 seconds after a drop, doubling up to 5 minutes; **Reconnect** on the first screen reconnects every lost seat, including refused ones). On the seats screen, each seat line has **Reconnect** when lost, or **Cancel** while waiting to pair (restores the previous Switch address, undoing an accidental Re-pair).

## Video quality and auto quality

**Quality** (first screen): `1080p 60fps · 10Mbps` (default), `1080p 60fps · 6Mbps`, `720p 60fps · 5Mbps`, `720p 30fps · 2.5Mbps`, or `540p 30fps · 1.2Mbps` (for very slow networks). With a GPU encoder a change does not pause the video (a picture that is already frozen opens again at the new quality); when the server encodes on the CPU (x264), the encoder restarts and the video pauses for 1–3 seconds.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-auto-quality.svg" alt="When packet loss of 2% or more or a round-trip time of 150 ms or more lasts 15 seconds, auto quality lowers the preset one step. After 60 stable seconds it raises one step, never above the preset you picked. With a GPU encoder each device moves on its own." width="100%">

**Auto quality** (default on; the switch is server-wide): when video packet loss of 2% or more, or a video round-trip time of 150 ms or more, lasts 15 seconds, it lowers the preset one step and shows a short notice on the device that changed. Loss is measured over the last 10 seconds and includes packets that were lost and sent again; a long round-trip time without loss lowers one step at most. After 60 seconds without them it raises one step, never above the preset you picked. With a GPU encoder each device has its own step, so only the one with the bad connection goes down, including devices on a watch link. With x264 or `LADDER=off` one preset serves everyone, so the worst connection decides; watch links, Controller only mode, and devices in the background are not counted. What we measured on ten emulated connections: [Network conditions we tested](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.md#network-conditions-we-tested).

## Lower latency

**Settings → Video & sound:**

- **Receive buffer:** `Auto` (20 ms on Wi-Fi, 40 ms on cellular), `20 ms` for the lowest delay, or `40 ms` for smoother video on a poor network.
- **Low-latency encoding** (default on): constant bitrate with a small buffer, on every encoder. It falls back by itself if the encoder rejects it.
- **Keep sound and video in sync** (default off): when off, plays the sound separately so the browser does not hold video back for lip sync. Sound can drift slightly; turn it on if that bothers you.

**Stats overlay** (**Settings → Video & sound**) shows live numbers every second: resolution, FPS, bitrate, decoder, RTT, jitter, buffer delay, packet loss, decode and display delay, freezes, dropped frames, NACK and PLI, buffer target and network type, input path and RTT, and A/V sync.

The last two lines show where the delay comes from: the p50 (usual value) and p95 (spikes) of the last 60 seconds for each segment. A `—` means the browser does not report that value. Capture and encoding on the server are not included.

| Segment | When it is high, look at |
|---|---|
| RTT, Input RTT | The network between your device and the server (Wi-Fi signal, cellular, VPN, relay) |
| Jitter, Buffer | Uneven Wi-Fi or a busy network: use 5 GHz or a cable, or set **Receive buffer** to `40 ms` |
| Decode, Dropped | Your device: pick a lower quality preset |

Details: [Measuring latency](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.md#where-the-delay-comes-from-p50-and-p95-per-segment).

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/stats-overlay.webp" alt="Stats overlay at the top left with five lines of live numbers over the game picture" width="640">

## Diagnostics and delay numbers

**Settings → Diagnostics** shows the state of the running services on one screen without stopping anything: capture device (name, format, actual fps), Bluetooth adapter, Switch connection per seat, encoder, video stream and viewers, input path, access method, auto quality (devices on each preset), ICE server type, and version. Each line is **OK**, **Check**, or **Fail**; lines that are not OK show a one-line fix and a link to Troubleshooting. It refreshes every 2 seconds.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-latency.svg" alt="Video delay in Diagnostics is receive buffer plus decode plus half the network round trip. Input delay is half the round trip to the server. Capture and encoding, the display, and Bluetooth to the Switch (about 8 to 16 ms) are not included." width="100%">

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/diagnostics.webp" alt="Diagnostics screen on a phone: twelve lines marked OK, including video delay 12 ms (buffer 10 + decode 1 + network 1) and input delay 1 ms, with a Copy Diagnostics button" width="300">

Two lines show delay in milliseconds:

- **Video delay** = receive buffer + decode time + half the video round-trip time.
- **Input delay (to server)** = half the round-trip time of a ping over the input path.

They leave out capture and encoding on the server, the display's own delay, and Bluetooth to the Switch (about 8–16 ms), so treat them as a lower bound and a way to compare networks and settings. To measure the whole path with a phone's slow-motion camera, see [Measuring latency](https://github.com/seungwook0417/switch2-remote/blob/main/docs/latency.md).

**Copy Diagnostics** copies the list as text for a bug report. It contains no addresses, IPs, or tokens. Over plain `http://`, where the browser blocks the clipboard, the text is shown for copying by hand.

**Download Log Bundle** saves one zip file for a bug report: the diagnostics as JSON, the `nxbt` server's recent log (up to 2000 lines), and the encoder, mediamtx, and Moonlight state that `nxbt` can see. Tokens, TURN address and credentials, MAC addresses, the address you opened the page with, and public IPs are hidden. Admin only. Logs of the other containers are not in it: run `docker compose logs --tail 200 encoder` (or `mediamtx`, `moonlight-bridge`, `wolf`) on the host.

## Controller only mode

**Controller only (video off)** on the first screen receives no video or audio. Use the device as a pad while you watch on a TV or a PC; it saves battery and data. Saved per browser.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/controller-only.webp" alt="Controller only mode: no video, only the on-screen controller and the status line reading Video: Off" width="640">

## Wake the Switch 2

When the Switch 2 sleeps (no answer), a **Wake Switch** button shows in the middle of the screen. Press it: the server turns the console on and reconnects the controller. When the Switch answers and refuses the connection, or the game does not accept the seat, **Wake Switch** is not shown.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-wake.svg" alt="Register once: put the Switch 2 to sleep, press Register Switch Wake in Settings, Switch connection, and within 30 seconds press HOME on a Switch 2 controller registered on that console. Then the Wake Switch button turns the console on and the controller reconnects, usually within 10 seconds." width="100%">

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/wake-button.webp" alt="Play screen with no picture and a white Wake Switch button in the middle; the status line reads No answer (asleep or off)" width="640">

A Switch 2 wakes on a Bluetooth LE signal from a controller registered on it. The emulated controller cannot send that signal, so the server records the signal of one of your own Switch 2 controllers once and repeats it when you press the button.

You need a Switch 2 controller registered on that console (Joy-Con 2 or Switch 2 Pro Controller) and a server Bluetooth adapter with extended advertising (Bluetooth 5.0 or later). The first Nintendo Switch does not wake this way.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wake-help.webp" alt="In-page help for Register Switch Wake: what you need, a drawing of the three steps, and what to do when it does not work" width="260" align="right">

**Register once:**

1. Put the Switch 2 to sleep.
2. Open **Settings → Switch connection** and press **Register Switch Wake**. The **!** next to it shows these steps with a drawing.
3. Within 30 seconds, press the HOME Button on that controller. The console turns on and the row changes from **Not registered** to **Registered**.

The signal is saved in the `bt` volume, so it survives restarts and works from every device.

**Limits:** if the registered controller is on and connected at the same moment, the two can conflict, so wake the console while it is idle. The status line tells apart three reasons a seat cannot connect: **No answer (asleep or off)** shows **Wake Switch** (because sleep, power off, and out of range all give no answer; waking only works from sleep), **Refused (pairing problem)** hides **Wake Switch** and asks the admin to re-pair, and **Not accepted (player count or controller type)** hides **Wake Switch** because the game does not take that seat or controller type. After a wake the controller usually connects within 10 seconds. The controller's address never appears on the page, in logs, or in Diagnostics.

<br clear="right">

## Links for friends

Only when the server has `TOKEN` set and you opened the page with it (you are the admin). **Settings → Share links · Moonlight** creates links with a narrower role:

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-share-links.svg" alt="With TOKEN set, the admin creates a Watch link or a Play 2P link under Settings, Share links · Moonlight. The server checks the role on every request: a watcher gets video and sound only, a seat player controls one seat, and neither can change settings. Deleting a link disconnects everyone on it." width="100%">

| Link | Can | Cannot |
|---|---|---|
| **Watch** | See and hear the game | Send input, take a seat, change settings |
| **Play 1P** to **Play 4P** | See and hear, play on that seat | Play on other seats, the HOME and Capture Buttons, change settings |

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/share-links.webp" alt="Share links · Moonlight screen with Watch, Play 2P, and Play 3P links on the left and Moonlight paired devices on the right" width="640">

- Pick the type, create the link, and copy it. Each link has its own random token; the list shows only its last 4 characters.
- The server checks the role on every request: input, quality, pairing, reconnect, wake, and Diagnostics are refused for link users.
- **Expires:** pick 1 hour, 24 hours, 7 days, or Never (the default) when you create a link. The list shows the time left. At that time the server deletes the link and disconnects everyone using it. The server's clock decides.
- **Delete** disconnects everyone using that link. Links survive restarts; up to 32.
- Do not open a friend's link in your own admin browser: it replaces your stored admin token.
- A watcher's poor connection never lowers the quality for the players.

## Controller types

**Settings → Switch connection → Controller type** (or **Seats & Switch connection → Controller type · re-pair** with 2+ adapters): Pro Controller, Joy-Con L (sideways), or Joy-Con R (sideways). Sideways Joy-Con suits games that give each player one sideways Joy-Con. In these games, set every seat you use to **Joy-Con R**, because mixing L and R joins them into one player after a restart.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-controller-types.svg" alt="Pro Controller, or one sideways Joy-Con L or R. Sideways, L and ZL send SL, R and ZR send SR, and the server turns stick and buttons so input stays screen-relative. Register with L plus R, sent as SL plus SR." width="100%">

Changing the type restarts that seat waiting for registration: open **Change Grip/Order** (or the game's controller screen) on the Switch and press **L+R** (sent as **SL+SR** for Joy-Con). Your input stays screen-relative; the server rotates sticks and face buttons for the sideways Joy-Con and ignores buttons it does not have. While a controller screen shows **SL + SR** for a sideways Joy-Con seat, finish registering with **L1 + R1** or close that screen before changing the type, pressing **Reconnect**, or restarting the server (losing that connection there has stopped the Switch at error `2236-4099`).

## Multiple players

*Experimental; tested on a Switch 2 with 4 adapters (1 built-in + 3 ASUS USB-BT400).* Each Bluetooth adapter is one controller, so the number of seats equals the number of adapters (up to 4). Plug in more USB dongles and restart `nxbt` (return to the Switch HOME menu first); each new seat waits for pairing. With **Change Grip/Order** open, a seat usually registers within 20 seconds (if it has not registered after a minute, press **Re-pair** once more to restart that seat's adapter).

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-seats.svg" alt="Each Bluetooth adapter on the server is one controller on the Switch, up to four seats. Each device or gamepad can drive a different seat; one device can switch seats with the 1P to 4P bar or a shortcut." width="100%">

- Seats reconnect one at a time from 1P (registered seats waiting their turn say **Connecting**). If the Switch gave a seat another player number, the seat button shows **Game 4P** and Settings shows **Player 4 on the Switch**; open **Controllers → Change Grip/Order** on the Switch and press **L1 + R1** from 1P to match them.
- Press any button on a lost seat to call the Switch right away (at most once every 10 seconds, sticks excluded; works from a gamepad, the keyboard, the on-screen controller, and Moonlight).

**Several gamepads**

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-multipad.svg" alt="Gamepads get 1P, 2P and 3P in the order they connect. Rumble goes only to the gamepad on that seat. Follow the Turn moves an idle gamepad to its seat that rumbles." width="100%">

- **Seats by themselves:** gamepads get 1P · 2P · 3P in the order they connect, and return to the same seat after a reconnect or a reload. A seat you pick yourself wins, and a seat link keeps its own seat. Two gamepads do not share a seat while another one is free: a gamepad that sat there automatically moves to a free one. A gamepad buzzes its seat number when it gets or changes a seat (1P once, 4P four times). With two or more gamepads, tapping a free seat on the top bar asks who plays it (press L1 + R1 together on a gamepad to take it too, or swap all seats if another gamepad sits there). You can also assign every seat from 1P in **Settings → Seats & Switch connection → Assign seats**.
- **Rumble on your turn:** only the gamepad on that seat rumbles.
- **Two gamepads for 3 or 4 players:** after connecting the gamepads, press any button once on each so the browser notices it. Hold Create and press R1 to reach 3P, then press any button. That gamepad now plays 3P too and moves there on its turn (once a gamepad has two or more seats, the browser shortcut cycles only among its seats, while Moonlight's shortcut still reaches other free seats). With one gamepad for several seats, turn on **Settings → Seats & Switch connection → Follow the Turn**.
- **No touch to start:** press a gamepad button on the start screen (Chrome, Edge). Other browsers ask for one tap. Moonlight needs none.
- **Limits:** one Bluetooth adapter on the server per seat. Identical gamepads in a browser are told apart by the order they connected. iPad Safari has no gamepad rumble: use [Moonlight](Moonlight) on an iPad. Follow the Turn depends on how a game rumbles, so it can differ from game to game. Mancala is not followed: use the shortcut.

- **Several devices:** on the first visit each device asks for a seat and remembers it (change it on the seat bar at the top; a device that only has the page open does not hold a seat). Seats used by other devices are marked.
- **One device, taking turns:** the **1P–4P** bar at the top center, `[` / `]` on the keyboard, or a gamepad shortcut (hold `−`, press `L`/`R`; the help **!** shows it for Xbox, DualSense, and Pro Controller).
- Each input source (on-screen controller and keyboard, each gamepad) can drive a different seat, so two gamepads in one browser can play 1P and 2P.
- Recommended dongle: ASUS USB-BT400. Avoid cheap CSR8510 clones, which often share one Bluetooth address.
- `?demoSlots=3` in the address previews the multi-seat screens without extra adapters.

## Common setups

### iPad + DualSense (recommended)

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-ipad-dualsense.svg" alt="Hold PS and Create until the light bar flashes, pick the controller in iPad Settings, Bluetooth, open the page in Safari over HTTPS and press any button. Face buttons follow position, Create plus Options is HOME, Create plus R3 is shake." width="100%">

1. Hold **PS + Create** until the light bar flashes, then pick the DualSense in iPad **Settings → Bluetooth** (iPadOS 14.5 or later).
2. Open the page in Safari over **HTTPS** and add it to the Home Screen.
3. Press any button on the DualSense. The on-screen controller hides.

HOME is **Create + Options**; shake is **Create + R3**. There is no Capture button on the pad, so show the on-screen controller (top right) and tap Capture there. Rumble does not work in iPad Safari, so Show rumble on screen turns on. Tilt control uses the iPad's sensors, not the DualSense gyro.

### A phone away from home

1. Install Tailscale on the server and the phone, and run `sudo tailscale serve --bg http://127.0.0.1:8080` on the server.
2. Open `https://<host>.<tailnet>.ts.net` and add it to the home screen.
3. On cellular, **Receive buffer: Auto** uses 40 ms. Leave **Auto quality** on so a weak signal lowers the preset instead of stuttering.
4. If you watch on a TV at home and only need a pad, turn on **Controller only (video off)**.

Without Tailscale, see [HTTPS and remote access](Installation#https-and-remote-access).

### A friend watches, or plays as player 2

1. Set `TOKEN` on the server and open the page once with `?k=<token>` (you are the admin).
2. **Settings → Share links · Moonlight**: create a **Watch** link, or a **Play 2P** link if a second adapter is set up for seat 2.
3. Send the friend the copied link. They see the game; with a seat link they play on that seat only, and they cannot change settings or press the HOME and Capture Buttons (only the admin can).
4. Delete the link when you are done. It disconnects them right away.

## Shortcuts and options

| Where | Input | Action |
|---|---|---|
| Keyboard | `Shift+F`, `Alt+Enter` | Toggle fullscreen |
| Keyboard | `M` (hold) | Shake |
| Keyboard | `[` / `]` | Previous / next seat |
| Keyboard | `Esc` | Back in settings; cancel a waiting remap row |
| Gamepad | `−` + `+` | HOME |
| Gamepad | `−` + `R3` (hold) | Shake |
| Gamepad | hold `−`, press `L` / `R` | Previous / next seat |
| Address | `?k=<token>` | Store the access token or a link token in this browser |
| Address | `?demoSlots=2`…`4` | Preview the multi-seat screens with fake seats |

## FAQ

**Do I need to modify the Switch or install anything on it?**
No. Video comes from HDMI through a capture card and input arrives as an ordinary Bluetooth controller.

**Could my account or console be banned?**
It does not modify the console firmware or games, so nothing on the Switch changes. However, the server emulates a Nintendo controller over Bluetooth and is not authorized by Nintendo. We cannot know how Nintendo may judge this and do not guarantee safety; use your own judgment, especially for online play.

**How much does it cost?**
The software is free. Apart from your Switch 2 and dock, what you may need to buy is an HDMI capture card, a Bluetooth adapter (one per seat, see [What you need](Installation#what-you-need)), and an always-on Linux PC if you do not already have one.

<img src="https://raw.githubusercontent.com/seungwook0417/switch2-remote/main/docs/images/wiki/fig-troubleshooting.svg" alt="Start with Settings, Diagnostics. Then match the symptom: no picture, the Switch does not see the controller, gamepad not detected, input says WS, audio slightly off, or the check fails while running, each with its fix." width="100%">

**Does it work with the first Nintendo Switch?**
The project is built and tested for the Switch 2. Wake Switch works only on a Switch 2.

**Why does my gamepad not show up?**
Browsers expose gamepads only over HTTPS. Use Tailscale or a reverse proxy, then press a button on the pad.

**How much delay should I expect?**
On our wired LAN setup, Diagnostics shows about 10 ms of video delay and about 1 ms of input delay to the server; Bluetooth to the Switch adds about 8–16 ms. Glass-to-glass delay has not been measured yet. Read your own numbers in **Settings → Diagnostics**.

**The input path says `WS`, not `UDP`. Is that bad?**
Input still works over the WebSocket. UDP avoids stalls from retransmission, so allow UDP between the client and the host if you can.

**The sound is slightly out of sync.**
**Keep sound and video in sync** is off by default for lower delay. Turn it on under **Settings → Video & sound**.

**Can I run "Update Controllers" on the Switch?**
No. It stalls at 0% with an emulated controller. `docker compose stop nxbt` cancels it.

**Can I use the Moonlight app?**
Yes, next to the browser. See [Moonlight](Moonlight).

**Can a friend without a Switch play?**
Yes. Send a seat link ([Links for friends](#links-for-friends)) and they play from their own browser; a watch link only shows the game. More than one seat at a time needs one Bluetooth adapter per seat.

**Is it safe to open to the internet?**
Not directly. There is no login by default. Keep it on your LAN or a tailnet, and set `TOKEN` when others can reach it. Never forward the Moonlight ports.

**Something else is wrong.**
Open **Settings → Diagnostics**, check [Troubleshooting](https://github.com/seungwook0417/switch2-remote/blob/main/docs/troubleshooting.md), and file a [bug report](https://github.com/seungwook0417/switch2-remote/issues/new/choose) with the copied diagnostics.
