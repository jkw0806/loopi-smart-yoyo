# LOOPI Smart Yo-Yo

![License: MIT](https://img.shields.io/badge/license-MIT-green)

**LOOPI is an open-source yo-yo made for research, to measure its own spin.**
3D-printed and full-size (Ø56.5 × 46 mm, ~70 g), with a BLE sensor board inside, designed to collect RPM, sleep-time and throw data.

**Made with Anthropic's Claude Opus and Claude Fable**

🌐 [日本語](README.ja.md)

![LOOPI Smart Yo-Yo — closed, and cut in half to show the inside](docs/images/yoyo-overview.png)

---

## Why this exists

A gyroscope cannot read yo-yo RPM. A typical IMU saturates at ±2000 °/s — that is only **333 RPM**, while a normal throw spins at 5,000–8,000 RPM. Most "smart yo-yo" ideas die right there.

This design solves it with two accelerometer-based methods and cross-checks them against each other:

| Method | Principle | Range |
|---|---|---|
| **Frequency (primary)** | While spinning in a vertical plane, gravity appears on the tangential axis as a **sine wave at the rotation frequency**. `RPM = f × 60`. Hardly any centrifugal load falls on that axis, so nothing saturates. | up to ~15,000 RPM |
| **Amplitude (secondary)** | Centrifugal acceleration on the radial axis: `ω = √(a/r)` with the high-g sensor at r = 6.0 mm. | up to ~7,700 RPM |
| **Gyro** | Direct reading, below saturation. | < 333 RPM |

The methods overlap between 60 and 333 RPM, so the firmware can continuously validate the frequency method against the gyro (target: within ±3 %) — a self-check that needs no lab equipment.

## What it is designed to measure

These are the goals the hardware and the firmware spec are built around.

- **Spin speed (RPM)** — live, and peak/average per throw
- **Sleep time** — the classic yo-yo score
- **Throws, catches, binds** — event detection from acceleration spikes
- **Spin decay curve** — how fast your throw loses energy (a proxy for throw quality)

## Specifications

| | |
|---|---|
| Size / weight | Ø56.5 × 46.0 mm, string gap 4.6 mm (responsive variant: 3.0 mm) with 1.2 mm pads, **~70 g** (calculated for the recommended print settings) |
| Shape | Wide butterfly (1A / string-trick profile), steel rim rings (optional) |
| Bearing | **Size C (R188)** 6.35 × 12.7 × 4.76 mm, center-track type recommended |
| Axle | M4 × 14 hex bolt + captive nut — halves screw together like a normal yo-yo |
| Caps | Each closed by **three M2 screws into brass heat-set inserts** |
| MCU | **Seeed XIAO nRF52840 Sense** (nRF52840, BLE 5, USB-C, built-in LiPo charger) |
| Sensors | Built-in LSM6DS3TR-C 6-axis IMU + **H3LIS331DL ±400 g** high-g accelerometer |
| Battery | LiPo 401220 **with protection circuit, 50 mAh or more, and a maximum charge current of 50 mA or more** (the XIAO always charges at 50 mA) → ~12 h streaming, about four months in deep sleep. 21.5 × 12.4 × 4.2 mm including the protection board is the absolute limit |
| Wireless | BLE Nordic UART Service: live RPM at 10 Hz and 24-byte raw frames at 200 Hz, 2M PHY |
| Power switch | None — deep sleep with wake-on-motion |
| LEDs | None added (deliberately: mass, power, and it distracts from play). The XIAO's own small status and charge LEDs sit under the cap |
| Cost | roughly **$145–190** for one standard yo-yo, **$60–95** for the budget build (one of each part, from the BOM; shipping, spares and optional parts extra) |

## How it fits together

![Assembly render](docs/images/yoyo-assembly.png)

![Half section](docs/images/yoyo-section.png)

The sensor board sits on three posts inside one half (the *electronics half*); the LiPo cell is taped to the underside of the board, and a small trough of tungsten putty on the USB side balances it. The other half carries a steel washer that matches the electronics' weight, with a small putty plug for the last gram. A flat steel ring on each rim makes the spin longer; the yo-yo also works without them, about 7 g lighter. The two halves screw together on an M4 axle through a size-C bearing, and each half is closed by a cap.

Each cap is held by three M2 screws. They go into three bosses on the cup wall; the board has three small edge notches so it can pass them.

![Cap screw boss and the edge of the cap, in section](docs/images/cap-structure.png)

## Build options

Three independent choices. Any combination works.

**1. Sensor board**

| | Standard | Budget |
|---|---|---|
| Board | Carrier PCB with H3LIS331DL **factory-assembled** | **Bare** carrier PCB, no components |
| High-speed RPM (hardware range) | ✅ up to ~15,000 | ❌ up to ~2,000 (~3,500 with the [centred sensor](#option-centred-sensor-for-budget-builds)) |
| Sleep time / throws / events / BLE (once firmware exists) | ✅ | ✅ |
| Cost | PCB + assembly, ~$85–105 for 5 boards, two of them assembled (estimate, without shipping) | ~$2–10 for 5 boards |
| Files | [`pcb/carrier-gerber.zip`](pcb/) + BOM/CPL | [`pcb/carrier-xiao-only-gerber.zip`](pcb/) |

Both boards are the same size and mounting pattern, so you can start cheap and swap in the sensor board later without reprinting anything. Order them from the Gerbers in this release: the outline has three edge notches for the cap-screw bosses, and a board without them does not fit.

![The three board options, seen from below](docs/images/board-back.png)

**Zero-PCB option (budget build only):** you can skip ordering a PCB entirely. [`hardware/stl/3-optional-no-pcb-tray/`](hardware/stl/3-optional-no-pcb-tray/) is a printable tray with the same outline and mounting holes as the board; the XIAO drops into a pocket and is held by a printed clamp bar with two M2 screws — the only soldering left is the two battery wires and the two cell joints (the iron also sets the inserts). It works because the budget build has no on-board components to wire up.

**2. Cap screws**

| | Brass inserts (recommended) | Self-tapping |
|---|---|---|
| Thread | Six M2 heat-set inserts, melted in with the soldering iron | The screw cuts its own thread in the plastic |
| Screws | 6 × M2 × 6 countersunk machine screws | 6 × M2 × 6 countersunk self-tapping screws |
| Wear | A metal thread — the cap comes off for every charge | A plastic thread wears with use |
| Extra work | One more step (about fifteen minutes) | None |
| Files | [`hardware/stl/2-body-screw-cap-recommended/`](hardware/stl/2-body-screw-cap-recommended/) | the `self-tapping-option/` subfolder inside it (same caps) |

![Fitting the caps](docs/images/cap-fitting.png)

**3. Response — how the yo-yo comes back**

| | Unresponsive (standard) | Responsive |
|---|---|---|
| String gap | 4.6 mm | 3.0 mm |
| Returns by | **bind** (a technique — it will not return on a tug) | **light tug**, like a classic yo-yo |
| Best for | string tricks, longest sleep times | first yo-yo, learning to throw |
| Halves to print | `half-electronics.stl` + `half-counterweight.stl` | `half-electronics-responsive.stl` + `half-counterweight-responsive.stl` |
| Bearing | concave recommended | **flat**, optionally with thick lube |

Same BOM, same caps, same assembly steps — only the two printed halves differ (the gap face protrudes 0.8 mm more). The gap is fixed by rigid geometry, so one pair of halves cannot do both; converting later means reprinting the two halves and moving the electronics over.

### Option: charge with the cap on

<img src="docs/images/magnetic-charging-cap.png" width="560" alt="The cap with a magnetic connector, and with the charging cable on it">

[`hardware/stl/4-optional-magnetic-charging-cap/`](hardware/stl/4-optional-magnetic-charging-cap/) holds a cap for the electronics half with a magnetic connector in its centre. A magnetic USB cable snaps onto it, so you charge without undoing the three screws. It fits both boards; with the printed tray, use the notched clamp bar from the same folder. It needs three extra bought parts, two more wires on the XIAO and a check of plus and minus with a multimeter, and it only charges: firmware still goes in through the USB-C port. The assembly guide shows how to build it, step by step.

### Option: centred sensor for budget builds

<img src="docs/images/centred-sensor.png" width="560" alt="The XIAO in its usual place, and moved so that its sensor chip is level with the spin axis">

[`hardware/stl/5-optional-centred-sensor/`](hardware/stl/5-optional-centred-sensor/) holds a tray on which the XIAO sits a little closer to the USB side, and the caps that go with it. [`pcb/carrier-xiao-only-centred-sensor-gerber.zip`](pcb/) is a budget board made the same way. The XIAO's own motion sensor then lies on the dashed line in the picture, level with the spin axis, where spinning puts much less load on one of the sensor's axes.

- **Reads faster spins without the high-g sensor:** by calculation, up to about 3,500 RPM instead of about 2,000. A normal throw starts at 5,000–8,000 RPM, so the RPM appears once the yo-yo has slowed down to about 3,500; for the peak you need the standard board.
- **Still the cheap build:** only the tray (or the bare board) and the cap on the electronics side are different. Halves, battery place and screws stay the same.
- **Charging with the cap on** is possible here too: the folder has its own version of the magnetic charging cap.

With the cap off there is less room in front of the port: use a flat USB-C cable whose right-angle plug has a head no thicker than 1.6 mm (BOM item 24). The assembly guide lists the few other differences.

## What's in here

```
hardware/stl/     print these, in folder order
                    1: tolerance coupon (print first)
                    2: body set — recommended screw cap (standard + responsive halves; self-tapping-option/ inside)
                    3: optional no-PCB tray
                    4: optional magnetic charging cap
                    5: optional centred sensor for budget builds (tray and caps)
hardware/step/    STEP files, for CAD viewing or modification (same folders)
pcb/              Gerbers ready to upload, plus BOM/CPL for automated assembly
docs/             assembly, printing, PCB ordering, firmware spec
BOM.xlsx          complete parts list with prices
```

## Getting started

1. **Order the PCB** — upload the Gerber zip, follow [docs/PCB_ORDER.md](docs/PCB_ORDER.md). Board thickness must be set to **1.0 mm**, not the default 1.6 mm. (PCB_ORDER.md lists two optional checks that need a XIAO in hand — order the XIAO first if you want to do them.)
2. **Order parts** — see [BOM.xlsx](BOM.xlsx). Note: the XIAO must be the **standard Sense** without pre-soldered pin headers, not the *Sense Plus* (its battery pads are in a different place and will not line up). The LiPo must have a **protection circuit**, a capacity of **at least 50 mAh**, a maximum charge current of **50 mA or more**, and measure no more than **21.5 × 12.4 × 4.2 mm** including the protection board (some cells sold as 401220 are 22 mm long or thicker than 4.2 mm and do not fit — check the seller's drawing). The inserts are the common short M2 type: **M2 × 3 mm long × 3.5 mm outer Ø**. Also get a **magnetic USB-C tip** (BOM item 19) or a flat right-angle cable (item 24) — see the charging note below.
3. **Print the body** — [docs/PRINTING.md](docs/PRINTING.md). Print the tolerance coupon first; it takes about 40 minutes and tells you whether the bearing post, screw pilots and insert holes suit your printer. Then print one half and check the surface the bearing sits on before you print the other.
4. **Assemble** — [docs/ASSEMBLY_GUIDE.pdf](docs/ASSEMBLY_GUIDE.pdf), a 14-step illustrated guide drawn from the design files ([日本語版](docs/ASSEMBLY_GUIDE.ja.pdf)). Soldering: the XIAO's castellated pads (PCB builds only), two battery wires, and two insulated cell joints. Six inserts melted in with the same iron. Screws: three for the board, three for each cap.
5. **Flash firmware** — the first flash happens at Step 6 of the guide, before the board goes into the yo-yo. No firmware is written yet. [docs/FIRMWARE_SPEC.md](docs/FIRMWARE_SPEC.md) is a complete implementation spec: hand it to an AI coding assistant, or write it yourself.

> [!IMPORTANT]
> **Charging after assembly — use a magnetic USB-C tip or a flat right-angle cable.** Once the board is screwed into the yo-yo, a normal USB-C plug can't be pushed into the XIAO's port: it needs 6.65 mm of straight travel plus its own body length, and there is only about 11 mm between the port and the cup wall. A small magnetic tip (BOM item 19) stays in the port permanently; take the cap off (three screws) and snap an L-shaped magnetic cable onto it to charge or flash (the kind whose cable points up out of the cup; see the BOM for the size limit). A flat USB-C cable with an up/down right-angle plug does the same without a tip, if its head is no thicker than 3 mm (BOM item 24; centred-sensor option: 1.6 mm). Without either you can still charge by unscrewing the board and lifting it out — every time.

## Firmware

This repository is hardware only.

[docs/FIRMWARE_SPEC.md](docs/FIRMWARE_SPEC.md) specifies everything an implementation needs: pin assignments, I²C addresses and register setup, the byte layout of the BLE messages, sensor axis orientation (including the sign flips that follow from mounting the high-g chip on the back of the board), sample rates, and the sleep/wake state machine. It is written to be handed directly to a code-generating assistant.

## Safety

- This yo-yo contains a **lithium polymer cell**. Physical damage to a LiPo can cause fire. Use only a cell **with a protection circuit** — the XIAO charges the cell but cannot protect it from over-discharge or a short. Do not use a swollen, punctured, or dented cell, do not charge unattended, and fix the cell in place as described in the assembly guide so it cannot move on impact.
- Charge only through the XIAO's USB-C port (via the magnetic tip or a flat right-angle cable once assembled) or through the optional magnetic charging cap. Do not apply external voltage to the battery pads.

## License

MIT for everything in this repository — see [LICENSE](LICENSE). Use it, sell it, modify it; just keep the copyright notice.
