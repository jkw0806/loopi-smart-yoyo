# Printing guide

## What to print

| File | Qty | Notes |
|---|---|---|
| `hardware/stl/1-coupon-print-first/tolerance-coupon.stl` | 1 | **Print this first.** About 40 min; tells you whether the bearing post, screw pilots and insert holes fit your printer |
| `hardware/stl/2-body-screw-cap-recommended/half-electronics.stl` | 1 | The half that holds the board and battery. **Print one half first and check its [bearing shoulder](#orientation)** before you print the other |
| `hardware/stl/2-body-screw-cap-recommended/half-counterweight.stl` | 1 | The half with the steel washer |
| `hardware/stl/2-body-screw-cap-recommended/cap-electronics.stl` | 1 | Closes the electronics half. It has a port-shaped mark and a pin hole for the reset button |
| `hardware/stl/2-body-screw-cap-recommended/cap-counterweight.stl` | 1 | Closes the counterweight half. Plain |
| `hardware/stl/2-body-screw-cap-recommended/putty-plug.stl` | 1 | A small cup that goes into the tube of the counterweight half |

Options:

| Option | What to print instead |
|---|---|
| **Responsive** (narrow 3.0 mm gap, returns on a tug) | `half-electronics-responsive.stl` + `half-counterweight-responsive.stl` instead of the two standard halves |
| **Self-tapping cap screws** (no brass inserts) | The two halves from `2-body-screw-cap-recommended/self-tapping-option/` (`…-selftap.stl`; responsive versions are there too). Same caps, same plug |
| **No-PCB tray** (budget build without ordering a board) | In addition, print `3-optional-no-pcb-tray/tray.stl` and `clamp-bar.stl` |
| **Charging with the cap on** (magnetic connector) | `4-optional-magnetic-charging-cap/cap-magnetic.stl` instead of `cap-electronics.stl`, plus `connector-clip.stl`. With the printed tray also `clamp-bar-notched.stl` instead of `clamp-bar.stl`. The assembly guide shows how to build it |
| **Centred sensor** (budget builds: the XIAO's own sensor reads faster spins) | From `5-optional-centred-sensor/`: `cap-electronics-centred-sensor.stl` instead of `cap-electronics.stl` and, for the no-PCB build, `tray-centred-sensor.stl` instead of `tray.stl` (same `clamp-bar.stl`). The tray has 1.84 engraved on top, the distance in mm that the XIAO pocket has moved. With a PCB: order the centred-sensor board ([PCB_ORDER.md](PCB_ORDER.md)). For charging with the cap on: `cap-magnetic-centred-sensor.stl` instead of `cap-magnetic.stl` |

The two gap widths cannot be mixed or converted later: the gap is set by the rigid gap face, so switching means reprinting the two halves.

## Material

Use **PETG, nylon, or ABS**. PETG is the reference material — all mass calculations assume PETG at 1.27 g/cm³. Nylon is the toughest of the three; ABS needs an enclosure. Both shrink more than PETG, enough to spoil the fit of the steel rings and the board, so [measure and compensate the shrinkage](#abs-and-nylon-compensate-the-shrinkage-first) on the coupon before printing the halves. Print the tray and the clamp bar in PETG whatever the halves are made of.

All three are ductile, which this design depends on: the M2 board screws cut their own thread in the printed posts, and the bearing post carries a steady preload. Brittle materials — PLA, standard resin — crack at the screw posts, and PLA also creeps under the bearing preload over time.

If you use a different material, the weight will shift. Correct it with rim ring thickness, not by changing the model.

## Orientation

**Print the halves gap-face down** — the flat face with the bearing post and the response pad recess faces the build plate, so the spin axis is vertical (parallel to the printer's Z axis).

This matters more than anything else in this document. Every circle in the part then prints as a true circle in the XY plane, which is what gives you concentricity. Concentricity is roughly 90 % of whether the finished yo-yo vibrates.

One consequence of this orientation: the bearing post stands 2.2 mm proud of the bearing shoulder, so the post's free end is what touches the bed and the flat gap face rides about **2.3 mm above the plate** (responsive halves: about 1.5 mm). The gap face and the curved underside therefore **need supports, from the build plate only**.

Two precision surfaces sit in that zone, so treat them carefully:

- **Bearing shoulder** — the 1 mm-wide ring around the post that the bearing's inner race seats against. It ends at Ø8.4, the edge of the inner race, so that it cannot rub on the bearing's shield. Put a **support blocker** over a circle of about Ø10 mm around the post, so no supports grow under the post or its shoulder. That narrow ring prints 1 mm out into the air. It should stay flat; to be sure, **print one half first and look at it before you print the other**: the ring must be flat, and the bearing must go down onto it by hand without rocking. Scrape off a loose strand or a small sag with a knife. Two settings matter: good part cooling, and **variable-width walls (Arachne) with the inner walls first**, so that the ring grows outwards from the post. With classic walls its outer loops start in mid-air. If it still sags badly, slow the overhangs down and print that half again.
- **Pad recess** — supports do touch it. Scrape or lightly sand the recess floor flat before sticking the pads on.

The post's free end is the first layer, so elephant's foot can flare it exactly where the bearing slides on. Its edge has a small chamfer (0.3 mm) to make room for that. Use about 0.1 mm of elephant-foot compensation as well, no more: it also makes the ring that holds the part to the bed thinner. Deburr the tip, inside and outside, if the bearing or the bolt will not start. (The coupon prints its posts the other way up — tip on top — so it tells you the post diameter but nothing about this flare or the shoulder.) Do not let the slicer grow supports anywhere else on the part.

**Use a brim.** The post's tip is the only part of a half that touches the bed, a ring of about 12 mm². Everything else stands on supports. Give the model a 3–5 mm brim, let the supports have one too, and print the first layer slowly. Cut the brim off the post afterwards and deburr the edge, because the bearing slides over it.

**Smooth the gap face and the curved flank** where the supports sat: the string runs there. A narrow flat sanding stick laid beside the post does it; keep off the shoulder.

**Nothing inside the cup needs support.** The three cap-screw bosses on the cup wall, and the balance pad and the tube in the counterweight half, have 45° undersides. The board posts, the putty trough and the raised ring stand on the cup floor.

![Print orientation for every part](images/print-orientation.png)

| Part | Orientation | Supports |
|---|---|---|
| Halves | Gap face down, bearing post on the bed | Build plate only, overhang threshold 45° — under the gap face and the curved underside out to about r = 24 mm, with a support blocker around the bearing post. Nowhere inside the cup |
| Caps, all versions | As saved in the STL: flat underside on the bed, countersinks up | None. The caps for the electronics half have a shallow recess in the underside; its ceiling is a 4.6 mm bridge |
| Putty plug | As saved in the STL: closed end down | None |
| Connector clip (folder 4, optional) | As saved in the STL: flat on the bed | None. The clip is only two layers thick: print a spare |
| Tray (no-PCB build), both versions | Screw bosses down — the plate then sits 2.3 mm above the bed | Build plate only, under the plate; 3 mm brim on the two bosses. The two small lips over the XIAO pocket have 45° undersides and need no support. **Scrape the underside of the plate until no sharp point is left**: the cell lies against it with only a layer of tape between. Try the bare XIAO in the tray before you solder its wires; if it will not lie flat, scrape the pocket wall at the antenna end (centred-sensor tray: the two posts at the USB end instead, because that wall sets the sensor's place) |
| Clamp bar, both versions | As modelled, flat ends down | None — the arch is a 15 mm bridge. A strip of paper must still pass between the arch and the metal shield of the XIAO |
| Coupon | Flat | None |

## Slicer settings

| Region (heights are measured up from the build plate) | Layer height | Infill |
|---|---|---|
| Bottom ~5 mm: bearing post and shoulder, gap face, response pad recess | **0.1 mm** | **100 %** |
| Everything inside a Ø43 mm cylinder, from the cup floor (about 7 mm) to the top: cap-screw bosses, board posts, raised ring, tube, balance pad and the wall behind them | 0.2 mm | **100 %** — see *Two round modifiers* below |
| Everything inside a Ø26 mm cylinder below that: the hub round the axle | 0.1 mm, from 5 mm up 0.2 mm | **100 %** — the same |
| Tray and clamp bar (no-PCB build) | **0.1 mm** — their fit depends on steps of 0.1–0.2 mm | 100 % |
| Everything else | 0.2 mm | **10–15 %** |

If your slicer supports height ranges or modifier volumes, apply the fine settings to the bottom band only. If not, print the whole half at 0.1 mm with 6 top and **30 bottom** layers: it takes longer and makes each half 1.5–3 g heavier, but the hub round the axle comes out solid where it carries the load.

**Two round modifiers.** In both halves, add two plain cylinders as modifiers with 100 % infill, centred on the half: **Ø43 mm** from about 7 mm above the build plate (the cup floor) to the top, and **Ø26 mm** from the build plate up to the same height. The first makes the screw bosses, the board posts and the washer's ring solid, together with the cup wall behind them; the second does the same for the hub round the axle, which carries the most. Otherwise they would be sparse infill inside. Being round, the cylinders cannot put the half out of balance. Do not use a box over a single boss: it would add weight on one side. If your slicer has no modifiers, print the halves with 4+ walls, put 0.1 g more putty in the trough (assembly guide, Step 9; not needed with the 30 bottom layers above) and expect to correct more in the balance check (Step 14).

Other settings:

- **First layer**: 0.2 mm on every part, then the layer height above. All heights in the model are set for that
- **Seam position**: aligned, not random. The outline of the post *is* the bearing seat, so its seam always lies there: take that one line off with fine sandpaper before you fit the bearing, or it will sit crooked
- Walls: 3 perimeters (0.4 mm nozzle), inner walls first, **wall generator Arachne** (variable width). PrusaSlicer uses it by default; in Bambu Studio and OrcaSlicer switch it on. The bearing shoulder needs it (see Orientation), and so does the rim outside each screw-head pocket of the caps, only 0.4 mm thick: if the slicer leaves that out you see a small gap, but the screw holds just the same. Top and bottom skins 0.6 mm thick (3 layers at 0.2 mm, 6 layers at 0.1 mm)
- **Weight check**: with these settings a bare electronics half weighs about 16 g, a counterweight half about 17 g and a cap about 3 g, and the finished yo-yo about 70 g (calculated by slicing the STL files). More infill or walls adds up quickly: 20 % infill gives about 73 g, 40 % about 79 g
- Brim: 3–5 mm on the halves and on their supports (see Orientation above)
- Supports: **build-plate-only**, overhang threshold 45° — under the gap face of the halves and under the tray's plate (see Orientation above). Nowhere else. Caps, coupon and clamp bar need none
- Slow down for the bottom ~5 mm — that band contains the bearing seat

## Tolerance coupon

![Tolerance coupon](images/tolerance-coupon.png)

The coupon tests six fits. Print it flat, without supports, in the same filament and with the same slicer profile as the halves (0.2 mm layers are fine here), test it with your actual hardware, and note which one fits.

Small notches count 0 / 1 / 2. For the three posts they are cut into the long front edge of the plate; for the screw pilots, into the plate just behind each boss; for the insert holes, into the short end edge beside each boss. In both rows of bosses the smallest hole is the one nearest the front edge. The test bosses have the same wall thickness as the real ones (Ø5.0 around the screw pilots, 1.4 mm around the insert holes).

| Feature | Variants on the coupon | What "correct" feels like |
|---|---|---|
| **Bearing seat post** | Ø6.35 / 6.25 / 6.15 (marked with 0/1/2 notches) | The bearing pushes on by hand and has no wobble. If you need pliers it is too big; if it drops on it is too small |
| Hole through each post | Ø4.2 | The M4 bolt slides through. If it binds, cut off the thin lip of the first layer or turn a 4 mm drill through it by hand, and do the same in both halves |
| Response pad recess | Ø19.2 × 1.0 deep | Pad sits flat, about 0.2 mm proud |
| M4 nut pocket | 7.2 mm across flats | Nut presses in and cannot rotate. Gentle heat helps if tight |
| M2 screw pilots | Ø1.6 / 1.7 / 1.8 (0/1/2 notches) | An M2 self-tapping screw, driven about 4 mm in (not to the bottom), bites and holds without cracking the boss |
| **Heat-set insert holes** | Ø3.1 / 3.2 / 3.3 × 4 deep (0/1/2 notches) | With the iron, the insert sinks in straight under light pressure and then holds a screw firmly. Must be forced = too small; drops in loose = too big |

The bearing seat is the one that matters most. Take the time. The insert holes are also your practice piece: melt your first insert here, not in a half.

**Using the result — do not scale a half to cure one feature.** That would also change the seats of the rim ring, the board and the cap, and they stop fitting their metal and printed partners. Instead:

Bearing post

- **Ø6.35 goes on** — print everything as it is.
- **Only a smaller post goes on** — your printer lays its walls down fat, which also makes every hole small. Correct that once, for all parts, with the slicer's XY size compensation: **−0.05 mm** if Ø6.25 goes on, **−0.10 mm** if only Ø6.15 does, **−0.15 mm** if none does. (Bambu Studio and OrcaSlicer have two fields: contour −0.05 and hole +0.05, and so on.) Print the coupon again, then use the same setting for every part. Take off only the last few hundredths by hand: fine sandpaper round the post, turning the half, test-fitting as you go. The bearing must slide on by hand without wobble.
- **Even Ø6.35 is loose** — your printer prints pegs undersize. Do not glue a wobbly bearing. Use the same setting the other way (+0.02 to +0.05 mm) and reprint the coupon first; only when its post, pilots, insert holes and pocket all still fit, print the halves with it.

Screw pilots (the halves use Ø1.7 for the three board screws, and for the six cap screws in the self-tapping option)

- **Ø1.7 works** — do nothing.
- **Only Ø1.8 feels right** — your printer prints holes small. Before assembly, open the pilots in the halves with a 1.8 mm drill bit turned by hand, no deeper than the existing hole.
- **Ø1.6 feels best** — the Ø1.7 pilots will be a little loose. Drive the screws gently, and put a drop of thin CA glue in any hole that will not hold.

Insert holes (the halves use Ø3.2)

- **Ø3.2 works** — do nothing.
- **The insert only sinks without force in Ø3.3** — open the six boss holes with a 3.3 mm drill bit turned by hand, no deeper than the existing hole (there is only 1 mm of plastic under it).
- **Ø3.1 is the one that grips** — the Ø3.2 holes are a little open. Let the iron dwell a few seconds longer so more plastic flows into the knurls, and check the grip with a screw.

Caps

- Measure a printed cap across its widest part. In PETG 43.2–43.5 mm is right. Wider than that: use the XY setting above.

### ABS and nylon: compensate the shrinkage first

Measure the plate of the printed coupon with calipers, just above its first layers: length L (drawn 101.0 mm) and width W (drawn 34.0 mm). **(L − W) ÷ 67.0** is the size factor, for example 0.993; the subtraction cancels walls that print fat. If it is below 0.995, enter it in the filament settings of your slicer, use it for every printed part, and print the coupon again before you judge the fits:

- Bambu Studio, OrcaSlicer: shrinkage (XY) = the factor in percent, here 99.3 %
- PrusaSlicer: shrinkage compensation XY = the missing part, here 0.7 %
- Cura: horizontal scaling factor shrinkage compensation = the inverse, here 100.7 %

This is not the scaling warned about above: it gives every part its drawn size back.

## Heat-set inserts

![Melting in a heat-set insert](images/heat-set-inserts.png)

Six M2 brass inserts (3 mm long × 3.5 mm outer Ø — the common short M2 insert) go into the cap-screw bosses, three per half. The holes are straight, blind, Ø3.2 × 4.0 deep, with a narrower Ø2.4 relief below for the screw tip.

- Soldering iron about 10–20 °C above your printing temperature (PETG: roughly 250–260 °C). Use a clean conical tip, or an insert tip no thicker than 4 mm
- Do it while the halves are empty. The cap-seat wall is cut back to a 5 mm circle around each boss; keep the iron inside it. Rest the half on a folded cloth so it cannot rock. Insert smaller end down (if it has one), light pressure, iron vertical, a few seconds. Stop when the insert is level with the top of the boss or 0.1–0.2 mm below (up to about 0.5 mm too deep does no harm). **An insert that stands proud keeps the cap from seating**
- Scrape off the plastic pushed up around it and run a screw in and out
- Crooked: thread a screw in a few turns, reheat through the screw, straighten. Never pry on a cold insert — the wall around it is 1.4 mm

## Reference dimensions

These are what the model already uses — you only need them if you are modifying the design. Angles are counter-clockwise from +x, looking into the cup, with the board's USB notch at −y (270°).

| Feature | Nominal | Model value |
|---|---|---|
| Bearing seat post | Ø6.35 | Ø6.35 × 2.20 high, tip chamfered 0.3 mm × 45° — 0.18 mm less than half the bearing width, so the two shoulders clamp the inner race before the posts meet, and a whole number of 0.1 mm layers. Shoulder ring Ø8.4 (the inner race of a 6.35 × 12.7 bearing ends at about Ø8.38) |
| Outer race relief | Ø12.7 | Ø13.4, floor 0.42 mm below the shoulder, opening straight into the pad recess — **the outer race must never touch plastic**, or the spin dies |
| Axle clearance hole | Ø4.0 | Ø4.2 |
| Hex pockets (bolt head, nut) | 7.0 A/F | 7.2 A/F, 2.8 deep → 2.2 mm of plastic under the nut and under the bolt head. The nut stands 0.4 mm above the cup floor |
| M2 pilot (board screws) | — | Ø1.7 × 5.0 deep (4.0 thread engagement + 1.0 bottom clearance), mouth chamfered 0.3 × 45° |
| Board posts (electronics half) | — | Ø5.0 × 5.0 high above the cup floor, at 140° / 230° / 345° on a Ø32 circle → board seat 10.0 mm above the bearing-shoulder plane. A web 0.4 mm lower than the post joins each one to the cup wall. The 140° post has a 0.3 mm flat on the cell side |
| Cap-screw bosses (both halves) | — | Three, at **90°, 207° and 320°**: 6.0 mm wide, standing 3.9 mm in from the cup wall (inner face at r 16.1), top level with the cap seat, top edges chamfered 0.5 mm, 45° underside (prints without support). Screw centre r 19.1. Around each hole the seat wall is cut back to Ø5.0 for the soldering iron |
| Insert hole | M2 × 3 × OD 3.5 insert | Ø3.2 × 4.0 deep, no chamfer, then Ø2.4 to 5.0 deep. 1.4 mm of plastic round the hole, 1.0 mm under it. Self-tapping option: Ø1.7 × 5.0 pilot instead (2.15 mm round it, 1.25 mm under it) |
| Board edge notches | — | 6.8 wide × 3.8 deep at 90°, 207° and 320°, inner corners R 0.5 — 0.4 mm clear of the bosses all round. The printed tray has the same three notches |
| XIAO pocket in the printed tray | module 21 × 17.8 | Plate 2.0 thick, pocket 18.2 wide × 1.0 deep: 0.2 mm on each side, 0.4 mm at the antenna end; open at the USB end, where the two lip posts stop the module. The undersides of the lips rise at 45° from the top edge of a 1.2 mm thick module, and the clamp bar presses it by 0.1 mm |
| Space under the board | cell ≤ 21.5 × 12.4 × 4.2 (absolute limit), centred at (1, 9.5) | 5.0 mm floor-to-board, 4.6 mm to the axle nut (a 4.2 mm cell plus 0.2 mm tape leaves 0.2 mm). The cup wall below the board is relieved to r 20.8, and a passage groove (50°–61°, out to r 21.0, from board level up to the cap seat) lets the corner of a cell at the limit pass |
| Response pad recess | Ø19 | Ø19.2 × 1.0 deep |
| String gap (pad face to pad face) | — | 4.60 standard · 3.00 responsive, **with 1.2 mm-thick pads** (each 0.1 mm of pad thickness changes the gap by 0.2 mm). The gap face itself is fixed |
| Caps / seat | — | Cap Ø43.4 × 2.8, its lower 1.4 mm bevelled in to Ø41.4; seat Ø44 × 3.0, bevelled the same way → 0.3 mm between them all round and 0.5 mm at the lowest layer. Three Ø2.6 holes at r 19.1 with 90° countersinks Ø4.2, sunk 0.8 mm below the cap's face in Ø4.8 pockets: the largest standard head ends up 0.9 mm below the rim, about 0.7 mm as printed. 1.4 mm of wall between the seat and the rim ring |
| Electronics cap only | — | Port-shaped mark 8.4 × 2.6 × 0.6 on the USB side; Ø2.0 pin hole over the reset button; recess 10 × 4.6 × 1.4 in the underside for the magnetic tip (room for a round tip of Ø9.6); in the centred-sensor caps the hole and the recess sit 1.4 mm closer to the USB side. The rim of the electronics half has a small notch on the USB side |
| Putty trough (electronics half) | — | On the USB side, 240°–300°. Floor 1.0 mm above the cup floor; the inner fence is 3.4 mm high at both ends and 1.6 mm in the middle 12.8 mm. About 195 mm³, 1.5 g of tungsten putty |
| Raised ring and tube (counterweight half) | M12 washer, Ø24 × 2.5, hole Ø13.0–13.3 | Ring r 8.5–10.1, washer seat 7.2 mm above the cup floor; tube Ø12.8 outside, Ø10.0 inside, 4.0 mm higher than the washer seat. The ring keeps its distance from the axle on purpose: a stand close to the axle would make the hub stiffer and more likely to crack |
| Putty plug | — | Ø9.3 × 12.0, bore Ø7.6, floor 0.8; three small ribs (Ø10.1) grip the tube |
| Rim ring seat | ring Ø53.0 / Ø47.2 × 1.0 (any ring with inner Ø ≥ 47.2 / outer Ø ≤ 53.0 fits) | A step round the rim, open to the outside: inner wall Ø46.9, 2.2 high. A ring of the design size has 0.15 mm of play all round on the inner wall, and nothing holds its top or its outer edge — **it must be glued** |

![Cap screw boss and the edge of the cap, in section](images/cap-structure.png)

## Screw cap tuning

Each cap lies on the seat and on the three bosses and is held by three screws. Its lower edge and the seat wall are bevelled, so it centres itself, and there is 0.3 mm between them all round.

The two caps are different. The one with the port-shaped mark goes on the electronics half, the mark towards the small notch in the rim. The plain one goes on the counterweight half; its three holes are not evenly spaced, so turn it until all three lie over the bosses.

![Fitting the caps](images/cap-fitting.png)

- **Board will not drop in**: a cap-screw boss printed fat. The board's notches leave 0.4 mm all round; file the sides of the boss lightly — never the board
- **Cap will not go in**: the first layer of the cap spread (elephant's foot) — deburr its lower edge. If the whole edge is tight, take a little off with a file, evenly all round
- **Cap rocks or will not sit flat**: an insert stands proud, or there is a blob on the seat. Re-melt the insert until it is flush — on the electronics half, take the board and cell out first (three screws); never bring the iron near the cell
- **Only two of the three screws will start**: the first layer of the cap closed a hole, or an insert went in crooked or off centre. Drop an M2 screw through each hole of the bare cap; if it does not fall through, turn a 2.5 mm drill bit in the hole by hand, from the flat side. Start all three screws before you tighten any. If one still misses its insert, open that hole to 2.8 mm
- **A cap screw turns but never tightens**: the insert has pulled loose — take the board and cell out, then re-melt it. Self-tapping option: the thread is stripped — a drop of thin CA in the hole, let it cure, drive the screw again. Do not throw the yo-yo until all three screws hold

## Rim weight rings

Each half has a step round its rim for a flat steel ring. **The rings are optional:** without them the yo-yo also works, about 7 g lighter and with shorter spins. Leave out both or none. The step is open to the outside, so the rings go on after printing:

1. **Seat the ring** — deburr it, press it down all round with a blunt wooden stick until it lies flat on the step, and centre it (the same gap to the inner wall all round). A 1 mm ring then sits about 1.2 mm below the top of the inner wall, so a flat plate cannot push it home. Any flat steel ring with inner Ø ≥ 47.2 mm and outer Ø ≤ 53.0 mm, about 1 mm thick, will do (standard shim rings are too wide; the design value is Ø53.0 / Ø47.2 × 1.0). It is a slip fit, not a press fit. If it will not go on, scrape the inner wall lightly
2. **Glue it — always** — run thin CA glue (or a thin epoxy) around the inner edge and let it cure fully. The ring's top and outer edge stay exposed: nothing but the glue and the inner wall holds it
3. **Deburr** the exposed outer edge so it cannot cut a finger or the string
4. Never put loose steel BBs or putty there: nothing covers the step, and loose weight would fly out at speed

Both halves must get the same ring mass, or the yo-yo will vibrate — use a matched pair. A narrower ring only makes the yo-yo a little lighter.
