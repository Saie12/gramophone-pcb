# GRAMOPHONE PCB // REV A

Interactive Art Nouveau 4-layer PCB art sculpture and hardware FPGA synthesizer designed in **KiCad 10.0** around a Lattice `iCE40UP5K-SG48`, `PCM5102A` 24-bit I2S DAC, and `MAX98357A` Class-D amplifier.

![Gramophone PCB Visual Concept](assets/reference_concept.jpeg)
*Note: `assets/reference_concept.jpeg` is a visual mood and layout reference only and is not imported or vectorized into KiCad. All CAD geometry, mask openings, copper artwork, and silkscreen text come deterministically from the 6 SVG files in `assets/`.*

## Stackup & Visual Finish Specification

- **4-Layer FR4** (1.6 mm thickness, TG155, 2U" ENIG Gold Finish)
- **Primary Soldermask:** Matte Burgundy (with unmasked translucent amber FR4 in the 8 horn petals)
- **Layer Assignment:**
  - `F.Cu` — Front UI (12 gold ENIG capacitive piano keys, 4 function touch buttons `PLAY`/`STOP`/`LOOP`/`MODE`, 3x 10k rotary pots `RV1`–`RV3`, speaker grille) and exposed ENIG artwork (`assets/front_copper_art.svg`).
  - `In1.Cu` — Solid split ground plane (`DGND` and `AGND`, single-point ferrite bead bridge at `FB1`).
  - `In2.Cu` — Split power plane (`+5V_VBUS`, `+3V3_DIG`, `+3V3_ANA`, `+1V2_CORE`).
  - `B.Cu` — Active ICs (`iCE40UP5K-SG48`, `PCM5102A`, `MAX98357A`, `2x MPR121`, `ADS1015`, `IS31FL3731`, `W25Q128JV`, `Y1`), bottom-edge connectors (`USB-C`, `3.5mm`, `microSD`), 32x reverse-mount horn LEDs (`D1`–`D32`), and scripted electrical routing (no FreeRouting).

## Schematic Architecture (7 Hierarchical Blocks)

- **Block 1 — USB-C & Power Regulation (`power.kicad_sch`):** `TYPE-C-31-M-12` USB-C receptacle, `USBLC6-2SC6` ESD, `AMS1117-3.3` (`+3V3_DIG`), `LP5907MFX-3.3/NOPB` (`+3V3_ANA`), `AP2112K-1.2TRG1` (`+1V2_CORE`), and `FB1` (`GZ2012D601TF`) joining `DGND` and `AGND`.
- **Block 2 — FPGA Audio Engine (`fpga.kicad_sch`):** `ICE40UP5K-SG48I`, 24.576 MHz oscillator, `W25Q128JVSIQ` 16 MB SPI flash, 2x5 programming header, RC reset.
- **Block 3 — I2S DAC & Line Out (`audio_dac.kicad_sch`):** `PCM5102APWR` 24-bit I2S DAC with charge-pump negative rail, reconstruction LPF, and `PJ-320D` 3.5 mm stereo jack.
- **Block 4 — Class-D Amplifier & Speaker (`audio_amp.kicad_sch`):** `MAX98357AETE+T` mono 5 V I2S Class-D amp driving 20 mm 4 ohm 2 W speaker pads.
- **Block 5 — microSD Storage (`storage.kicad_sch`):** Push-push microSD slot on SPI with pull-ups and card detect.
- **Block 6 — Touch & Analog Controls (`touch_controls.kicad_sch`):** 2x `MPR121QR2` I2C capacitive touch controllers (12 piano keys + 4 function pads + vinyl groove sense) and `ADS1015IDGSR` 12-bit I2C ADC for 3x 10k rotary potentiometers (`RV1`–`RV3`).
- **Block 7 — Horn Backlight LED Matrix (`led_array.kicad_sch`):** `IS31FL3731-QFLS2-TR` I2C matrix PWM LED driver for 32x reverse-mount LEDs backlighting the 8 unmasked translucent FR4 horn petals.

## SVG Assets (`assets/`)

- `edge_cuts.svg` — 1 closed die-cut phonograph contour + 4x M3 mounting holes (`r = 1.6 mm`).
- `horn_windows.svg` — 8 translucent amber horn petal mask openings (`F.Mask` & `B.Mask`) with routing keepouts on `F.Cu`/`In1.Cu`/`In2.Cu`.
- `front_copper_art.svg` — Concentric vinyl grooves, speaker bezel ring, and wood-grain hatching (`F.Cu` + `F.Mask`).
- `front_silkscreen.svg` — Front ornamental border and labels (`GRAMOPHONE PCB // REV A`).
- `back_copper_art.svg` — Horizontally mirrored rear speaker trim ring and 8 radial horn ribs (`B.Cu` + `B.Mask`).
- `back_silkscreen.svg` — Rear ornamental border and mirrored labels (`GRAMOPHONE PCB // REV A`).

## Key Verification Metrics

- **Edge.Cuts Outline:** 1 single closed outer contour, 0 self-intersections, 4x M3 holes (`r = 1.6 mm`).
- **Footprints:** 112 placed (3 potentiometers `RV1`–`RV3` on `F.Cu`, 109 active ICs/connectors/passives/LEDs on `B.Cu`).
- **Scripted B.Cu Routing (no FreeRouting):**
  - `24.576 MHz` clock (`Y1.3 -> U1.20`): `9.88 mm` (`< 10.0 mm`) with 4 DGND guard vias.
  - Differential speaker pair (`SPK_P`/`SPK_N`): `22.26 mm` / `21.58 mm` (`0.35 mm` width, `0.20 mm` gap).
  - I2S bus length-matched to `1.05 mm` max skew (`MCLK=43.80`, `BCLK=44.15`, `LRCK=43.15`, `DIN=44.20 mm`), isolated from LED PWM traces.
  - `In1.Cu`/`In2.Cu` split planes: `zones_intersect: 0`.
  - `F.Cu` kept pure artwork (`0` routed tracks).

## Project Files

- `Gramophone_PCB.kicad_pro` / `.kicad_sch` / `.kicad_pcb` / `.kicad_dru` — KiCad 10.0 root project
