# LICENSES / provenance: rc9.4 #44 art v2.7 (Concept Artist)

All assets are **our own procedural art** (numpy, scipy, Pillow; permissive BSD/HPND tools). No outside images, photos, textures, fonts or 3D models are in any asset. (The review-only annotated mocks, coverage scan legend and contact sheet use the system DejaVu Sans font for rulers and captions; it is not part of any game asset.)

This is a JSON-only cover fix. Every game PNG is a pixel-identical copy of the v2.6 file (itself our own work, as previously licensed).

| Asset | Source | License |
|---|---|---|
| hue_south_fill_tile / hue_north_fill_tile _v2_7 (512 and 1024) | pixel-identical copies of the v2.6 tiles (our own) | Own work (LCO) |
| hue_bank_south_v2_7 / hue_bank_north_v2_7 | pixel-identical copies of the v2.6 bands (our own) | Own work |
| citadel_wall_tile / citadel_wall_corner / flag_tower / truong_tien_overlay _v2_7 (1x, 2x) | pixel-identical copies of the v2.4 sprites (our own), already passed | Own work |
| south_fill_v2_7.json, north_fill_v2_7.json, landmarks_v2_7.json | cover-area update; placements unchanged from v2.5 | Own work |
| checks/*, contact_sheet_v2_7.png | `src/mock_v2_7.py`, `src/coverage_scan_v2_7.py`, `src/finalize_v2_7.py`. Review only | Own work |

- The mocks also use, untouched: v2.2 LCU sprites, v2.1 wake and bow-spray (all our own). The LD layout json v1.5.3 is read for coordinates only.
- **Poly Haven / CC0:** none used.
- **AI use:** no image-generation model and no AI-generated pixels. An AI assistant (Grok Bot, as the Concept Artist) wrote and ran the scripts and self-reviewed the output.
- **Markings:** no labels, hull numbers, figures, vehicles or sampans on any asset.
- v1, v2, v2.1, v2.2, v2.3, v2.4, v2.5 and v2.6 are untouched.
- **RAM gate:** every render went through `src/ramgate.sh` (>= 4096 MB MemAvailable or abort; nice 19).
