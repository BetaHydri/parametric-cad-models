# Sliding Door Stopper – Soft TPU Stopper for the Sliding Door of a Van, Any Size

[← All models](../../README.md)

🌐 **English** | [Deutsch](README.de.md)

A flexible stopper with ramps and a hole for the lower guide rail of the sliding door of a panel van. The door roller rolls up one ramp, over a flat top, down a second ramp and **rests in the hole in the middle**. To roll out again it has to climb a ramp, so the door **no longer rolls open or shut by itself** when you park on a slope. Print it in **TPU (Shore 90A - 95A)**, glue it onto the rail and set length, width, height, hole and ramps in the Customizer.

[![MakerWorld](https://img.shields.io/badge/MakerWorld-Model-00AE42)](https://makerworld.com/en/models/3682602-van-sliding-door-stopper#profileId-4229141)
![OpenSCAD](https://img.shields.io/badge/OpenSCAD-parametric-yellow)
![Bambu Lab](https://img.shields.io/badge/Bambu%20Lab-P2S-green)
![Print files](https://img.shields.io/badge/Print%20files-MakerWorld%20only-blue)

> **The model with all print profiles is available exclusively on MakerWorld:**
> 👉 [MakerWorld link: https://makerworld.com/en/models/3682602-van-sliding-door-stopper](https://makerworld.com/en/models/3682602-van-sliding-door-stopper#profileId-4229141)
>
> ![Sliding Door Stopper: three stoppers in different sizes](images/01_hero.jpg)

## Table of Contents

- [Highlights](#highlights)
- [Parametric Options](#parametric-options)
- [Print profiles](#print-profiles)
- [How to find your size](#how-to-find-your-size)
- [Mounting](#mounting)
- [License](#license)

## Highlights

- **The door stays where you park it.** The roller drops into the hole between two ramps. Uphill and downhill, the door needs a push to leave the stopper.
- **Ramps in both directions.** The two ends are ramps, and the hole has ramps on both sides too, so the roller glides in and out smoothly.
- **Two narrow webs hold it together.** One piece: two webs along the long edges connect the two ramp halves, the roller runs in the open hole between them.
- **Soft and flat.** The ramps start almost on the bed and rise evenly, there is no rim at the start of a ramp. A thin flange follows the rail.
- **Fits your van.** Length, width, height, hole, ramps and webs are all parameters.
- **No supports, small and quick.** The part lies flat on the plate: about 4 g of filament and under 25 minutes.

![Portrait view of the three stoppers](images/02_hero-hochformat.jpg)

## Parametric Options

| Section | Parameter | What it does |
|---|---|---|
| Size | `length`, `width` | Length along the rail (30 - 100 mm, default 60) and width across it (15 - 50 mm, default 25). A longer stopper gives softer ramps. |
| Size | `height` | Total height including the flange, 3.5 - 12 mm. **3.5 - 4.5 mm is recommended**, because the double-sided tape adds about 1 mm. Default 4.5 mm. |
| Hole for the roller | `hole_length` | Length of the hole along the rail at the bottom, 6 - 30 mm (default 12). |
| Hole for the roller | `web_width` | Width of each of the two webs along the long edges, 3 - 8 mm (at most 5 mm like the original). The hole is as wide as the part minus both webs. |
| Hole for the roller | `hole_ramp_angle` | Angle of the ramps of the hole, 15 - 70 degrees. Steeper holds the roller better, flatter lets it out more easily. |
| End ramps and edge | `plateau` | Flat top between the hole ramp and the end ramp, 0.5 - 12 mm. |
| End ramps and edge | `flange_t`, `flange_w` | Thickness (1 - 3 mm) and width (0 - 6 mm) of the flange around the sloped body. |
| End ramps and edge | `end_t` | Thickness at the very end of the ramps, 0.2 - 1 mm (default 0.4 mm, two layers). |
| End ramps and edge | `wall_angle`, `corner_r` | Angle of the sloped outer walls of the webs and radius of the corners seen from above. |
| Print | `count` | Number of stoppers on the plate, 1 - 6. |

The Customizer checks your values and adapts silly combinations instead of giving a broken model: ramps steeper than about 26 degrees are made flatter, the webs keep a flat top of at least 1.6 mm, the plateau is at least 0.5 mm.

![60 x 25 mm stopper](images/03_60x25-hoehe-4-5.jpg)

## Print profiles

Ready-to-print profiles for the **Bambu Lab P2S** with **Bambu TPU 90A**, 0.20 mm layers, **100 % infill**, 3 or 4 walls, no supports:

| Profile | Size | Print time | Filament |
|---|---|---|---|
| 60 x 25 x 4.5 mm (default) | ramp 3.5 mm | about 24 minutes | about 4.3 g |
| 60 x 25 x 4 mm | ramp 3 mm | about 22 minutes | about 3.9 g |
| 60 x 25 x 3.5 mm | ramp 2.5 mm | about 19 minutes | about 3.5 g |
| Narrow and flat 60 x 18 x 3.5 mm | hole 12 x 12 mm, very flat ramps | about 14 minutes | about 2.5 g |
| Narrow, flat, long hole 60 x 20 x 3.5 mm | hole 15 x 12 mm | about 16 minutes | about 2.8 g |

![Narrow and flat stopper, 18 mm wide](images/04_60x18-schmal-flach.jpg)

TPU 90A - 95A, 0.4 mm nozzle, direct feed, dry filament, **100 % infill is recommended** for TPU. 85A is very soft and needs a 0.6 mm nozzle.

![Narrow stopper with a long hole](images/05_60x20-schmal-langes-loch.jpg)

## How to find your size

1. **Measure the roller** and the height it has to climb. The double-sided tape adds about 1 mm, so a stopper with a total height of **3.5 - 4.5 mm** is recommended.
2. **Measure the free rail:** length and width of the flat part where the stopper will be glued on.
3. **Hole length:** about the width of the roller plus 1 - 2 mm. 12 mm is the size of the original rubber stopper.
4. **Hole ramp angle:** start with 25 degrees. If the door still rolls out of the hole on a steep slope, make the ramp steeper (35 - 45 degrees).

![Side view: the ramps start at the bed](images/06_seitenansicht.jpg)

## Mounting

1. Clean the rail with isopropyl alcohol and let it dry (no grease, wax or dirt).
2. Stick a piece of **double-sided automotive tape** (for example 3M VHB, 0.5 - 1 mm) on the flat underside.
3. Press the stopper onto the rail where the roller should rest and let the tape cure for a few hours before use.
4. Roll the door over it once and check that the roller drops into the hole.

👉 MakerWorld link: https://makerworld.com/en/models/3682602-van-sliding-door-stopper#profileId-4229141

Profile: <https://makerworld.com/en/@BetaHydri>

## License

Documentation and images in this repository; model and print files are
distributed exclusively via MakerWorld. Documentation and images: © BetaHydri.
The model (including source code) and all print files are under the license
stated on MakerWorld. This repository deliberately contains no model, source
code or print files.
