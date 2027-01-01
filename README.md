# Gramophone PCB

Interactive Art Nouveau 4-layer PCB art sculpture and hardware FPGA synthesizer built around a Lattice `iCE40UP5K-SG48`, `PCM5102A` 24-bit I2S DAC, and `MAX98357A` Class-D amplifier in **KiCad 10.0**.

## Architecture

- **Block 1 — USB-C & Power Regulation (`power.kicad_sch`):** `TYPE-C-31-M-12` USB-C receptacle, `USBLC6-2SC6` ESD, `AMS1117-3.3` (`+3V3_DIG`), `LP5907MFX-3.3/NOPB` (`+3V3_ANA`), `AP2112K-1.2TRG1` (`+1V2_CORE`), and `FB1` (`GZ2012D601TF`) joining `DGND` and `AGND`.
- **Block 2 — FPGA Audio Engine (`fpga.kicad_sch`):** `ICE40UP5K-SG48I` (note: source externally; 0 stock on LCSC), 24.576 MHz oscillator, `W25Q128JVSIQ` 16 MB SPI flash, 2x5 programming header, RC reset.
- **Block 3 — I2S DAC & Line Out (`audio_dac.kicad_sch`):** `PCM5102APWR` 24-bit I2S DAC with charge-pump negative rail, reconstruction LPF, and `PJ-320D` 3.5 mm stereo jack.
- **Block 4 — Class-D Amplifier & Speaker (`audio_amp.kicad_sch`):** `MAX98357AETE+T` mono 5 V I2S Class-D amp driving 20 mm 4 ohm 2 W speaker pads.
- **Block 5 — microSD Storage (`storage.kicad_sch`):** Push-push microSD slot on SPI with pull-ups and card detect.
- **Block 6 — Touch & Analog Controls (`touch_controls.kicad_sch`):** 2x `MPR121QR2` I2C capacitive touch controllers (12 piano keys + 4 function pads + vinyl groove sense) and `ADS1015IDGSR` 12-bit I2C ADC for 3x 10k rotary potentiometers (`RV1`–`RV3`).
- **Block 7 — Horn Backlight LED Matrix (`led_array.kicad_sch`):** `IS31FL3731-QFLS2-TR` I2C matrix PWM LED driver for 32x reverse-mount 0603 LEDs backlighting unmasked translucent FR4 horn petals.

## Project Files

- `Gramophone_PCB.kicad_pro` / `.kicad_sch` / `.kicad_pcb` — KiCad 10.0 root project
