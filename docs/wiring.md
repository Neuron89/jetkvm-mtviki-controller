# Wiring

## Hardware

- **MT-VIKI 8-port rackmount KVM** (VGA, 8x1) — rack unit lives in the server room
- **MT-VIKI wired desktop selector** — 8-button puck on a multi-conductor cable; we tap the buttons here
- **ESP32-WROOM-32** dev board
- **8-channel PC817 optocoupler isolation module** — only 5 channels used today; 6-8 reserved
- **Hookup wire**, ~22 AWG stranded, color-coded if possible

## Why optoisolation

The wired remote runs at ~5 V (measured 4.7 V across common rail and a per-port
line at rest). The ESP32's GPIOs are 3.3 V tolerant. Direct connection would
backfeed 5 V into the GPIO and risk frying it. The optocoupler module galvanically
isolates the two circuits — the LED side draws ~5 mA at 3.3 V from the ESP32, the
phototransistor side switches the 5 V remote line.

## Step 1 — identify the wired-remote PCB

Pop the case on the desktop selector. With a multimeter in continuity mode,
press each button and find:

- **Common rail** — the trace tied to one terminal of every button (probe one
  pin of button 1, hold; touch one pin of button 2, button 3, ... — the pin that
  beeps against all 8 is the common rail).
- **Per-port lines (P1–P8)** — the *other* terminal of each button. With the
  remote unplugged from the rack unit, pressing a button shorts that per-port
  line to the common rail. With the rack unit powered on, an unpressed line
  sits at ~4.7 V relative to the common rail.

Label the per-port lines `P1`, `P2`, `P3`, `P4`, `P5` (we're only wiring 5 today).
Solder ~6" wire pigtails to each labeled line and one to the common rail (9
wires total).

## Step 2 — opto module wiring

The 8-channel module typically has:

- **VCC / GND / IN1..IN8** on the input (LED) side — driven by ESP32
- **8x output channels** on the transistor side — each with COM (collector) and
  per-channel emitter, OR a shared "input common" depending on the module

Wire the input side to the ESP32:

| Module pin | ESP32 pin | Notes                                  |
|------------|-----------|----------------------------------------|
| VCC        | 3V3       | Some modules expect 5 V — check yours  |
| GND        | GND       |                                        |
| IN1        | GPIO13    | Port 1                                 |
| IN2        | GPIO14    | Port 2                                 |
| IN3        | GPIO16    | Port 3                                 |
| IN4        | GPIO17    | Port 4                                 |
| IN5        | GPIO18    | Port 5                                 |

Wire the output side to the wired remote:

| Module pin     | Wired-remote PCB        |
|----------------|-------------------------|
| Channel 1 NO   | P1 (per-port line)      |
| Channel 2 NO   | P2                      |
| Channel 3 NO   | P3                      |
| Channel 4 NO   | P4                      |
| Channel 5 NO   | P5                      |
| Channel 1-5 COM (or shared common) | Wired-remote common rail |

The output side of a PC817-based module presents an open-collector transistor.
When the LED is energized (ESP32 GPIO HIGH), the transistor saturates,
shorting the channel's COM (collector) and NO (emitter) — equivalent to pressing
that button.

## Step 3 — ESP32 power

Two options:

1. **USB wall wart** — plug a USB cable into the ESP32's micro-USB or USB-C
   port, run a 5 V USB power supply. Simplest.
2. **Tap remote 5 V** — the wired remote's cable already carries 5 V from the
   rack unit. Tap into VCC + GND on the remote PCB, run those into the ESP32's
   `VIN` (NOT `3V3` — `VIN` accepts 5 V) and `GND`. Lower cable count.

If you go with option 2, double-check the ESP32 doesn't pull more than the
rack-unit's 5 V regulator can supply (ESP32 peaks at ~250 mA during WiFi TX —
should be fine on most KVM remote 5V rails).

## Step 4 — active-high vs active-low check

After flashing the ESPHome firmware (`esphome/kvm-controller.yaml`), open the
HA Developer Tools and press `button.kvm_port_1`. With a multimeter on the per-
port line and common rail of P1:

- **Active-HIGH module (default in YAML):** line should drop from 4.7 V → ~0 V
  for ~200ms then return to 4.7 V. ✓
- **Active-LOW module:** line stays at 4.7 V (LED never lights). Edit
  `kvm-controller.yaml` to add `inverted: true` under each `output:` entry,
  re-flash.

## Step 5 — full system test

With the rack unit powered on, all 5 servers connected, and the JetKVM
plugged into the rack unit's console port: press each `button.kvm_port_N` from
HA and confirm the JetKVM video flips to the corresponding server. If a port
fails to switch, bump `press_duration` in `kvm-controller.yaml` from `200ms` to
`400ms`.
