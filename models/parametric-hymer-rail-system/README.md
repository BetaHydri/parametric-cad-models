# Parametric Hymer Rail Box & Hook System – hanging boxes, lids and hooks with an adjustable fit

[← All models](../../README.md)

🌐 **English** | [Deutsch](README.de.md)

A generator for hanging boxes, lids and hooks for the HYMER multi-function rail. Pick a box size or enter your own, set the number of hooks and tune how the hooks fit your rail. A fit test coupon with five labelled hooks shows the right setting before you print a whole box. Everything runs in the MakerWorld Customizer, no supports needed.

This model is not affiliated with HYMER.

[![MakerWorld](https://img.shields.io/badge/MakerWorld-Model-00AE42)](https://makerworld.com/en/models/3795772-parametric-hymer-rail-box-hook-system)
![OpenSCAD](https://img.shields.io/badge/OpenSCAD-parametric-yellow)
![Bambu Lab](https://img.shields.io/badge/Bambu%20Lab-P1S%20%7C%20P2S%20%7C%20H2C-green)

> The model with all print profiles is available exclusively on MakerWorld:
> [MakerWorld link](https://makerworld.com/en/models/3795772-parametric-hymer-rail-box-hook-system)

![Hanging boxes in two sizes with hooks, loose hooks and a fit test coupon on an oak workbench, with title and feature labels](images/01_hero.jpg)

## Contents

- [The problem](#the-problem)
- [The idea](#the-idea)
- [Highlights](#highlights)
- [Customizer options](#customizer-options)
- [Construction](#construction)
- [Variants](#variants)
- [Print recommendations](#print-recommendations)
- [FAQ](#faq)
- [Development history](#development-history)
- [Downloads](#downloads)
- [Licence](#licence)

## The problem

Boxes and hooks for the HYMER rail system exist in many versions, and users report the same thing again and again: the rails differ between models and model years.

- A box that fits one vehicle sticks out of the wall in another.
- A hook that holds in one rail hangs loose or falls out in the next.
- Every new size needed its own model, with its own hooks.

## The idea

One model creates the whole family. The hook is built from the measured geometry of the original HYMER hook, so with default settings it matches the original within 0.1 mm. Everything that decides the fit is a setting: the play of the hook on the rail, the height of the hook on the box and the distance of the box from the wall. A fit test coupon with five hooks lets you find the right play in one short print.

## Highlights

- **Hanging box** in three presets (small 90 x 80 x 65, square 90 x 87.5 x 90, medium 180 x 100 x 60 mm) or any size up to 240 x 160 x 160 mm.
- **Hooks:** automatic (2 hooks, 3 hooks for boxes wider than 120 mm with one in the middle, which holds long boxes more stable) or 1 to 5, with adjustable edge distance.
- **Surface relief:** vertical, horizontal or diagonal grooves on the front and side walls, in a rectangular, V or rounded shape.
- **Rail play** from -0.4 to +0.5 mm: tighter if the hook hangs loose, looser if it does not snap in.
- **Hook rise and hook shift:** move the hooks up or down and in or out, so the box sits flush with the wall.
- **Snap barb** that locks the hook in the rail, adjustable or switched off.
- **Lid** with a plug and notches for the hooks, on its own plate.
- **Fit test coupon** with the play written next to each hook.
- **Hooks only**, printed flat for the strongest hooks. Glue them to your own objects to hang those on the rail too.

## Customizer options

| Group | Options |
|---|---|
| What to print | Box with hooks, hooks only, fit test coupon; lid on or off; your printer (only for a size warning) |
| Box size | Preset or custom width, depth and height; wall thickness 2.4–4 mm; floor thickness; corner rounding |
| Surface relief | Smooth, vertical, horizontal or diagonal grooves on the front and side walls; groove shape (rectangular, V, rounded), depth, width, pitch, angle, smooth band, corner distance |
| Hooks | Number of hooks (automatic or 1 to 5), edge distance, hook rise, hook shift, rail play, snap barb on/off, barb height |
| Lid and coupon | Lid clearance, step of the play between coupon hooks |
| Colours | Colour of the box and hooks, colour of the lid |

![The same small box smooth and with vertical, horizontal and diagonal grooves](images/05_relief_options.jpg)

## Construction

The hook is a flat profile, 12 mm wide along the rail: a mounting strip, a 5 mm wide pad and a curved tongue about 3 mm thick that hooks onto the rail. A small barb in the middle 4 mm snaps into the rail. The hook plate sits inside the back wall of the box, which is thickened behind the hook when you move the hooks into the box. The lid has a plug that fits into the box with an adjustable clearance.

### Your own objects on the rail

The hooks are not tied to the box. The back of each hook is flat, about 26 x 12 mm, so you can print "Hooks only" and glue the hooks to any object (tool holder, tray, phone stand) with the tongue pointing up. Use at least two hooks, spread apart, and the same rail play as found with the coupon. A glued object stands about 1.7 mm further out from the wall than the boxes, whose hooks are partly embedded in the back wall. The glue joint decides how much weight it carries, so test with a light load first.

## Variants

| Profile | Contents |
|---|---|
| Fit test coupon | Five hooks on a slab, play -0.2 to +0.2 mm |
| Hooks x4 | Four hooks, printed flat |
| Small box 90 x 80 x 65 | Box with two hooks |
| Square box 90 x 87.5 x 90, vertical rounded grooves | Box with two hooks and a groove relief |
| Medium box 180 x 100 x 60, diagonal grooves | Box with three hooks and a groove relief |

All other sizes come from the Customizer.

![Fit test coupon: five hooks on a slab with the rail play raised next to each hook](images/02_fit_test_coupon.jpg)

![Four loose hooks printed flat](images/03_hooks_x4.jpg)

![Small box 90 x 80 x 65 with two hooks on the back wall](images/04_small_box.jpg)

![Square box with vertical rounded grooves and two hooks](images/06_square_box_vertical_rounded.jpg)

![Medium box with diagonal grooves and three hooks](images/07_medium_box_diagonal.jpg)

## Print recommendations

- Bambu Lab P2S profile, PETG, 0.20 mm layers, 4 walls, 20 % gyroid infill. The profile opens on other 256 mm printers too.
- PETG for everything that stays in the vehicle. PLA softens in a hot car.
- Hooks and the coupon print flat, boxes print upright, no supports. The underside of the hook tongue is a short overhang, use full part cooling.
- Print the coupon first and use the hook that snaps in firmly and holds.

## FAQ

**The hook does not snap in.** Raise the rail play, for example by 0.1 mm, or print the coupon.

**The hook hangs loose or falls out.** Lower the rail play.

**The box sticks out from the wall.** Use a negative hook shift. The wall is thickened behind the hooks where needed.

**The box hangs too low or too high.** Change the hook rise.

**The Customizer says the hooks overlap.** The box is too narrow for that number of hooks. Make it wider or use fewer hooks.

## Development history

Version 1.0.0 builds on my earlier HYMER hook and box models and puts box size, hook count and the fit into one generator. It adds the fit test coupon, the adjustable fit and the lid. The earlier kitchen hook uses a different rail profile and is not part of this generator. See the [changelog](CHANGELOG.md).

The images in this repository are renderings of the model geometry or scene images derived from it; the background scenes are simple illustrations for context, not parts of the model. No photos of prints are included.

## Downloads

- Model, print profiles and Customizer: [MakerWorld](https://makerworld.com/en/models/3795772-parametric-hymer-rail-box-hook-system)
- All my models: [makerworld.com/en/@BetaHydri](https://makerworld.com/en/@BetaHydri)

## Licence

Documentation and images (c) BetaHydri. Model and print files only via MakerWorld.
