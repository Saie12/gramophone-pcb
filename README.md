# GRAMOPHONE PCB // REV A

Interactive Art Nouveau 4-layer PCB art sculpture and hardware FPGA synthesizer designed in **KiCad 10.0** around a Lattice `iCE40UP5K-SG48`, `PCM5102A` 24-bit I2S DAC, and `MAX98357A` Class-D amplifier.

## KiCad 10 Raytraced 3D Renders

| Front (`F.Cu` — UI & ENIG Art) | Back (`B.Cu` — Active ICs & 32 Horn LEDs) | Isometric Perspective |
| :---: | :---: | :---: |
| ![Front Render](docs/renders/gramophone_front.png) | ![Back Render](docs/renders/gramophone_back.png) | ![Isometric Render](docs/renders/gramophone_iso.png) |

![Gramophone PCB Visual Concept](assets/reference_concept.jpeg)
*Note: `assets/reference_concept.jpeg` is a visual mood and layout reference only and is not imported or vectorized into KiCad. All CAD geometry, mask openings, copper artwork, and silkscreen text come deterministically from the 6 SVG files in `assets/`.*

## Stackup & Visual Finish Specification

- **4-Layer FR4** (1.6 mm thickness, TG155, 2U" ENIG Gold Finish)
- **Primary Soldermask:** Matte Burgundy (with unmasked translucent amber FR4 in the 8 horn petals)
- **Layer Assignment:**
  - `F.Cu` — Front UI (12 gold ENIG capacitive piano keys, 4 function touch buttons `PLAY`/`STOP`/`LOOP`/`MODE`, 3× 10 kΩ rotary pots `RV1`–`RV3`, speaker grille) and exposed ENIG artwork (`assets/front_copper_art.svg`). **0 routed tracks.**
  - `In1.Cu` — Solid split ground plane (`DGND` and `AGND`, single-point ferrite bead bridge at `FB1`).
  - `In2.Cu` — Split power plane (`+5V_VBUS`, `+3V3_DIG`, `+3V3_ANA`, `+1V2_CORE`).
  - `B.Cu` — Active ICs (`iCE40UP5K-SG48`, `PCM5102A`, `MAX98357A`, 2× `MPR121`, `ADS1015`, `IS31FL3731`, `W25Q128JV`, `Y1`), bottom-edge connectors (`USB-C`, `3.5mm`, `microSD`), 32× reverse-mount horn LEDs (`D1`–`D32`), and scripted electrical routing (**no FreeRouting**).

## Schematic Architecture (7 Hierarchical Blocks)

- **Block 1 — USB-C & Power Regulation (`power.kicad_sch`):** `TYPE-C-31-M-12` USB-C receptacle, `USBLC6-2SC6` ESD, `AMS1117-3.3` (`+3V3_DIG`), `LP5907MFX-3.3/NOPB` (`+3V3_ANA`), `AP2112K-1.2TRG1` (`+1V2_CORE`), and `FB1` (`GZ2012D601TF`) joining `DGND` and `AGND`.
- **Block 2 — FPGA Audio Engine (`fpga.kicad_sch`):** `ICE40UP5K-SG48I`, 24.576 MHz oscillator, `W25Q128JVSIQ` 16 MB SPI flash, 2×5 programming header, RC reset.
- **Block 3 — I2S DAC & Line Out (`audio_dac.kicad_sch`):** `PCM5102APWR` 24-bit I2S DAC with charge-pump negative rail, reconstruction LPF, and `PJ-320D` 3.5 mm stereo jack.
- **Block 4 — Class-D Amplifier & Speaker (`audio_amp.kicad_sch`):** `MAX98357AETE+T` mono 5 V I2S Class-D amp driving 20 mm 4 Ω 2 W speaker pads.
- **Block 5 — microSD Storage (`storage.kicad_sch`):** Push-push microSD slot on SPI with pull-ups and card detect.
- **Block 6 — Touch & Analog Controls (`touch_controls.kicad_sch`):** 2× `MPR121QR2` I2C capacitive touch controllers (12 piano keys + 4 function pads + vinyl groove sense) and `ADS1015IDGSR` 12-bit I2C ADC for 3× 10 kΩ rotary potentiometers (`RV1`–`RV3`).
- **Block 7 — Horn Backlight LED Matrix (`led_array.kicad_sch`):** `IS31FL3731-QFLS2-TR` I2C matrix PWM LED driver for 32× reverse-mount LEDs backlighting the 8 unmasked translucent FR4 horn petals.

## DFM Rules (`Gramophone_PCB.kicad_dru` & `.kicad_pro`)

Configured for standard JLCPCB 4-layer fabrication with production margins:

| Parameter | Constraint |
| --- | --- |
| Minimum signal track / clearance | `0.15 mm` / `0.15 mm` |
| Power netclass track width | `0.60–1.20 mm` (`0.80 mm` opt) |
| Vias (diameter / drill) | min `0.45 mm` / `0.20 mm` (pref `0.50 mm` / `0.30 mm`, board uses `0.50 / 0.25 mm`) |
| Annular ring | `>= 0.20 mm` PTH, `>= 0.125 mm` via |
| Hole clearance / hole-to-hole | `>= 0.25 mm` |
| Copper-to-edge clearance | `>= 0.30 mm` |
| Soldermask expansion / silk clearance | `0.0 mm` / `>= 0.15 mm` |
| Silkscreen line width / text height | `>= 0.15 mm` / `>= 1.0 mm` |
| `CLK_24M576` max length | `<= 10.0 mm` |
| `I2S_Audio` max skew | `<= 5.0 mm` |
| `Speaker_Diff` width / gap | `0.35 mm` / `0.20 mm` |

## Datasheets & 3D Models

- **Datasheets (`datasheets/` & [`docs/datasheet_verification.md`](docs/datasheet_verification.md)):** 10 official manufacturer PDFs downloaded locally (13 MB) plus verified URLs for blocked CDN downloads in [`datasheets/SOURCES.md`](datasheets/SOURCES.md). All 21 footprint families (112 instances) verified against package dimensions.
- **3D Models ([`3dmodels/README.md`](3dmodels/README.md) & `lcsc.3dshapes/`):** 112 / 112 footprints have real `.step` models assigned at uniform `1:1:1` scale (23 unique STEP files, **0 missing**).

## Verification Summary (`reports/`)

Saved reports: [`reports/erc_report.json`](reports/erc_report.json) and [`reports/drc_report.json`](reports/drc_report.json).

- **ERC (`kicad-cli sch erc --severity-all`):** **0 errors**, 87 warnings (67 `lib_symbol_issues` for embedded `R`/`C` symbols, 20 intentional single-pin `isolated_pin_label` warnings on capacitive touch pads).
- **PCB Parity:** **0 parity mismatches**.
- **DRC Resolved Rules (0 violations):** `invalid_outline`, `zones_intersect`, `items_not_allowed`, `malformed_courtyard`, `courtyards_overlap`, `pth_inside_courtyard`, `annular_width`, `track_width`, `text_height`, `text_thickness`, `hole_to_hole`, `via_dangling`, `diff_pair_gap_out_of_range` (`SPK_P/N = 0.35 mm / 0.20 mm gap`), `length_out_of_range` (`CLK_24M576 = 8.74 mm` with 4 `DGND` guard vias).
- **Remaining Showcase/Routing Items (disclosed):** 789 total DRC items (`323` errors, `466` warnings: `199` `solder_mask_bridge`, `199` `silk_overlap`, `199` `silk_over_copper`, `80` `copper_edge_clearance` [64 are internal cutout pads on vendor reverse-mount LEDs `D1`–`D32`], `65` `silk_edge_clearance`, `24` `shorting_items`, `14` `clearance`, `3` `tracks_crossing`, `2` `skew_out_of_range`, `2` `isolated_copper`, `1` `hole_clearance`, `1` `track_dangling`) and `210` unconnected items requiring multi-layer fanout or manual completion before physical fabrication.
- **Full Art Nouveau SVG Redraw Applied:** Replaced all 6 `assets/*.svg` files with a rich Art Nouveau edition featuring an 8-petal scalloped acoustic horn (aligned strictly to actual `D1`–`D32` pad angles `-86°` to `-248.5°` with tapered outer radii and spiral filigree medallions), 9 stained-glass ENIG divider ribs, graceful curved horn-neck veins stopping outside the vinyl bezel, 14 clipped concentric vinyl grooves (`y <= 165 mm` on `F.Cu`/`F.Mask` and `B.SilkS`), a bold counterweight tonearm with angled headshell and diamond stylus, stepped Victorian cabinet base with carved brass hand-crank, restored 35-hole speaker grille (`Edge.Cuts`), 12 gold ENIG capacitive piano keys (`C`–`B`), 4 circular function touch pads (`PLAY`/`STOP`/`LOOP`/`MODE`), and clean `F.SilkS`/`B.SilkS` labels.
- **`F.Cu` pure artwork preserved:** `0` routed tracks on `F.Cu`.

## Production Outputs (`production/`)

- [`production/gerbers/`](production/gerbers/) — All 11 Gerber layers, Excellon drill (`.drl`), drill map, and `.gbrjob`.
- [`production/assembly/Gramophone_PCB_bom.csv`](production/assembly/Gramophone_PCB_bom.csv) — Schematic BOM CSV.
- [`production/assembly/Gramophone_PCB_cpl.csv`](production/assembly/Gramophone_PCB_cpl.csv) — SMD pick-and-place CPL CSV (both sides).
- [`production/gramophone_pcb.step`](production/gramophone_pcb.step) — Full 29 MB KiCad 10 3D STEP assembly.
