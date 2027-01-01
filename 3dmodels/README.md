# 3D Models Inventory — Gramophone PCB (REV A)

All **112 / 112** placed footprints on `Gramophone_PCB.kicad_pcb` (`3` on `F.Cu`, `109` on `B.Cu`) have real `.step` 3D models assigned at uniform **1:1:1** scale with verified offsets and orientations.

## Verification

- **Resolved unique STEP files:** 23 (17 custom LCSC models in `../lcsc.3dshapes/` + 6 KiCad 10 stock models in `${KICAD10_3DMODEL_DIR}`)
- **Missing 3D models:** 0
- **Non-unit scales:** 0
- **STEP export test (`kicad-cli pcb export step --subst-models`):** Passed cleanly in 41.4 s (29 MB assembly, 0 warnings/errors).

## Custom Models Stored in `lcsc.3dshapes/`

- `QFN-48_L7.0-W7.0-P0.50-TL-EP5.4-1.step` (`U1` iCE40UP5K-SG48I)
- `SOT-223-3_L6.5-W3.4-P2.30-LS7.0-BR.step` (`U2` AMS1117-3.3)
- `SOT-23-5_L3.0-W1.7-P0.95-LS2.8-BR.step` (`U3` LP5907-3.3)
- `SOT-25_L3.0-W1.6-P0.95-LS2.8-BR.step` (`U4` AP2112K-1.2)
- `SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL.step` (`U5` USBLC6-2SC6)
- `SOIC-8_L5.3-W5.3-P1.27-LS8.0-BL.step` (`U6` W25Q128JVSIQ)
- `TSSOP-20_L6.5-W4.4-P0.65-LS6.4-BL.step` (`U7` PCM5102APWR)
- `TQFN-16_L3.0-W3.0-P0.50-BL-EP1.5.step` (`U8` MAX98357AETE+T)
- `QFN-20_L3.0-W3.0-P0.40-BL.step` (`U9`, `U10` MPR121QR2)
- `VSSOP-10_L3.0-W3.0-P0.50-LS4.9-BL.step` (`U11` ADS1015IDGSR)
- `QFN-28_L4.0-W4.0-P0.40-BL-EP.step` (`U12` IS31FL3731)
- `OSC-SMD_4P-L3.2-W2.5-BL.step` (`Y1` 24.576 MHz oscillator)
- `USB-C_SMD-TYPE-C-31-M-12_1.step` (`J1` USB-C)
- `AUDIO-SMD_PJ-320D-1.step` (`J2` 3.5 mm jack)
- `SIM-SMD_LX_XDFP-0090-012.step` (`J3` microSD push-push)
- `RES-TH_RK09K1130AAU.step` (`RV1`–`RV3` 10 kΩ rotary pots)
- `LED1206-RD_YELLOW-SIDE.step` (`D1`–`D32` reverse-mount amber horn LEDs)

## Stock KiCad 10 Models (`${KICAD10_3DMODEL_DIR}`)

- `Capacitor_SMD.3dshapes/C_0603_1608Metric.step` (30×)
- `Capacitor_SMD.3dshapes/C_0805_2012Metric.step` (9×)
- `Resistor_SMD.3dshapes/R_0603_1608Metric.step` (19×)
- `Inductor_SMD.3dshapes/L_0805_2012Metric.step` (`FB1`)
- `Connector_PinHeader_2.54mm.3dshapes/PinHeader_2x05_P2.54mm_Vertical.step` (`J4`)
- `Connector_PinHeader_2.54mm.3dshapes/PinHeader_1x02_P2.54mm_Vertical.step` (`J5`)

This `3dmodels/` directory is reserved for any additional enclosure or custom mechanical STEP assets.
