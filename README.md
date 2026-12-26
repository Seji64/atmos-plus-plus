# Atmos++

Open ESPHome firmware for the **InkVision Atmos Smart Clock** (ESP32-C6).

Replacement for the stock firmware: everything the original integration could do,
plus things the stock firmware never had — a fully local alarm clock, a night
mode, a configurable button layout and a BLE proxy you can switch off in the UI.

## Features

- **32×8 LED matrix** (4× MAX7219) — clock plus rotating screens for temperature,
  humidity, pressure, gas resistance and IAQ
- **BME680 + BSEC2** — temperature, humidity, pressure, gas resistance, IAQ,
  static IAQ, CO₂ equivalent, breath VOC
  - self-heating offset (`temperature_offset: 7`) so the on-board sensor reads
    room temperature instead of the warm housing
  - calibration offsets adjustable in the UI (`Temperature Offset`,
    `Humidity Offset`, `Pressure Offset` number entities; persisted; applied
    to the `Temperature` / `Humidity` / `Pressure` sensors shown in HA and on
    the display)
- **Alarm clock in the firmware** (no Home Assistant required to ring):
  - configurable wake time (`Alarm Time`, default 07:05) and weekday switches
    (Mon–Sun, default Mon–Fri)
  - snooze: short tap on either button — duration configurable via `Snooze Time`
    (1–30 min, default 10)
  - off: long press on button 2, 5 s confirmation on the display
  - 5 selectable tones (`Alarm Sound`: Classic, Beep, Digital, Mechanical,
    Simple) — WAV embedded in the flash, played by the onboard I2S speaker
  - HA-side test buttons: *Alarm Test*, *Alarm Snooze*, *Alarm Off*
- **Night mode** — display off between the configured hours, a button touch
  wakes it for 30 seconds
- **Button actions** — tap and long press of both touch buttons are selectable
  (`none`, `brightness_up`, `brightness_down`, `next_screen`, `prev_screen`,
  `toggle_screen`); the gestures are also exposed as `event` entities
- **Speaker** — local files in the flash or media streamed from Home Assistant
- **BLE proxy**, toggleable in the UI
- **Web server** on port 80 and native ESPHome API
- **Custom message** — text input that temporarily replaces the clock display
- **Firmware update entity in Home Assistant** — the clock reports its project
  version and polls the public update manifest
  (`https://seji64.github.io/atmos-plus-plus/manifest.json`) every 6 hours, so
  `update.atmos_smart_clock_firmware` offers new releases with an *Install*
  button; the clock downloads the `.ota.bin` itself (MD5-checked), flashes it
  and reboots

## Hardware

| Function | GPIO |
|---|---|
| MAX7219 display — CLK / DIN / CS | 10 / 2 / 11 |
| BME680 — SDA / SCL | 6 / 7 |
| I2S speaker — LRC / BCLK / DIN | 18 / 19 / 20 |
| Touch buttons — Button 1 / Button 2 | 4 / 5 |

The display is 4 cascaded MAX7219 chips (32 columns × 8 rows), driven over SPI.

## Flashing a release

Every [release](../../releases/latest) ships two images:

| Asset | Purpose |
|---|---|
| `atmos-plus-plus-<version>.factory.bin` | full image for USB flashing (bootloader + partition table + app) |
| `atmos-plus-plus-<version>.ota.bin` | app image for OTA updates |

> The prebuilt images contain **no WiFi credentials**: on first boot the clock
> opens its fallback access point **Atmos Fallback** (password
> `your-fallback-ap-password`). Join it, the captive portal opens, enter your
> WiFi — done. The credentials are stored in the clock's flash and survive
> every firmware update. The OTA password of the prebuilt images is
> `your-ota-password`; change both via the `substitutions` at the top of
> `atmos.yaml` for your own build.

### Option A — USB-C (recommended)

The clock's USB-C port is the ESP32-C6's native USB serial/JTAG, a normal
USB-C data cable is all you need. If the port does not show up, hold the BOOT
button (GPIO9) while plugging the cable in.

```sh
pip install esptool
esptool --chip esp32c6 write_flash 0x0 atmos-plus-plus-1.0.0.factory.bin
```

(`esptool.py` on older installs — same command.)

### Option B — from the stock firmware, no cable

The stock firmware serves a local upload page and accepts a plain ESP-IDF app
image (no signature check):

```sh
curl -F firmware=@atmos-plus-plus-1.0.0.ota.bin http://<clock-ip>/api/ota/upload
```

(or open `http://<clock-ip>/ota` in a browser). The device reboots into
Atmos++ after a few seconds; the stock bootloader/partition table stay in
place.

### Updates

**From Home Assistant** — on v1.2.1 or later the clock exposes
`update.atmos_smart_clock_firmware` (polls the manifest every 6 hours). When a
new release is published the entity turns *Update available*; *Install* makes
the clock fetch `https://seji64.github.io/atmos-plus-plus/atmos-plus-plus-<version>.ota.bin`
(MD5-checked against the manifest), flash it and reboot. `homeassistant.update_entity`
forces an immediate check. Your WiFi credentials are kept — the images carry none.

**Manually:**

```sh
esphome upload --file atmos-plus-plus-1.2.1.ota.bin --device <clock-ip> --ota-password <ota-password>
```

or from the source tree: `esphome upload atmos.yaml --device <clock-ip>`.

> Clocks on v1.1.1 or older have no update entity yet — they need one manual
> flash of v1.2.1 (either way above). Since v1.2.1 contains no WiFi credentials,
> that first boot also means one captive-portal provisioning (see above).

### Back to stock

Nothing is locked — the chip has no secure boot and no flash encryption. The
vendor still publishes its stock images from a public bucket, e.g. the last
release `12-1.1.12.bin`:

<https://firebasestorage.googleapis.com/v0/b/hb-hub.firebasestorage.app/o/firmware%2FATMOS_SMART_CLOCK%2FPROD%2F12-1.1.12.bin?alt=media>

That file is a plain app image, so flashing it back is the same operation:

```sh
esphome upload --file 12-1.1.12.bin --device <clock-ip> --ota-password <ota-password>
```

After the reboot the original firmware runs again (and the vendor app finds
the clock as before). Note: booting the stock firmware wipes the stored
preferences, so after coming back to Atmos++ the alarm is disabled and wake
time/weekday switches are at their defaults.

## Build from source

Requirements: ESPHome ≥ 2026.12 (ESP-IDF toolchain). No local install needed —
Docker works fine:

```sh
# drop the five alarm_*.wav files next to atmos.yaml (see below)

docker run --rm -v "$PWD":/config ghcr.io/esphome/esphome:latest compile atmos.yaml
docker run --rm -v "$PWD":/config ghcr.io/esphome/esphome:latest upload atmos.yaml --device <clock-ip>
```

No `secrets.yaml` is required: the YAML uses placeholder `substitutions`
(`ota_password`, `ap_password`) and contains no WiFi credentials. Override the
substitutions at the top of the file for your own build. The 5×7 pixel font used
on the 32×8 matrix lives in `atmos_font.h` (shipped with the repo;
`scripts/gen_font.py` regenerates it): 5-px wide glyphs with 1-px spacing, like
the stock firmware's MD_MAX72xx font. Texts that don't fit the 32 columns (e.g.
the pressure screen `1009 hPa`) scroll across the display — same rule as the
stock firmware, which measured the text and fell back to a marquee.

> Compiling your WiFi network in (`wifi: ssid:` / `password:`) still works, but
> then the image is not shareable — and note that ESPHome only keeps
> captive-portal credentials across firmware changes while no WiFi network is
> configured in the YAML (the flash key for the stored credentials is tied to
> the config hash otherwise).

### Alarm sound files

Five files are referenced by `media_player` and must sit next to `atmos.yaml`
(they are not included in the repo — the release binaries already contain
them):

| File | Tone | Format |
|---|---|---|
| `alarm_classic.wav` | Classic | 16 kHz, mono, 16-bit PCM |
| `alarm_beep.wav` | Beep | 16 kHz, mono, 16-bit PCM |
| `alarm_digital.wav` | Digital | 16 kHz, mono, 16-bit PCM |
| `alarm_mechanical.wav` | Mechanical | 16 kHz, mono, 16-bit PCM |
| `alarm_simple.wav` | Simple | 16 kHz, mono, 16-bit PCM |

Convert any alarm tone with ffmpeg:

```sh
ffmpeg -i my-alarm.mp3 -ac 1 -ar 16000 -c:a pcm_s16le alarm_classic.wav
```

## Releasing

1. Bump `esphome: project: version` in `atmos.yaml`.
2. Compile (see above) and rename the images to
   `atmos-plus-plus-<version>.factory.bin` / `.ota.bin`, plus `SHA256SUMS`.
3. Create the GitHub release `v<version>` with those three assets.
4. Publish the update manifest to the `gh-pages` branch: `manifest.json`
   (`name`, `version`, `builds[].chipFamily: "ESP32-C6"`,
   `builds[].ota.{path, md5, release_url, summary}`) next to the matching
   `.ota.bin`. The device resolves a relative `ota.path` against
   `https://seji64.github.io/atmos-plus-plus/manifest.json`; do not point it at
   `github.com/.../releases` (302 redirects overflow the http_request buffer).
5. Clocks pick the new version up within 6 h — or call `homeassistant.update_entity`
   on `update.atmos_smart_clock_firmware` to force a check.

## Entities

`esphome: name: atmos` → all entities appear as `atmos_smart_clock_*` in Home
Assistant once the device is connected.

## License

MIT — see [LICENSE](LICENSE).
