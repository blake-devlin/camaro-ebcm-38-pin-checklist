# 2015 Camaro 6.2L EBCM 38-Pin Connector Checklist

An iPhone-first interactive, color-coded terminal checklist for the **38-pin 280 GT Series, Sealed (BK)** Electronic Brake Control Module (EBCM) connector on a **2015 Chevrolet Camaro V8-6.2L (VIN W)**.

## What's Included

- **`index.html`** — Standalone, zero-dependency interactive web page optimized for iPhone Safari (and clean on laptops). Features:
  - Portrait vertical connector view by default for iPhone, with a one-tap switch to horizontal (upright) view for laptops.
  - Interactive 38-pin SVG connector map with realistic wire color swatches (including two-tone stripes for `RED/BLK`, `TAN/WHT`, and `TAN/BLK`).
  - Large thumb-friendly checklist rows with live progress counter and `localStorage` persistence so checkmarks stay saved in your browser.
  - Search and filter by status (Populated, Left, Done, All 38) and connector row (`1–13`, `14–24`, `25–38`).

## Quick Start

Open `index.html` directly in any browser on iPhone or desktop, or enable **GitHub Pages** in repository settings (branch `main`, root `/`) to bookmark it on your iPhone home screen.

## Connector Orientation (Right-Side Up, Horizontal)

- **Right end:** Large latch assembly.
- **Left end:** Rounded end with center alignment rib.
- **Top-right rim:** Small keying bump directly above Pin `1`.
- **Numbering:** All three rows count **right to left**:
  - **Top row (13 pins):** `1` (large T-shaped), `2–12` (11 small in 4–3–4 blocks), `13` (large T-shaped).
  - **Middle row (11 pins):** `14–24` (11 small in 4–3–4 blocks, no large end cavities).
  - **Bottom row (14 pins):** `25` (large square), `26–37` (12 rectangular in four 3-pin blocks), `38` (large square).

## Pinout Summary (24 Populated, 14 Empty)

| Pin | Wire Color | Circuit | Signal / Function |
|---|---|---|---|
| 1 | `RED/BLK` | 442 | Battery Positive Voltage (40A ABS Pump Fuse) |
| 2–3 | — | — | Empty / Unused |
| 4 | `ORG` | 1610 | RH Wheel Spd Lo Ref (brake pad wear sensor loop) |
| 5 | `PPL` | 333 | Brake Fluid Level Sens Sig |
| 6 | `TAN` | 833 | Low Reference (Right Front wheel speed sensor) |
| 7 | — | — | Empty / Unused |
| 8 | `TAN/WHT` | 1384 | Ctrl Sw Sig (via X103 pin C) |
| 9–12 | — | — | Empty / Unused |
| 13 | `BLK` | 1050 | Ground (G102) |
| 14 | `TAN` | 2501 | Hi Spd GMLAN Ser Data Bus (-) (to page 2) |
| 15 | `TAN` | 2501 | Hi Spd GMLAN Ser Data Bus (-) (Computer Data Lines) |
| 16–17 | — | — | Empty / Unused |
| 18 | `DK GRN` | 872 | RF Wheel Spd Sens Sig |
| 19 | `BRN` | 882 | RR Wheel Spd Sens Sig |
| 20 | `ORG` | 885 | Low Reference (Left Rear wheel speed sensor) |
| 21 | `LT BLU` | 830 | LF Wheel Spd Sens Sig |
| 22–23 | — | — | Empty / Unused |
| 24 | `LT BLU` | 6106 | Hi Spd GMLAN Serial Data (-) |
| 25 | `RED/BLK` | 1042 | Battery Positive Voltage (25A ABS Valve Fuse) |
| 26 | `TAN/BLK` | 2500 | Hi Spd GMLAN Ser Data Bus (+) (to page 2) |
| 27 | `TAN/BLK` | 2500 | Hi Spd GMLAN Ser Data Bus (+) (Computer Data Lines) |
| 28–30 | — | — | Empty / Unused |
| 31 | `WHT` | 883 | Low Reference (Right Rear wheel speed sensor) |
| 32 | `DK GRN` | 2087 | 12-Volt Reference (via X104 pin 12) |
| 33 | `TAN` | 884 | LR Wheel Spd Sens Sig |
| 34 | `YEL` | 873 | Low Reference (Left Front wheel speed sensor) |
| 35 | `LT BLU` | 5986 | Serial Data Comm Enable |
| 36 | `BRN` | 7448 | Relay Coil Ctrl (via X102 pin 26; notes 3.6L relay) |
| 37 | `DK BLU` | 6105 | Hi Spd GMLAN Ser Data (+) |
| 38 | `BLK` | 1050 | Ground (G102) |
