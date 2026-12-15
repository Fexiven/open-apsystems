# open-apsystems

ESPHome for the **APsystems EZ1-M** microinverter: local Home Assistant
integration, no cloud, no app.

> Research and educational use. Not affiliated with APsystems. Use at your own risk.

![Home Assistant screenshot](img/screenshot.png)

The EZ1-M has an **ESP32-C2** (Wi-Fi/BLE, 26 MHz crystal) that talks to a
**TI C2000 DSP** over UART. The DSP does the inverting; the ESP is only the
communication board, and that is what ESPHome replaces.

## Configs

| File | What it is |
|---|---|
| [`esphome/ota.yaml`](esphome/ota.yaml) | Minimal image for the first flash over BLE |
| [`esphome/lean.yaml`](esphome/lean.yaml) | AC power, DC power per channel, grid voltage, daily energy, power limit. A starting point for your own config |
| [`esphome/full.yaml`](esphome/full.yaml) | Everything the vendor firmware reads or controls (see below) |

**full.yaml**

- **Live** (every 5 s): AC active/reactive/apparent power, DC voltage/current/power per channel, total DC power, grid voltage and frequency, temperature, DC bus voltage, run time, power-limit readback, effective limit
- **Energy**: per channel and daily (since sunrise); lifetime, persisted the way the vendor does it
- **Alarms**: off-grid, DC1/DC2 short circuit, output fault, no communication, raw alarm bits
- **Status** (every 60 s): on/off state, GFDI and IRD status, grid-protection limits
- **Settings** (at start-up): rated power, over-temperature limits, DSP version and model
- **Controls**: power limit 30–800 W, inverter on/off, clear GFDI fault

Every value and scale factor comes from the vendor firmware; the protocol is
documented in [PROTOCOL.md](PROTOCOL.md).

## Install

1. Create `esphome/secrets.yaml` from [`secrets.yaml.example`](esphome/secrets.yaml.example).
2. **First flash over BLE.** The factory firmware accepts OTA over Bluetooth, so
   you don't need to open the inverter:

   ```bash
   pip install esphome bleak cryptography
   esphome compile esphome/ota.yaml
   python3 scripts/ota.py esphome/.esphome/build/apsystems-ez1/build/firmware.ota.bin -f
   ```

   This is one-way: ESPHome replaces the factory BLE stack. Going back needs
   serial access to the ESP32-C2.
3. **Then over Wi-Fi:**

   ```bash
   esphome run esphome/full.yaml     # or lean.yaml
   ```

## Lifetime energy

The DSP's energy counter restarts every sunrise. `full.yaml` keeps the total of
all finished days plus the last counter value in flash, like the vendor
firmware does; writes are batched to at most one every 10 minutes
(`preferences: flash_write_interval`), which is far below what the flash
tolerates.

To start from your real total, enter it once in **Set Lifetime Energy**
(for example the total from the APsystems app).

`lean.yaml` has no lifetime counter: Home Assistant's Energy dashboard handles
the daily reset of **Daily Energy** on its own.

## Vendor firmware tools

```bash
python3 scripts/vendor_fw/get_ota.py <DEVICE_ID>   # latest DSP/DCM versions on the APsystems server
python3 scripts/vendor_fw/dl_ota.py <URL>          # download one of them
```

## Troubleshooting

**The inverter shows as offline / 0 W around dusk and at night.** This is normal.
With no sun the panels produce ~0 W and the EZ1 effectively sleeps, so the local
API becomes unreachable and the vendor cloud/app reports it offline (the app shows
"data reception failed"). It comes back on its own in the morning — nothing is
wrong with the firmware or your config.

## License

MIT
