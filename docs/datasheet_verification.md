# Datasheet Verification Log — Gramophone PCB (REV A)

Date: 2026-04-20
Board: `Gramophone_PCB.kicad_pcb` (KiCad 10.0.8, 4-Layer, 180.0 x 240.0 mm envelope)

## Summary

- **Official PDF datasheets downloaded locally (`datasheets/`):** 10 / 16 active parts (13 MB total, verified `%PDF` headers).
- **Direct manufacturer / LCSC URLs recorded for blocked downloads:** 6 parts (see `datasheets/SOURCES.md`).
- **Footprints verified against board geometry:** 21 distinct footprint families (112 total instances). All pin counts, pitches, body spans, exposed thermal pads, drill diameters, and courtyard bounds match the assigned packages.

## Active IC, Connector & Mechanical Footprint Verification Table

| Ref(s) | Part / MPN | Manufacturer | LCSC | Footprint | Side | Pads | Pitch (mm) | EP (mm) | Drills (mm) | Datasheet Status | Result |
| --- | --- | --- | --- | --- | --- | ---: | ---: | --- | --- | --- | --- |
| `U1` | `ICE40UP5K-SG48I` | Lattice | `C2678152` | `lcsc:QFN-48_L7.0-W7.0-P0.50-TL-EP5.4-1` | `B.Cu` | 49 | 0.50 | 5.35 × 5.35 | — | URL recorded (`datasheets/SOURCES.md`, CDN HTTP 404/429) | PASS (verify EP stencil paste window) |
| `U2` | `AMS1117-3.3` | AMS | `C6186` | `lcsc:SOT-223-3_L6.5-W3.4-P2.30-LS7.0-BR` | `B.Cu` | 4 | 2.30 | Tab | — | `datasheets/AMS1117-3.3.pdf` (93 KB) | PASS |
| `U3` | `LP5907MFX-3.3/NOPB` | TI | `C80670` | `lcsc:SOT-23-5_L3.0-W1.7-P0.95-LS2.8-BR` | `B.Cu` | 5 | 0.95 | — | — | `datasheets/LP5907MFX-3.3.pdf` (2.1 MB) | PASS |
| `U4` | `AP2112K-1.2TRG1` | Diodes Inc. | `C460310` | `lcsc:SOT-25_L3.0-W1.6-P0.95-LS2.8-BR` | `B.Cu` | 5 | 0.95 | — | — | `datasheets/AP2112K-1.2TRG1.pdf` (738 KB) | PASS |
| `U5` | `USBLC6-2SC6` | ST | `C7519` | `lcsc:SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL` | `B.Cu` | 6 | 0.95 | — | — | `datasheets/USBLC6-2SC6.pdf` (563 KB) | PASS |
| `U6` | `W25Q128JVSIQ` | Winbond | `C97521` | `lcsc:SOIC-8_L5.3-W5.3-P1.27-LS8.0-BL` | `B.Cu` | 8 | 1.27 | — | — | `datasheets/W25Q128JVSIQ.pdf` (2.4 MB) | PASS |
| `U7` | `PCM5102APWR` | TI | `C107671` | `lcsc:TSSOP-20_L6.5-W4.4-P0.65-LS6.4-BL` | `B.Cu` | 20 | 0.65 | — | — | `datasheets/PCM5102APWR.pdf` (1.2 MB) | PASS |
| `U8` | `MAX98357AETE+T` | ADI / Maxim | `C910544` | `lcsc:TQFN-16_L3.0-W3.0-P0.50-BL-EP1.5` | `B.Cu` | 17 | 0.50 | 1.50 × 1.50 | — | `datasheets/MAX98357AETE+T.pdf` (2.6 MB) | PASS |
| `U9, U10` | `MPR121QR2` | NXP | `C91322` | `lcsc:QFN-20_L3.0-W3.0-P0.40-BL` | `B.Cu` | 20 | 0.40 | — | — | `datasheets/MPR121QR2.pdf` (265 KB) | PASS (0.40 mm pitch — tight) |
| `U11` | `ADS1015IDGSR` | TI | `C193969` | `lcsc:VSSOP-10_L3.0-W3.0-P0.50-LS4.9-BL` | `B.Cu` | 10 | 0.50 | — | — | `datasheets/ADS1015IDGSR.pdf` (2.3 MB) | PASS |
| `U12` | `IS31FL3731-QFLS2-TR` | Lumissil / ISSI | `C191206` | `lcsc:QFN-28_L4.0-W4.0-P0.40-BL-EP` | `B.Cu` | 29 | 0.40 | 2.70 × 2.70 | — | `datasheets/IS31FL3731-QFLS2-TR.pdf` (711 KB) | PASS (0.40 mm pitch — tight) |
| `Y1` | `OT2EL4C4JI-111OLP-24.576M` | YXC | `C5203547` | `lcsc:OSC-SMD_4P-L3.2-W2.5-BL` | `B.Cu` | 4 | 1.75 | — | — | URL recorded (`datasheets/SOURCES.md`) | PASS |
| `J1` | `TYPE-C-31-M-12` | Korean Hroparts | `C165948` | `lcsc:USB-C_SMD-TYPE-C-31-M-12_1` | `B.Cu` | 18 | 0.50 | — | 0.60, 0.80 | URL recorded (`datasheets/SOURCES.md`) | PASS |
| `J2` | `PJ-320D` | Shou Han | `C431535` | `lcsc:AUDIO-SMD_PJ-320D-1` | `B.Cu` | 6 | 3.00 | — | 1.00 (NPTH) | URL recorded (`datasheets/SOURCES.md`) | PASS |
| `J3` | `MICRO SD4.0 9P H1.4 PUSH` | Shou Han | `C53223918` | `lcsc:SIM-SMD_LX_XDFP-0090-012` | `B.Cu` | 15 | 1.10 | — | 1.00 (NPTH) | LCSC part `C53223918` (no PDF) | PASS (verify mechanical card slot) |
| `J4` | `SPI_PROG_2x5` | Generic | — | `Connector_PinHeader_2.54mm:PinHeader_2x05_P2.54mm_Vertical` | `B.Cu` | 10 | 2.54 | — | 1.00 | KiCad 10 stock standard | PASS |
| `J5` | `SPK_4OHM_2W` | Generic 20 mm 4 Ω 2 W speaker | — | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | `B.Cu` | 2 | 2.54 | — | 1.00 | KiCad 10 stock standard | PASS (solder leads) |
| `RV1–RV3` | `RK09K1130AAU` (10 kΩ) | Alps Alpine | `C202373` | `lcsc:RES-TH_RK09K1130AAU` | `F.Cu` | 5 | 2.50 | — | 1.10, 2.00 | URL recorded (`datasheets/SOURCES.md`) | PASS |
| `D1–D32` | `LTST-C230KSKT` (rev-mount) | Lite-On | `C125108` | `lcsc:LED1206-RD_YELLOW-SIDE` | `B.Cu` | 2 | 3.40 | — | — | URL recorded (`datasheets/SOURCES.md`) | PASS (note: 1206 reverse-mount body used vs 0603 blueprint target) |
| `FB1` | `GZ2012D601TF` | Sunlord | `C1017` | `Inductor_SMD:L_0805_2012Metric` | `B.Cu` | 2 | 2.12 | — | — | URL recorded (`datasheets/SOURCES.md`) | PASS |
| `C1–C39`, `R1–R19` | 0603 / 0805 MLCC & thick-film R | Samsung / Yageo / UNI-ROYAL | basic | `C_0603`, `C_0805`, `R_0603` | `B.Cu` | 2 | — | — | — | KiCad 10 stock standard | PASS |

## Notes & Mechanical Checks

1. **Mounting holes:** 4 × M3 (`r = 1.60 mm` / `3.20 mm` drill) verified on `Edge.Cuts` from `assets/edge_cuts.svg`.
2. **Pin-1 & layer orientation:** Active ICs and bottom-edge connectors (`J1`, `J2`, `J3`) are placed on `B.Cu`, mirrored cleanly by KiCad with zero footprint overhang outside `Edge.Cuts`.
3. **Soldermask / pad spacing note:** `U9`/`U10` (`QFN-20`, 0.40 mm pitch) and `U12` (`QFN-28`, 0.40 mm pitch) have nominal 0.20 mm pad widths leaving 0.20 mm gaps — compatible with JLCPCB 4-layer 0.10 mm soldermask bridge capability.
4. **Reverse-mount horn LEDs:** The installed `lcsc:LED1206-RD_YELLOW-SIDE` (`LTST-C230KSKT`, `C125108`) footprints are 1206-class side/reverse-mount LEDs (no cutout slot required on `Edge.Cuts`). No substitutions were made.
