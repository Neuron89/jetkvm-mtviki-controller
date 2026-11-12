# jetkvm-mtviki-controller

ESPHome firmware and a Home Assistant dashboard view that add remote port
switching to an MT-VIKI 8-port VGA rackmount KVM. Paired with a
[JetKVM](https://jetkvm.com/) on the KVM's console output, the whole stack
(video, keyboard, mouse and port selection) is reachable from one browser tab.

The MT-VIKI rack unit has no keyboard hotkeys for port switching (double-tap
`ScrollLock`, `Ctrl` and `CapsLock` were all tested and do nothing). Its only
remote input is a wired desktop selector with one button per port. This project
taps those buttons with an ESP32 and an optocoupler module, and exposes each
port to Home Assistant as a momentary button entity.

## Status

- Firmware and dashboard configuration are complete for ports 1-5.
- Ports 6-8 are not wired or defined yet; the optocoupler module has spare
  channels and adding them is a small YAML change (see [Adding ports 6-8](#adding-ports-6-8)).
- The repository documents the design and bring-up procedure. Follow the
  verification steps in [`docs/wiring.md`](docs/wiring.md) on your own hardware
  before relying on it; optocoupler modules vary in polarity and supply voltage.

## How it works

```
  Browser / phone
        |  Home Assistant UI
        v
  Home Assistant  <---- ESPHome native API (encrypted) ---->  ESP32
  (KVM dashboard view)                                          |
        |                                                       | GPIO pulse, 200 ms
        | iframe                                                v
        v                                          8-channel PC817 optocoupler module
     JetKVM  <--- console video/USB ---  MT-VIKI   <--- wired desktop selector
                                         rack unit      (button shorted by the opto)
                                            |
                                    servers 1-5 (VGA + USB)
```

1. Pressing a `KVM Port N` button in Home Assistant drives one ESP32 GPIO high
   for `press_duration` (200 ms by default).
2. The GPIO lights the LED of one optocoupler channel. The channel's output
   transistor shorts that port's button line to the selector's common rail,
   which the KVM sees as a physical button press.
3. The KVM switches ports and the JetKVM, connected to the KVM's console
   output, shows the newly selected server.

The optocoupler keeps the selector's 5 V circuit galvanically isolated from the
ESP32's 3.3 V GPIOs. The stock cable between the selector and the rack unit is
left unmodified, so the change is reversible.

## Hardware

| Part | Notes |
|---|---|
| MT-VIKI 8-port VGA rackmount KVM with wired desktop selector | The selector is the part that gets modified |
| ESP32-WROOM-32 dev board | Firmware targets the `esp32dev` board |
| 8-channel PC817 optocoupler isolation module | 5 channels used, 3 spare |
| 22 AWG stranded hookup wire | About 10 ft; colour-coded if possible |
| JetKVM | Connected to the rack unit's console port |
| Soldering iron, heat-shrink, multimeter | |

## Wiring

ESP32 to optocoupler module (input side):

| Module pin | ESP32 pin | KVM port |
|---|---|---|
| VCC | 3V3 | (some modules expect 5 V; check yours) |
| GND | GND | |
| IN1 | GPIO13 | 1 |
| IN2 | GPIO14 | 2 |
| IN3 | GPIO16 | 3 |
| IN4 | GPIO17 | 4 |
| IN5 | GPIO18 | 5 |

Optocoupler module (output side) to the desktop selector PCB:

| Module pin | Selector PCB |
|---|---|
| Channel 1-5 output | Button line P1-P5 (the non-common terminal of each button) |
| Channel 1-5 common | Common rail shared by all buttons |

[`docs/wiring.md`](docs/wiring.md) covers the full bring-up: finding the common
rail with a multimeter, soldering the pigtails, powering the ESP32, and checking
whether the module is active-high or active-low.

## Installation

### 1. Flash the firmware

Requires [ESPHome](https://esphome.io/) (CLI or the Home Assistant add-on).

```bash
cd esphome
cp secrets.example.yaml secrets.yaml
# edit secrets.yaml (see table below)
esphome run kvm-controller.yaml
```

The first flash needs the ESP32 connected over USB. Later updates are delivered
over Wi-Fi (OTA).

`secrets.yaml` is gitignored. It needs these keys:

| Key | Purpose | How to generate |
|---|---|---|
| `wifi_ssid` | Wi-Fi network name | |
| `wifi_password` | Wi-Fi password | |
| `wifi_fallback_password` | Password for the fallback access point (min. 8 characters) | `openssl rand -base64 16` |
| `api_encryption_key` | ESPHome native API encryption key | `openssl rand -base64 32` |
| `ota_password` | OTA update password | `openssl rand -base64 16` |

### 2. Adopt the device in Home Assistant

Once the device joins Wi-Fi, Home Assistant discovers it over mDNS as
`kvm-controller`. Go to **Settings > Devices & Services > ESPHome > Configure**
and enter the API encryption key.

The device exposes:

| Entity | Type | Purpose |
|---|---|---|
| KVM Port 1 ... KVM Port 5 | button | Pulse the matching selector button |
| KVM Controller Status | binary_sensor | Online/offline |
| KVM Controller WiFi Signal | sensor | RSSI, updated every 60 s |
| KVM Controller Uptime | sensor | |
| KVM Controller ESPHome Version | text_sensor | |

### 3. Add the dashboard view

[`homeassistant/lovelace-kvm-view.yaml`](homeassistant/lovelace-kvm-view.yaml)
is a sections-type view with the JetKVM web UI in an iframe, a row of five
port buttons, and a diagnostics card.

1. Open **Settings > Dashboards**, pick a dashboard, then
   **Edit dashboard > Raw configuration editor**.
2. Paste the file's contents as a new entry under `views:`.
3. Replace `JETKVM_HOST` with the JetKVM's IP address or hostname.
4. Check the entity IDs. The view references `button.kvm_port_1` ...
   `button.kvm_port_5`, `binary_sensor.kvm_controller_status`,
   `sensor.kvm_controller_wifi_signal` and `sensor.kvm_controller_uptime`.
   Depending on the ESPHome and Home Assistant versions, entity IDs may be
   prefixed with the device name; adjust the view to match what Home Assistant
   created.

If Home Assistant is served over HTTPS, the browser will block an `http://`
iframe as mixed content. Either open the dashboard over HTTP on the LAN or put
the JetKVM behind HTTPS as well.

## Tuning and troubleshooting

| Symptom | Fix |
|---|---|
| A port intermittently fails to switch | Raise `press_duration` in `kvm-controller.yaml` from `200ms` to `400ms` and re-flash |
| Button press does nothing; line stays near 4.7 V | The module is active-low. Add `inverted: true` to each entry under `output:` and re-flash |
| Device not discovered | Confirm Wi-Fi credentials; the fallback access point `KVM-Controller-Fallback` with captive portal appears when Wi-Fi fails |

### Adding ports 6-8

Wire the spare optocoupler channels to the remaining button lines, then add one
`output:` entry and one `button:` entry per port in `kvm-controller.yaml`,
following the existing pattern. GPIO19, GPIO21 and GPIO22 are free and suitable.
Add matching buttons to the dashboard view.

## Repository layout

```
esphome/
  kvm-controller.yaml       ESPHome firmware definition
  secrets.example.yaml      Template for secrets.yaml
homeassistant/
  lovelace-kvm-view.yaml    Dashboard view (JetKVM iframe + port buttons)
docs/
  wiring.md                 Hardware bring-up and verification procedure
```

## License

MIT. See [LICENSE](LICENSE).
