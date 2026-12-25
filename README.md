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
- **Alarm clock in the firmware** (no Home Assistant required to ring):
  - configurable wake time (`Alarm Time`, default 07:05) and weekday switches
    (Mon–Sun, default Mon–Fri)
  - snooze: 9 minutes, short tap on either button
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

## Hardware

| Function | GPIO |
|---|---|
| MAX7219 display — CLK / DIN / CS | 10 / 2 / 11 |
| BME680 — SDA / SCL | 6 / 7 |
| I2S speaker — LRC / BCLK / DIN | 18 / 19 / 20 |
| Touch buttons — Button 1 / Button 2 | 4 / 5 |

The display is 4 cascaded MAX7219 chips (32 columns × 8 rows), driven over SPI.

## Build & flash

Requirements: ESPHome ≥ 2026.12 (ESP-IDF toolchain). No local install needed —
Docker works fine:

```sh
cp secrets.yaml.example secrets.yaml    # fill in wifi + OTA + AP passwords

docker run --rm -v "$PWD":/config ghcr.io/esphome/esphome:latest compile atmos.yaml
docker run --rm -v "$PWD":/config ghcr.io/esphome/esphome:latest upload atmos.yaml --device <clock-ip>
```

The first flash has to go over UART (or the vendor OTA endpoint); every update
afterwards can use ESPHome OTA.

### Alarm sound files

Five files are referenced by `media_player` and must sit next to `atmos.yaml`
(they are not included in the repo):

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

## Entities

`esphome: name: atmos` → all entities appear as `atmos_smart_clock_*` in Home
Assistant once the device is connected.

## License

MIT — see [LICENSE](LICENSE).
