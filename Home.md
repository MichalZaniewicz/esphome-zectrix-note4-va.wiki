<img src="https://raw.githubusercontent.com/MichalZaniewicz/esphome-zectrix-note4-va/main/docs/media/hero.webp" alt="The Zectrix Note 4 showing a typed answer" width="100%">

Firmware for using the Zectrix Note 4 as a Home Assistant voice assistant. It
is a work in progress, but everything these pages describe works on the device.

| Page | What it covers |
|---|---|
| [Installation](Installation) | What you need, backing up the factory firmware, the thin config, first flash over USB, updates over the air, adding the device to Home Assistant. |
| [Blueprints](Blueprints) | The four Home Assistant blueprints that feed the screen (the "Now" card, tomorrow's forecast, today's events, the house page), the conversation agent's tool for pictures with the answer, and the device actions they call. |
| [Screens and buttons](Screens-and-buttons) | Every screen, how the buttons move between them, the nine skins, the six screen languages and the settings Home Assistant shows for the device. |
| [Battery and power](Battery-and-power) | Measured battery life, the "Battery saver" and "Quiet at night" switches, light sleep, CPU frequency scaling and how often the e-paper does a full refresh. |
| [Troubleshooting](Troubleshooting) | No Wi-Fi or "No HA" on screen, a wake word that does not react, no sound, ghosting, blueprint data that does not appear, reading logs. |
| [Architecture](Architecture) | For contributors: repository layout, the e-paper driver, the UI refresh policy, the skin API, translations and the audio stack. |
| [Hardware notes](Hardware-notes) | Board, pin map, I2C map, power latch, battery curve, the codec's echo reference and what other Note 4 projects found. |

The [README](https://github.com/MichalZaniewicz/esphome-zectrix-note4-va/blob/main/README.md) has the overview: the video, the screens, the skins and the quick start.
