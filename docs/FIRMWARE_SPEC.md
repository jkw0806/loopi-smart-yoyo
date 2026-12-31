# Firmware specification

**No firmware exists yet.** This document is a complete implementation spec — enough to write it yourself, or to hand to an AI coding assistant as a single prompt.

Everything here comes from datasheets and the board design. ⚠️ marks the points that are easy to get wrong.

---

## 1. Target

| | |
|---|---|
| Board | Seeed XIAO nRF52840 **Sense** |
| Toolchain | Arduino with "Seeed nRF52 Boards" (not the mbed package), or Zephyr / nRF Connect SDK |
| BLE stack | Adafruit Bluefruit (bundled with the Seeed core) or equivalent |
| Flashing | USB-C, double-tap reset for the bootloader. No programmer needed. Do the first flash before the board is mounted; afterwards the port is only reachable through a data-capable magnetic USB-C tip (BOM item 19), a flat right-angle USB-C cable (BOM item 24) or by lifting the board out |

## 2. Buses and pins

| Signal | Pin | Notes |
|---|---|---|
| I²C SDA | **D4** | External bus (`Wire`) — H3LIS331DL only |
| I²C SCL | **D5** | 400 kHz. Pull-ups are on the carrier board (4.7 kΩ) |
| H3LIS INT1 | **D2** | Data-ready from the high-g sensor, once `CTRL_REG3` is set (section 3). Not a wake-up source |
| Built-in IMU power | **P1.08** | ⚠️ Must be driven **HIGH**, then wait 20 ms, before the on-board LSM6DS3TR-C responds. This trips up most first attempts |
| Built-in IMU interrupt | **P0.11** | Used for wake-on-motion |
| Battery voltage | **P0.31** (analog) | ⚠️ Cell voltage = pin voltage × 1510 / 510. The divider is switched on by **P0.14**, active LOW. The Seeed core drives P0.14 HIGH before `setup()` runs, so make `digitalWrite(VBAT_ENABLE, LOW)` the first line of `setup()` and leave it LOW (it costs about 2.5 µA). **Never drive P0.14 HIGH while USB power is present** — it can over-voltage P0.31. Read it with a 40 µs sampling time (`analogSampleTime(40)`); with the core's default 3 µs this divider reads up to 10 % low. Calibrate against a multimeter |
| Charge current | **P0.13** | ⚠️ Leave it alone: a plain input with no pull-up or pull-down (what the Seeed core sets) = **50 mA**. Never drive it. LOW selects 100 mA, which is **above 1C for the 50–65 mAh cell** this yo-yo uses. HIGH **stops charging** and wastes about 0.6 mA, even in deep sleep. Some example code writes HIGH here — do not copy it |

P-numbers are the chip's own; the Arduino core numbers its pins differently. There, use the names in the board's `variant.h`: `PIN_LSM6DS3TR_C_POWER` (P1.08), `PIN_LSM6DS3TR_C_INT1` (P0.11), `PIN_VBAT` (P0.31) and so on.

The two sensors are on **different I²C buses**:

| Device | Address | Where |
|---|---|---|
| LSM6DS3TR-C (6-axis IMU) | `0x6A` | On the XIAO module, on its **internal** I²C bus (`Wire1` in the Seeed nRF52 Arduino core — Seeed's LSM6DS3 library already uses it on the Sense). Power it with P1.08 first |
| H3LIS331DL (±400 g) | `0x18` | On the carrier board (standard build only), on the **external** bus D4/D5 (`Wire`) with the carrier's 4.7 kΩ pull-ups |

Run both buses at 400 kHz. Call `setClock(400000)` on `Wire` and `Wire1` *after* the sensor library's `begin()`, which sets the bus back to 100 kHz — too slow to read the high-g sensor 1000 times a second next to the IMU.

On the budget board the H3LIS is absent. The firmware must detect this (read `WHO_AM_I`, expect `0x32`) and continue with zeros in those fields rather than hanging.

## 3. Sensor configuration

### H3LIS331DL — high-g accelerometer

| Register | Value | Meaning |
|---|---|---|
| `WHO_AM_I` (0x0F) | reads `0x32` | Presence check |
| `CTRL_REG1` (0x20) | `0x3F` | Normal power mode, **1000 Hz ODR**, X/Y/Z enabled |
| `CTRL_REG3` (0x22) | `0x02` | Data-ready on INT1, active high. Without it D2 never moves |
| `CTRL_REG4` (0x23) | `0xB0` | Block data update on, **±400 g** full scale |
| Output | `0x28`–`0x2D` | Set bit 7 of the sub-address (`0xA8`) for auto-increment burst reads |

Output is **12-bit, left-justified** in a 16-bit word. To get g: `g = (raw >> 4) × 0.195`.

The data-ready line stays high until all six output bytes are read. Read them once right after setup, and wait for the next edge with a timeout, so that one missed edge cannot stop the firmware.

⚠️ The chip has no FIFO. Read each sample at once, in a task of its own with the highest priority; the FFT and the radio belong in other tasks. Lost samples give a wrong RPM that still passes step 4 of Method A.

### LSM6DS3TR-C — built-in 6-axis IMU

| Register | Value | Meaning |
|---|---|---|
| `WHO_AM_I` (0x0F) | reads `0x6A` | Presence check |
| `CTRL1_XL` (0x10) | `0x64` | Accelerometer 416 Hz, ±16 g |
| `CTRL2_G` (0x11) | `0x6C` | Gyroscope 416 Hz, ±2000 dps |
| Output | gyro `0x22`–`0x27`, accel `0x28`–`0x2D` | |

Scale factors: accel `g = raw × 0.000488`, gyro `dps = raw × 0.070`.

The chip lies flat on the XIAO, so its **Z axis is the spin axis**: gyro Z is the spin rate. Its **X axis** runs along the XIAO, from the USB port towards the antenna (board +Y); its Y axis runs across it (board −X). The settings for sleep and wake-on-motion are in section 7.

## 4. Axis orientation — read this carefully

The board's Z axis is the **spin axis**. The high-g sensor sits at radius **r = 6.0 mm** from the spin axis, on the −X side of the board, rotated 0°, so in board coordinates:

- sensor **X → radial** (points along the radius)
- sensor **Y → tangential** (the direction of travel)
- sensor **Z → spin axis**

⚠️ **The sensor is mounted on the back of the board**, which physically rotates it 180° about the board's Y axis. The expected transform is therefore:

```
radial      = −h_x
tangential  = +h_y
axial       = −h_z
```

The three results point along the board's axes: `radial` along +X (from the sensor towards the spin axis), `tangential` along +Y (away from the USB connector), `axial` along +Z (towards the cap).

**Check this once per board before trusting the signs.** Hold the board still in six positions: +X straight up, then straight down, and the same for +Y and +Z. Average at least 100 samples in each. For the axis under test, half the difference (up minus down) must be about **+1 g**, and half the sum is that axis's zero offset.

One reading per axis is not enough. The sensor's zero offset is typically ±1 g, as large as gravity itself, and a single sample is noisy by about 0.5 g. Store the three offsets in the nRF52840's own flash and subtract them before Method B.

As a second check, `radial` must be large and positive in every spin above about 1,000 RPM. If it is negative, flip its sign.

Put the three signs in named constants at the top of the file so they are trivial to flip.

## 5. RPM measurement

A gyroscope saturates at ±2000 °/s = 333 RPM, so RPM above that must be derived from the accelerometers.

### Method A — gravity modulation (primary)

While the yo-yo spins in a vertical plane, gravity appears on the **tangential** axis as a ±1 g sine wave at exactly the rotation frequency. The axis carries almost no centrifugal load, so it never saturates.

```
RPM = f_modulation × 60
```

⚠️ **Remove the offset first.** "Almost no load" is still more than the signal. If the chip sits 1° off, or 0.1 mm to the side, about 7 g of centrifugal load leaks into this axis at 8,000 RPM, and the sensor's own zero offset comes on top. The ±1 g sine then never crosses zero, and a plain zero-crossing counter reports 0 RPM.

**From about 1,000 RPM up — high-g sensor.** Every 100 ms:

1. Take the last 256 samples of `tangential` (about 0.26 s) and subtract their mean. Time them with the nRF52840's clock and use that sample rate, not the nominal 1000 Hz: the sensor's own clock can be 10 % off, and the RPM would be off by as much.
2. Apply a Hann window, zero-pad to 2048 points and take the FFT.
3. Find the highest peak of the magnitude spectrum. Look only within ±35 % of Method B's result over the same samples; once `radial` is above 380 g, look between 110 and 260 Hz instead. A maximum at the edge of that range is not a peak. Interpolate between the bins.
4. Accept it if it is at least 4 times the median of the whole magnitude spectrum. Otherwise Method A is not valid at this moment (for example in a horizontal trick): use Method B, or report no valid RPM while `radial` is above 380 g.

Simulated with 2° of misalignment, sensor offset, datasheet noise and a slowing spin, this stays within 3 % from 1,000 to 15,000 RPM.

**Below about 1,000 RPM — built-in IMU.** Use the same steps on the IMU's accelerometer (nominally 416 Hz). At 0.488 mg per LSB it is far cleaner than the high-g sensor's 195 mg. Use its **X axis**: measured along X the sensor lies 1–3 mm from the spin axis (up to about 1 mm on the centred-sensor board and tray), measured along Y about 4.6 mm, so Y reaches full scale first. Method B is no guide at this speed: below 333 RPM search the whole spectrum, and once gyro Z is at full scale look only above 5 Hz. A wobbling yo-yo shows a second peak at about 0.15 times the spin rate, and it can be the higher one. Make the window at least three turns long (3 s at 60 RPM), and hand over to the high-g sensor before the accelerometer reaches its ±16 g limit.

**Budget board — built-in IMU all the way.** There is no other sensor to hand over to, and no Method B. By calculation X stays inside ±16 g up to about 2,000 RPM, and up to about 3,500 RPM on the centred-sensor board and tray. Once Y is at full scale in more than half of the window (from about 1,700 RPM), look only above 20 Hz, to stay clear of the wobble peak. A hard hit on the string puts only a few Y samples at full scale: keep the 5 Hz limit then. `rpm` is not valid while the window holds an X sample at full scale. Test the raw count for this (beyond ±32,000): in g the output ends at 15.99, so a test for 16 g never fires. If X still reaches full scale one second after the start of the spin, the throw was too fast for this sensor: send 0 for its `peak_rpm`, `avg_rpm` and `decay`. The jerk of a throw or a catch reaches full scale too, but only for a moment.

⚠️ **Do not smooth by averaging neighbouring samples.** The mean of 4 samples at 1000 Hz cancels 250 Hz completely, and that is 15,000 RPM. Zero-crossing is fine only after a band-pass centred on the current estimate.

⚠️ **Sample rate matters.** Run the detection on the yo-yo at the full 1000 Hz. In the 200 Hz raw stream everything above **6,000 RPM** folds back and looks slower than it is: 8,000 RPM reads as 4,000. The connected host gets the finished number in the live message (section 6).

This method is independent of mounting radius, so with the timed sample rate it needs no calibration.

### Method B — centrifugal amplitude (secondary)

The **radial** axis carries a DC term:

```
ω = √(a_radial / r),  r = 0.0060 m
RPM = ω × 60 / 2π
```

Subtract the stored zero offset of `radial` first (section 4): an uncorrected ±1 g is an error of about ±8 % at 1,000 RPM.

At ±400 g full scale this saturates near **7,700 RPM**. At the low end the signal is tiny: at 333 RPM the radial term is only 0.75 g, under 4 LSB. Treat Method B as usable from roughly **1,000 RPM** (about 6.7 g, ~34 LSB) upward. Use it as a cross-check and as a fallback for horizontal tricks, where the gravity modulation amplitude shrinks.

You can self-calibrate `r` whenever both methods are valid at once: `r = a_radial / ω²`.

### Gyroscope

Below 333 RPM, read the gyro directly. It is the accurate reference in that range.

### Built-in quality check

Between **60 and 333 RPM** Method A and the gyro are both valid (Method B is not — its signal is only a few LSB there). Continuously compare Method A against the gyro averaged over the same window; they should agree within **±3 %**. Report the disagreement in the live message (section 6) — this is the project's substitute for lab equipment.

## 6. BLE protocol

Advertise with the device name **`LOOPI`** — that is the name a Bluetooth scan shows.

Nordic UART Service:

| | UUID |
|---|---|
| Service | `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` |
| RX (write, host → device) | `6E400002-B5A3-F393-E0A9-E50E24DCCA9E` |
| TX (notify, device → host) | `6E400003-B5A3-F393-E0A9-E50E24DCCA9E` |

Request **2M PHY**, **MTU 247**, and a connection interval of 15–30 ms. With Bluefruit, call `configPrphBandwidth(BANDWIDTH_MAX)` before `begin()`; otherwise the MTU stays at 23 and the raw frame does not fit. NUS works with nRF Connect out of the box, which makes bring-up much easier than a custom GATT profile.

**Radio margin.** The LiPo is taped under the board and covers most of the XIAO's antenna end (the cell's foil sits about 2.5 mm below the antenna). Expect several dB less range than a bare XIAO. Recommended defaults: transmit at **+8 dBm** while connected, and if RSSI stays below about −80 dBm, request the **1M PHY** instead of 2M (about 3 dB more sensitivity; 5 KB/s fits easily).

### Messages

Each notification on TX is one complete message. The receiver tells them apart by their **length**:

| Length | Message | Sent |
|---|---|---|
| 24 bytes | Raw frame | 200 times a second while the raw stream is on (on by default after connecting) |
| 16 bytes | Live values | 10 times a second while connected |
| 18 bytes | Throw summary | Once after each throw, if a host is connected |

All multi-byte values are **little-endian** (native to the nRF52 and to the host platforms). A 24-byte message needs an ATT MTU of at least 27: wait for the MTU exchange before sending, and never split a message or join two.

### Raw frame — 24 bytes

| Offset | Size | Field | Type | Scale |
|---|---|---|---|---|
| 0 | 2 | `seq` | uint16 | Increments per frame, wraps |
| 2 | 4 | `t_us` | uint32 | Microseconds since boot, wraps |
| 6 | 2 | `h_x` | int16 | H3LIS raw, `(v >> 4) × 0.195` g |
| 8 | 2 | `h_y` | int16 | " |
| 10 | 2 | `h_z` | int16 | " |
| 12 | 2 | `a_x` | int16 | LSM6DS3 accel, `v × 0.000488` g |
| 14 | 2 | `a_y` | int16 | " |
| 16 | 2 | `a_z` | int16 | " |
| 18 | 2 | `g_x` | int16 | LSM6DS3 gyro, `v × 0.070` dps |
| 20 | 2 | `g_y` | int16 | " |
| 22 | 2 | `g_z` | int16 | " |

Values are **raw sensor counts** — apply the scale on the host, not on the device, so a firmware change never silently changes the meaning of stored data.

If the H3LIS is absent (budget board), send zeros for `h_*`.

### Live values — 16 bytes

The finished values, already worked out on the yo-yo.

| Offset | Size | Field | Type | Meaning |
|---|---|---|---|---|
| 0 | 1 | `type` | uint8 | Always 1 |
| 1 | 1 | `flags` | uint8 | Bit 0 spinning, bit 1 `rpm` valid, bit 2 low battery, bit 3 high-g sensor present |
| 2 | 2 | `rpm` | uint16 | Spin speed in RPM, 0 if not valid |
| 4 | 4 | `t_us` | uint32 | Same clock as the raw frame |
| 8 | 2 | `spin_time` | uint16 | Sleep time of the current or last spin, in 0.1 s |
| 10 | 2 | `peak_rpm` | uint16 | Highest RPM of that spin |
| 12 | 2 | `battery_mv` | uint16 | Cell voltage in mV |
| 14 | 1 | `method` | uint8 | Where `rpm` comes from: 0 none, 1 gyro, 2 Method A, 3 Method B |
| 15 | 1 | `check` | int8 | Method A against the gyro, in 0.1 %, limited to ±127. −128 = no comparison at the moment |

### Throw summary — 18 bytes

| Offset | Size | Field | Type | Meaning |
|---|---|---|---|---|
| 0 | 1 | `type` | uint8 | Always 2 |
| 1 | 1 | `flags` | uint8 | Bit 0: ended with a bind or catch |
| 2 | 2 | `peak_rpm` | uint16 | RPM |
| 4 | 4 | `t_us` | uint32 | Start of the spin, same clock as the raw frame |
| 8 | 2 | `avg_rpm` | uint16 | RPM |
| 10 | 2 | `sleep_time` | uint16 | Length of the spin, in 0.1 s |
| 12 | 2 | `decay` | uint16 | Time constant of the slow-down, in 0.1 s: `sleep_time` / ln(`peak_rpm` / last valid RPM of the spin). 0 = unknown |
| 14 | 2 | `straightness` | uint16 | 0–1000, 1000 = the spin axis does not move |
| 16 | 2 | `events` | uint16 | Number of acceleration spikes between the start and the end of the spin |

### Commands

One byte written to RX: `0x01` switches the raw stream on, `0x02` switches it off. Ignore everything else.

Raw stream and live values together are about 5 KB/s, comfortably within a 2M-PHY connection.

## 7. State machine

```
DEEP_SLEEP ──(motion)──▶ STANDBY
STANDBY ──(spin, three taps, or a host connects)──▶ ACTIVE
STANDBY ──(none of these within 10 s)──▶ DEEP_SLEEP
ACTIVE ──(no spin for 60 s, or for 10 min with a host connected)──▶ DEEP_SLEEP
```

**STANDBY** keeps the high-g sensor and the gyro off, runs only the IMU's accelerometer (416 Hz) and advertises about once a second. Here a spin is an in-plane acceleration above about 4 g that lasts for 0.3 s. Without this state every bump in a bag would start full operation and empty the cell within a day.

**ACTIVE** runs both sensors with the settings of section 3, keeps advertising while no host is connected, and draws about 3–4 mA, giving 12+ hours per charge on a 50 mAh cell. That needs the nRF52840's DC/DC converter, which the Seeed core leaves off: call `sd_power_dcdc_mode_set(NRF_POWER_DCDC_ENABLE)` after `Bluefruit.begin()`.

There is no power switch and no added LED, by design (the XIAO's own small status and charge LEDs remain under the cap).

### Before every deep sleep

The 3.3 V rail stays on in deep sleep, so everything on it must be put to sleep by name:

1. **High-g sensor off:** `CTRL_REG1` = `0x00`. ⚠️ Left running it draws 370 µA and empties a 50 mAh cell in about **five days**.
2. **IMU to low power:** `CTRL2_G` = `0x00` (gyro off), `CTRL6_C` (0x15) = `0x10` (allows the low-power mode), `CTRL1_XL` = `0x14` (accelerometer 12.5 Hz, ±16 g). That leaves 9 µA. Keep P1.08 HIGH — the nRF52840 holds its outputs in System OFF.
3. **Wake-on-motion:** `WAKE_UP_THS` (0x5B) = `0x02` (0.5 g), `WAKE_UP_DUR` (0x5C) = `0x00`, `TAP_CFG` (0x58) = `0x80`, wait 200 ms, then `MD1_CFG` (0x5E) = `0x20`. INT1 then goes high on a shake or a throw. Without the wait, the filter's first output is half of gravity and wakes the yo-yo at once. Raise the threshold if it wakes too easily.
4. **QSPI flash off:** the firmware does not use it, but it draws 18 µA in standby. Send it `0xB9` (deep power-down), then switch the QSPI peripheral off. The flash then stays asleep, even after a wake-up: if the QSPI peripheral times out here later, that is normal.
5. **Pins:** P0.14 stays LOW, P0.13 stays an input, SDA and SCL are released, and the three LED pins stay HIGH (off). Call `Bluefruit.autoConnLed(false)` at start-up; otherwise Bluefruit leaves the blue LED lit (0.3 mA).
6. Enter **System OFF** with P0.11 as the wake-up pin (sense high).

Waking up from System OFF is a reset: `setup()` runs from the start. Write all sensor registers again.

Done this way deep sleep comes to about **15–20 µA**, roughly four months on a 50 mAh cell.

**Low-battery cut-off.** Read the cell voltage when waking and every few seconds while active. Below about **3.3 V**, stop the raw stream, send the low-battery flag in one last live message, and return to deep sleep. Below about 3.1 V, if no USB power is present, sleep without the wake-up pin: USB power wakes the nRF52840 by itself. In deep sleep no firmware runs, so in storage only the cell's own protection circuit stops the discharge.

There is no pairing: a host can connect whenever the yo-yo advertises. Three sharp taps, detected by the IMU, start ACTIVE, which leaves 60 s instead of 10 s to connect. The cap's pinhole exposes the XIAO's reset button as a last resort.

## 8. Event detection (v1 scope)

Keep the first version to five well-defined events rather than attempting trick classification:

1. **Throw** — large acceleration spike followed by sustained spin
2. **Spin start / end** — gyro Z passes ±2000 dps on the way up / down; the interval is **sleep time**
3. **Bind / catch** — deceleration spike returning to rest
4. **Peak and average RPM** per throw
5. **Straightness score** — from the off-axis gyro components after subtracting their running mean (a chip sitting 1° off adds a constant 520 dps at 5,000 RPM), i.e. how much the spin axis moves

Named trick recognition needs a labeled dataset and belongs to a later version.

## 9. Suggested build order

1. Blink / serial hello — confirm toolchain and USB flashing
2. I²C scan on both buses — `0x6A` on the internal bus (`Wire1`; power the IMU with P1.08 first), and `0x18` on the external D4/D5 bus on the standard board
3. Print raw values from both sensors; **do the six-position test (section 4), fix the axis signs and store the offsets**
4. NUS advertising + a fixed 24-byte test frame at 200 Hz; verify with nRF Connect
5. Real sensor data in the frame; plot it to verify
6. On-device frequency-method RPM at 1 kHz; cross-check against the gyro in the 60–333 RPM band; send the result in the live message
7. Wake-on-motion, standby and deep sleep. Measure the sleep current: about 400 µA means the high-g sensor is still running
8. Event detection and the throw summary

Steps 1–5 can be done on a desk before the yo-yo is assembled — with the XIAO soldered to its carrier board, so the high-g sensor is on the bus (a bare XIAO covers everything except the `0x18` device).
