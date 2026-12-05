# kcaa 0.2.15 / d6c638b — figures for issues #356, #357, #358, #359, #361

Board behind every figure: 2-layer 70 x 46 mm, 76 footprints, 0402/0603 passives,
QFN-28 at 0.4 mm pitch, USB-C 16-pin at 0.65 mm pitch, `min_clearance 0.2`,
`min_track_width 0.2`. Renders were produced with `kicad-cli pcb export pdf` +
`pdftoppm -r 900`, so 1 mm = 35.457 px and millimetre coordinates in the text map
linearly onto the pixels.

| figure | issue | shows |
|---|---|---|
| `356_bootstrap_errors.png` | #356 | the two tool responses on a project without `board.design_settings.rules`, plus the downstream routing failure |
| `357_silk_before_after.png` | #357 | identical board, refdes 1.0 mm vs 0.6 mm: 33 references on pads / 26 colliding pairs → 0 / 0 |
| `358_wedges.png` | #358 | 125 pairs, 47 routed, then 17 kill-9 restarts in 8 min: every round dies on a 25 s pns timeout |
| `359_direction.png` | #359 | C12.1 → U1.20 fails, U1.20 → C12.1 succeeds, with the pad geometry that makes `0.0000 mm` impossible |
| `361_overview.png` | #361 | the four defect clusters on the board |
| `361_site1_r5.png` | #361 | `/5V_SENSE` 0.2 mm track entering the `/3V3` pad of R5 (0.01 mm copper overlap) |
| `361_site2_d4.png` | #361 | `/3V3` track ending inside pad 3 of D4, a different net |
| `361_site3_r7.png` | #361 | `Net-(D2-BK)` track into pad 2 of R7 (`/LED_G`) |
