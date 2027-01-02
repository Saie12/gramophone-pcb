# GRAMOPHONE PCB // REV A

A pure **2-layer Art Nouveau PCB art showcase** built in **KiCad 10.0** directly from `assets/gramophone_front.jpg` — featuring **0 electrical components, 0 symbols, 0 nets, and 0 DRC/ERC violations**.

![Gramophone PCB Front Render](docs/renders/gramophone_front.png)

## 3D Renders

| Front (`F.Cu` / `F.Mask` / `F.SilkS`) | Back (`B.Cu` / `B.Mask` / `B.SilkS`) | Isometric 3/4 View |
|---|---|---|
| ![Front](docs/renders/gramophone_front.png) | ![Back](docs/renders/gramophone_back.png) | ![Iso](docs/renders/gramophone_iso.png) |

## Board Specification

- **CAD:** KiCad 10.0 (`Gramophone_PCB.kicad_pro`, `Gramophone_PCB.kicad_sch`, `Gramophone_PCB.kicad_pcb`, `Gramophone_PCB.kicad_dru`)
- **Size:** `122.60 mm × 180.00 mm` die-cut Art Nouveau silhouette with hollow reverse-C neck cutout (`1,396`-vertex outer loop + `162`-vertex inner cutout, `0` self-intersections)
- **Stackup:** 2-layer `1.6 mm` FR4 core (`1 oz` copper outer layers)
- **Finish:** Matte Burgundy soldermask (`#4A0E17`), Off-White silkscreen (`#F5F0E6`), 2U" ENIG Gold finish
- **Electronics:** None — pure artwork showcase (`0` footprints, `0` symbols, `0` pads, `0` vias, `0` tracks, `0` zones, `0` nets)

## Artwork Layer Mapping

| Tone / Feature | KiCad Layers | Notes |
|---|---|---|
| Bright 24k Gold filigree, horn ribs, tonearm, vinyl grooves, speaker ring, piano keys | `F.Cu` + `F.Mask` (open) | Clipped `>= 0.55 mm` inside all `Edge.Cuts` contours |
| Warm mid-tone burgundy wood-grain & horn shading | `F.Cu` only (`F.Mask` closed) | Subtle copper relief beneath Matte Burgundy mask |
| Translucent amber horn petal interiors | `F.Mask` open (no `F.Cu`) | Bare FR4 windows for backlit amber glow |
| Deep dark burgundy shadows | Bare FR4 under `F.Mask` | Background tone inside cabinet and horn throat |
| Crisp nameplate & control typography | `F.SilkS` (`GRAMOPHONE PCB // REV A`, `VOLUME`, `PITCH`, `TEMPO`, `PLAY`, `MODE`, `C D E F G A B`) | Native KiCad vector text aligned to panel perspective |
| Back side | `B.Cu` + `B.Mask` + `B.SilkS` | Double-ruled ENIG gold border, gold neck-cutout rim, centered mirrored `GRAMOPHONE PCB // REV A` nameplate |

## Verification Summary (`kicad-cli` 10.0.8)

- **ERC (`reports/erc_report.json`):** `0` errors, `0` warnings
- **DRC (`reports/drc_report.json`):** `0` errors, `0` warnings, `0` unconnected items, `0` schematic parity mismatches, `0` invalid outlines
- **Key metrics:** `0` `copper_edge_clearance`, `0` `silk_overlap`, `0` `silk_over_copper`, `0` `text_height` violations

## Source Artwork

- `assets/gramophone_front.jpg` — source front-view burgundy and gold gramophone artwork
