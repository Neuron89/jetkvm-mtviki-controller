# jetkvm-mtviki-controller

ESPHome firmware + Home Assistant dashboard that adds remote-controllable port switching to a MT-VIKI 8-port rackmount KVM (model: 8X1 VGA, the one with the wired desktop selector). Pairs with a [JetKVM](https://jetkvm.com/) on the KVM's output side so the whole stack — video, keyboard, mouse, *and* port selection — lives behind a browser tab.

The MT-VIKI rack unit doesn't expose any keyboard hotkeys (verified: `ScrollLock`x2, `Ctrl`x2, `CapsLock`x2 all do nothing). To switch ports remotely we tap the wired desktop selector's buttons with an ESP32 + 8-channel optocoupler module, exposed in HA as `button.kvm_port_1` ... `button.kvm_port_5`.

## Status

- ✅ Firmware written for ports 1–5
- ⏳ Hardware assembly in progress (waiting on opto module delivery)
- ⏳ HA dashboard view config drafted in `homeassistant/lovelace-kvm-view.yaml`
- 🔜 Ports 6–8 will be added when the remaining channels are wired

## Architecture

```
                ┌──────────────┐
                │  Your laptop │
                │  / phone     │
                └──────┬───────┘
                       │ HTTPS (HA UI)
                       ▼
              ┌──────────────────┐
              │  Home Assistant  │◄── ESPHome API
              │  /kvm dashboard  │     (encrypted)
              └────────┬─────────┘
                       │ button.press service
                       ▼
              ┌──────────────────┐
              │  ESP32-WROOM-32  │
              │  (this firmware) │
              └────────┬─────────┘
                       │ GPIO13/14/16/17/18 → 3.3V LED drive
                       ▼
            ┌────────────────────────┐
            │ 8-ch PC817 opto module │
            └───────┬────────────────┘
                    │ open-collector short across button
                    ▼
        ┌─────────────────────────────┐
        │  MT-VIKI wired desk selector│
        │  (buttons 1-5 wired)        │
        └────────────┬────────────────┘
                     │ stock cable, unmodified
                     ▼
              ┌──────────────────┐
              │  MT-VIKI 8-port  │ ◄── server 1 VGA+USB
              │  rack unit       │ ◄── server 2 ...
              └────────┬─────────┘ ◄── server 5
                       │
                       ▼
                 ┌────────────┐
                 │  JetKVM    │ ◄── HDMI/USB to rack unit's console out
                 │            │ ── browser/iframe
                 └────────────┘
```

## Repo layout

```
.
├── esphome/
│   ├── kvm-controller.yaml      # main firmware
│   └── secrets.example.yaml     # template for secrets.yaml (gitignored)
├── homeassistant/
│   └── lovelace-kvm-view.yaml   # paste into a Lovelace dashboard
├── docs/
│   └── wiring.md                # opening the remote, identifying common rail, opto wiring
└── README.md
```

## Quickstart

### 1. Hardware

See [`docs/wiring.md`](docs/wiring.md) for the full bring-up — measuring the wired remote's common rail, soldering the 9 pigtail wires, opto module connections, and the active-high/active-low check.

Parts:

- ESP32-WROOM-32 dev board
- 8-channel PC817 optocoupler isolation module (5 channels used)
- ~10 ft of 22 AWG stranded hookup wire
- Soldering iron, heat-shrink, multimeter

### 2. Firmware

```bash
cd esphome
cp secrets.example.yaml secrets.yaml
$EDITOR secrets.yaml          # fill in WiFi + generate keys
esphome run kvm-controller.yaml
```

The first flash needs the ESP32 connected via USB. Subsequent updates ship over WiFi (OTA).

### 3. Adopt into Home Assistant

After the device is on WiFi, HA should auto-discover it via mDNS as `kvm-controller`. Settings → Devices & Services → ESPHome → Configure. The 5 `KVM Port N` button entities will appear automatically.

### 4. Dashboard

Open Settings → Dashboards → (your dashboard) → Edit Dashboard → ⋮ → Raw configuration editor. Paste the contents of `homeassistant/lovelace-kvm-view.yaml` as a new view. Replace `192.168.X.Y` with your JetKVM's IP/hostname.

## Notes

- **Press duration:** `press_duration: 200ms` in the firmware. If a port intermittently fails to switch, bump to `400ms` and re-flash.
- **Active-low opto modules:** if your module pulls IN pins high by default (drive low to trigger the LED), set `inverted: true` on each `output:` entry in the YAML and re-flash. Most Amazon modules sold as "8-channel optocoupler" for Arduino are active-high; double-check yours per `docs/wiring.md` step 4.
- **Adding ports 6–8:** the firmware's `output:` and `button:` blocks just need a 3-line addition each — assign GPIOs from the unused set (suggested: 19, 21, 22).
- **Why not the rack unit's front-panel buttons?** The wired remote is a separate, easily-opened, easily-replaced enclosure — modding it is reversible and doesn't touch the rack chassis.

## License

MIT
