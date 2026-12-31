# Ordering the PCB

The carrier board is a Ø39 mm disc that the XIAO module solders onto and that screws into the printed half. Instructions below are written for JLCPCB. Any fab can make the bare board; the U2 rotation in `jlcpcb-cpl.csv` fits JLCPCB's parts library only, so have another assembly house place U2 by its pin-1 dot.

![Board, component side](images/pcb-back.png)

> [!IMPORTANT]
> **Use the Gerbers in this release.** The outline has a USB notch **and three smaller edge notches** (6.8 × 3.8 mm, at 90°, 207° and 320°) that let the board pass the three cap-screw bosses in the cup. A board without all three does not fit the screw-cap halves.

## Pick a board

| | **Standard** | **Budget** |
|---|---|---|
| File | `pcb/carrier-gerber.zip` | `pcb/carrier-xiao-only-gerber.zip` |
| Assembly | Yes — `jlcpcb-bom.csv` + `jlcpcb-cpl.csv` | None. It is a bare board |
| Parts on it | H3LIS331DL ±400 g accelerometer, 2 pull-up resistors, 2 capacitors | Nothing |
| Made for | High-speed RPM readings | Everything except high-speed RPM numbers |
| Cost (estimate, without shipping) | ~$85–105 for 5 boards, two of them assembled | ~$2–10 for 5 |

Both boards are mechanically identical — same outline, same notches, same mounting holes, same battery slot. You can build the budget board now and switch to a standard board later without reprinting anything — you only move the XIAO across (desolder its 14 pads, or use a second XIAO) and re-tape the cell.

![Budget board, front and back](images/pcb-xiao-only.png)

![Standard board, XIAO side (front)](images/pcb-front.png)

**Centred-sensor budget board (option):** `pcb/carrier-xiao-only-centred-sensor-gerber.zip` is the budget board with the XIAO pads and the battery slot moved 1.4 mm towards the USB notch, so that the XIAO's own sensor reads faster spins (see the [README](../README.md#option-centred-sensor-for-budget-builds)). Outline, mounting holes and order options are the same. It goes with the cap from `hardware/stl/5-optional-centred-sensor/`.

> **Don't want to order a PCB at all?** For the budget build there is a third option: print `hardware/stl/3-optional-no-pcb-tray/` and clamp the XIAO to it with two M2 screws instead of soldering. See the assembly guide. The tray and the PCBs share the same outline (notches included) and mounting pattern, so upgrading later just means swapping the whole plate: take the XIAO out of the tray and solder it onto a standard board.

## Fab options

| Option | Value |
|---|---|
| Layers | 2 (the back copper of the budget board is empty on purpose) |
| **Thickness** | **1.0 mm** ⚠️ |
| Dimensions | read from the Gerbers: about 39 × 37.4 mm (a Ø39 mm disc with a USB notch and three edge notches) |
| Surface finish | **Standard board: ENIG** — the factory reflows a 0.5 mm-pitch LGA, which wants a flat finish. Budget board: HASL (lead-free) is fine — everything on it is hand-soldered |
| Quantity | 5 (typical minimum) |
| Copper weight | 1 oz |

**Two settings differ from JLCPCB's presets: the thickness (preset 1.6 mm) and the surface finish (preset OSP).** The yo-yo's mass balance and the space above the XIAO are calculated for 1.0 mm: a 1.6 mm board adds about 1.1 g to the electronics half (which you would have to balance with extra putty) and lifts the XIAO 0.6 mm closer to the cap.

Each Gerber zip carries its drill data in separate files: `carrier-NPTH.drl` (non-plated: the three Ø2.4 mounting holes) and, on the standard board, `carrier-PTH.drl` (plated: the vias). The **3 × 6 mm battery slot** is not in them: it is drawn as a closed shape inside the outline layer (`carrier-Edge_Cuts.gm1`), where JLCPCB wants non-plated slots. Both battery wires pass through it, so **check in the fab's preview that it is there**, a plain cut-out with no copper ring. The edge notches are part of the board outline and need no special instructions. Their inner corners are drawn at R 0.5 mm; the fab's router may leave a larger radius, and anything up to R 1.2 mm still clears the bosses.

## Assembly options (standard board only)

Upload `jlcpcb-bom.csv` as the BOM and `jlcpcb-cpl.csv` as the pick-and-place file. The standard board's Gerber zip includes the bottom solder-paste layer the factory needs for the stencil.

| Part | Value | LCSC |
|---|---|---|
| U2 | H3LIS331DLTR, LGA-16 | **C2655074** |
| R1, R2 | 4.7 kΩ 0402 | C25900 |
| C1, C2 | 100 nF 0402 | C1525 |

- **Assembly side: bottom.** Every machine-placed part is on the back of the board, so this is a single-sided assembly (cheaper and simpler).
- **PCBA type: Standard.** JLCPCB lists C2655074 as *Standard Only*, so the cheaper Economic assembly is not available for this board. Standard assembly has a higher set-up fee and needs edge rails and fiducials, because the line handles boards from 70 × 70 mm: let the fab add them. That, and about $14 per sensor, is where most of the cost comes from (prices checked in December 2026; get a live quote).
- **Rails and tabs:** ask for no break-off tabs inside the USB notch or the three edge notches. If the form offers to remove the rails before shipping, take it (a small extra charge); otherwise see *What arrives*.
- Quantity to assemble: two of the five boards is usually enough, and is the minimum.
- Check stock for C2655074 before ordering — the high-g accelerometer is not a basic part and goes out of stock periodically. If it is unavailable, wait for stock or build the budget version for now. The bare board has no footprint for the sensor, so it cannot be added to a bare board later — upgrading means ordering the standard board.
- **In the placement preview, check U2 — do not skip this.** JLCPCB's library draws this part turned 90° from the convention the board was designed in, so `jlcpcb-cpl.csv` already gives U2 a rotation of **90**. In the bottom-side preview two things must be true: the part's two five-pad rows lie on the board's two five-pad rows (16 lands: five on two opposite sides, three on the other two), and the part's pin-1 mark is at the corner next to the small white dot on the silkscreen. If pin 1 shows at the diagonally opposite corner, change the rotation to 270. If the rows do not match at all, the rotation is off by 90°. This rotation was worked out from JLCPCB's published footprint — if in doubt, tick the fab's *Confirm Parts Placement* option.

The XIAO module and the battery are **not** part of the assembly — you solder those yourself.

## Before you order

Three things you can check yourself before ordering (the first two need a XIAO in hand):

1. **XIAO pin order** — if you already have a XIAO in hand, compare its pin labels against the board's pads (the silkscreen does not label them). Looking at the front with USB pointing toward the wide USB notch, the board expects — left column top→bottom: **D7 D8 D9 D10 3V3 GND 5V**; right column top→bottom: **D6 D5 D4 D3 D2 D1 D0**. That is the standard XIAO pinout turned 180°.
2. **Battery pad alignment** — the slot is placed from Seeed's published pad coordinates: its centre is 4.5 mm right of and 1.2 mm below the XIAO's centre (seen from the front, USB down), 3 × 6 mm. With calipers on your XIAO, check that both battery pads on its underside (about 2.5 × 1.1 mm each) fall inside that window. If a pad overlaps the edge a little the board still works, but keep solder off that part of the pad, or the XIAO will not sit flat.
3. **The outline in the fab's preview** — you should see the wide USB notch, three smaller notches on the board edge (one on each side of the USB notch and one opposite it) and the battery slot near the middle. If one of them is missing, it is not the file from this release, or the fab has not read it properly.

## What arrives

Five boards. If they come with edge rails, snap the rails off and file the stubs flush with the round outline: the cup leaves only about 0.5 mm around the board and 0.4 mm at the three edge notches. One goes in the yo-yo; the others are spares, which is useful because the first hand-soldering attempt at castellated pads does not always go perfectly. On a standard order only the boards you had assembled (two) carry the sensor, so you have one full spare; the three unpopulated ones are good for soldering practice or as budget boards.

Telling front from back: the **front** has the 14 XIAO pads and the words `ANT KEEPOUT`; the **back** has the LiPo corner marks and the board name — `LOOPI v0.6` on the standard board (the assembled ones also carry the sensor and four small parts there), `LOOPI v0.6 budget` on the budget board, `LOOPI v0.6 +1.41` on the centred-sensor budget board. The files inside the zips have the same names, so do not unpack two of them into one folder.
