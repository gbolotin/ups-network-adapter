# Home Console on Raspberry Pi 4 with a 10.1" touch display

Replaces the broken Android tablet that served as the Home Assistant (HA) wall kiosk and photo frame.
Plan date: 2026-12-03.

## Goal

- A 10.1" touch screen on the wall, in the room where the tablet was.
- HA dashboard in a kiosk browser; photo slideshow when idle (like Fully Kiosk's screensaver).
- One cable from the wall (Ethernet with PoE), no battery.
- Reuse the Raspberry Pi 4 that is already in that room (now on a 5" screen).

## Hardware

| Item | Choice | Notes |
|---|---|---|
| Display + enclosure | Waveshare 10.1" IPS display + aluminium enclosure kit for Raspberry Pi (DSI, 1280x800, capacitive touch) | Includes 4 wall-mounting buckles, VESA holes, DSI cables for Pi 4 and Pi 5, Pi 4 heatsink. About GBP 120 at The Pi Hut. |
| Alternative display | Waveshare 10.1inch DSI LCD (C), 1280x800 | Bare panel, no case: needs a 3D-printed or third-party frame. About USD 90. |
| Power | PoE: 802.3at (PoE+) injector or PoE switch port, plus a PoE splitter with USB-C output, 5 V / 4 A | Fits inside the enclosure more easily than a HAT. |
| Power, alternative | Raspberry Pi PoE+ HAT | Check first that the HAT plus its fan fit the enclosure depth. |
| Storage | Existing SD card, or a new A2-class 32 GB card | Use a new card if the current one is old: a kiosk writes logs all day. |

Do **not** buy the official Raspberry Pi Touch Display 2, 10.1" version: it needs a 4-lane DSI
connection and does not work with a Pi 4 (Pi 5 only).

### Before you order

- [ ] Confirm that the kit listing names Raspberry Pi 4B (the kit ships cables for both Pi 4 and Pi 5).
- [ ] Measure the wall spot: the enclosure is about 250 x 165 mm, plus the cable exit.
- [ ] Confirm that the Ethernet port near the wall can get PoE (an injector at the switch end or a PoE switch).

## Mounting and cables

1. Mount the Pi 4 inside the enclosure behind the display; connect the DSI ribbon (Pi 4 = the port near the audio jack).
2. Put the PoE splitter inside the enclosure, or right behind it. Splitter USB-C goes to the Pi; splitter Ethernet goes to the Pi's Ethernet port.
3. One Ethernet cable from the wall socket to the enclosure. Hide it in a short cable channel painted the wall colour, or route it through the wall.
4. Hang the enclosure on the wall with the buckles or a slim VESA 75/100 wall plate.

## Software

### Base

- Raspberry Pi OS (64-bit, Bookworm or newer) with desktop. Default Wayland compositor (labwc).
- Install the Waveshare display overlay if the panel needs one (see the kit's wiki); check touch and rotation.
- Static DHCP lease on the router for the Pi.
- Remove the old 5" screen configuration (overlay lines in `/boot/firmware/config.txt`).
  The Pi 4 has one DSI port, so the 10.1" panel replaces the 5" screen.

### Kiosk

- Chromium in kiosk mode, started from the labwc autostart, pointing at the HA dashboard:
  `chromium --kiosk --noerrdialogs --disable-infobars --ozone-platform=wayland http://192.168.50.117:8123/<dashboard>`
- HA user just for the kiosk (non-admin), with "Keep me logged in".
- Hide the cursor; disable screen blanking in Raspberry Pi OS (HA controls the screen instead, see below).
- If this repository already has kiosk scripts (PeaNUT UPS dashboard), reuse them. The UPS status can move to a card or tab on the HA dashboard.

### Photo frame

- Install the **Wallpanel** card (HACS: `lovelace-wallpanel`) on the kiosk dashboard.
- Screensaver after N minutes idle; image source: an HA media folder, or an Immich album if Immich is used.
- Touch closes the screensaver and shows the dashboard.

### Screen on/off and brightness

- Backlight: check `/sys/class/backlight/*` on the Waveshare panel; if it is there, expose brightness to HA
  (for example via a small MQTT or `rpi-backlight`-style service).
- Night: dim or turn off the screen by an HA automation (time of day, or a motion sensor in the room).

## Cost estimate

| Item | Approx. price |
|---|---|
| Waveshare 10.1" display + enclosure kit | GBP 120 (about 550 ILS) / bare DSI panel about USD 90 (about 330 ILS) |
| PoE splitter USB-C 5 V / 4 A | USD 10-15 |
| PoE+ injector (if no PoE switch) | USD 15-25 |

## Checklist

- [ ] Order display kit and PoE parts.
- [ ] Flash or update Raspberry Pi OS; install display overlay; check touch.
- [ ] Assemble Pi + splitter in the enclosure; test on the desk with PoE.
- [ ] Set up Chromium kiosk and the kiosk HA user.
- [ ] Install Wallpanel; set up the photo source.
- [ ] Backlight control and night automation.
- [ ] Mount on the wall; hide the cable.

## Sources

- Waveshare 10.1" display + aluminium enclosure (The Pi Hut): https://thepihut.com/products/10-1-ips-display-aluminium-enclosure-for-raspberry-pi
- Waveshare 10.1inch DSI LCD (C): https://www.waveshare.com/10.1inch-DSI-LCD-C.htm
- Official Touch Display 2, 10.1" (not for Pi 4): https://www.sparkfun.com/raspberry-pi-touch-display-2-10-1-portrait.html
