# Home Console: 10.1" display for the Raspberry Pi 4

Plan date: 2026-12-03. Status: proposal, nothing ordered.

The Samsung Galaxy Tab A7 (see `home_console/SAMSUNG_A7.md`) that showed the Home Console
and photo frame on the wall is broken. This plan replaces it with a larger screen on the
existing Raspberry Pi 4 (`ups-adapter`, now on the 5-inch DSI `1024x600` touchscreen).
The software stack in `Home_Console_Raspberry_Pi_Plan_EN.md` stays as it is.

## What stays the same

- `ups-kiosk.service`: `cage` + Chromium as `upsdisplay`, opening `/home-console/*?kiosk` as `pi-kiosk`.
- Photo frame: the first-party screensaver (`home_console/SCREENSAVER.md`), photos from
  `PhotoFramePhotos`. No Wallpanel or Fully Kiosk needed.
- Night schedule and wake handling (`ups-kiosk-screen.service`).
- NUT, autodetection and SNMP stay independent of the GUI.

## Hardware

| Item | Choice | Notes |
|---|---|---|
| Display + enclosure | Waveshare 10.1" IPS display + aluminium enclosure kit (DSI, 1280x800, capacitive touch) | DSI cables for Pi 4 and Pi 5, Pi 4 heatsink, 4 wall buckles, VESA holes. About GBP 120 (The Pi Hut). |
| Alternative | Waveshare 10.1inch DSI LCD (C), 1280x800, bare panel | About USD 90; needs a 3D-printed or third-party frame. |
| Power | 802.3at PoE switch port or injector + PoE splitter with USB-C 5 V / 4 A | Splitter fits the enclosure more easily than a PoE+ HAT. |

Do **not** buy the official Raspberry Pi Touch Display 2, 10.1": it needs 4-lane DSI and works with Pi 5 only.
The Pi 4 has one DSI port, so the 10.1" panel replaces the 5" screen.

## Open decision: where the Pi lives

The Pi is also the USB UPS adapter (`usbhid-ups` to the Eaton 5E 2200 G2). If the Pi goes into
the wall enclosure, the UPS USB cable must reach the wall too, so the "one cable" goal fails. Options:

1. **Pi stays next to the UPS**, display on the wall: needs a long DSI cable (unreliable past about 1 m)
   or an HDMI display instead of DSI. Only practical if the UPS is right below the wall spot.
2. **Pi on the wall**, USB cable from the UPS hidden in the same cable channel as Ethernet (two cables).
3. **Second Pi (or Pi 5) as a wall console**, current Pi stays a headless UPS adapter next to the UPS.
   One cable (PoE) on the wall; the console Pi runs only `cage` + Chromium.
   With a Pi 5, the official Touch Display 2 10.1" also becomes an option.

## Software changes for 1280x800

- Install the Waveshare display overlay/driver; replace the 5" panel overlay in `/boot/firmware/config.txt`.
- Check `cage` output resolution and touch mapping for the new `DSI-1` mode; rotate if mounted in portrait.
- `Home Console` (D9) is tuned for `1024x600`: recheck every view at `1280x800`
  (scale 1, no horizontal overflow) and update the layout checks in `home_console/check_pi_*.py`.
- Check that `ups-kiosk-screen.service` backlight control works with the new panel (`/sys/class/backlight/*`).
- Repeat the acceptance checks: swipe loop, EN/RU keyboard, night wake, reboot recovery.

## Checklist

- [ ] Decide where the Pi lives (option 1, 2 or 3 above).
- [ ] Confirm that the kit listing names Raspberry Pi 4B; measure the wall spot (enclosure about 250 x 165 mm).
- [ ] Confirm PoE on the nearby Ethernet port.
- [ ] Order the display kit and PoE parts.
- [ ] Bench test: overlay, touch, `cage` resolution, backlight.
- [ ] Re-layout and re-verify Home Console at 1280x800.
- [ ] Mount on the wall; hide the cables.

## Sources

- Waveshare 10.1" display + aluminium enclosure (The Pi Hut): https://thepihut.com/products/10-1-ips-display-aluminium-enclosure-for-raspberry-pi
- Same kit, VESA and panel mounting (Core Electronics): https://core-electronics.com.au/industrial-hmi-all-in-one-touch-display-for-raspberry-pi-10-1-inch-byo-pi-psu.html
- Waveshare 10.1inch DSI LCD (C): https://www.waveshare.com/10.1inch-DSI-LCD-C.htm
- Official Touch Display 2, 10.1" (Pi 5 only): https://www.sparkfun.com/raspberry-pi-touch-display-2-10-1-portrait.html
