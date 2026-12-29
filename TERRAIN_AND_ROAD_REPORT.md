# Terrain & Road Report — Motorway Madness

All data VERIFIED from actual fetched resources.

## Route Centerline (route.json)

- **5,574 points**, x/y/z float arrays, ~10 m spacing (ds=10).
- Start (Lahore): point 0 ≈ (0, 207.8, 0)
- End (Islamabad): point 5573 ≈ (-13463.3, 650.7, -39510.3)

### Segments

| Name | Point range | km range | offset |
|---|---|---|---|
| lahore | 0–687 | 8.5–15.5 | 0 |
| chenab | 688–1167 | 128.5–133.5 | 17.794 |
| jhelum | 1168–1665 | 198–203 | 13.110 |
| saltrange | 1666–4233 | 218–244 | -33.990 |
| potohar | 4234–4777 | 293–298.5 | 274.174 |
| islamabad | 4778–5573 | 342–350 | 116.610 |

### Rivers (crossings)

| River | Route indices | Center (x,z) | Direction (dx,dz) | Half-width | Water level | Road level | Length |
|---|---|---|---|---|---|---|---|
| Ravi | 244–315 | (-1463.9, -2179.6) | (-0.727, -0.687) | 305.73 | 205.99 | 215.49 | 6800 |
| Chenab | 934–1031 | (-4600.7, -8367.0) | (-0.285, -0.958) | 415.38 | 203.33 | 212.83 | 6800 |
| Jhelum | 1368–1450 | (-4767.9, -12600.2) | (0.009, -1.000) | 350.88 | 201.01 | 210.51 | 6800 |
| Soan | 4428–4474 | (-3655.9, -36762.5) | (-0.878, -0.479) | 198.23 | 604.82 | 614.32 | 2600 |

Note: `road` is consistently `level + 9.5` — bridge deck height above water.

### Lake

- Center: (-2055.65, -33676.52), radius 629.60, level 606.15

## Terrain Grid (height.dem)

- 1106 × 2220 int16 big-endian cells, 24 m per cell.
- Origin: (-19968, -46752). Extent ≈ X: -19968…6576, Z: -46752…6528.
- Grid size: 1106×2220×2 bytes = 4,910,640 bytes — exact match with file size.
- Raw int16 range: -32761…32628.
- Grid metadata from route.json: base=100, scale=40.
- Exact raw→meters mapping: UNKNOWN (encrypted source), plausible candidates documented in TECHNICAL_IMPLEMENTATION_SPEC.md.

## Plant Atlas

- Image: plants.webp (2.9 MB atlas)
- Data: plants.json — cards (euc, aca, scr, gra, ree) with UV rects, angle, offset, W/H in meters, z0; `far` LOD variants for euc/aca/scr.

## Unknowns

- Road width / lane configuration — not present in route.json.
- Ground texture filenames (pattern `<name>_a.jpg` / `<name>_n.jpg` — albedo/normal; names include asphalt, grass, dirt, rock, gravel, concrete, rock2 from source texture name array, plus Poly Haven CC0 credits: asphalt_04, rock_face_03, leafy_grass, rocky_terrain_02, dry_ground_rocks).
- Terrain chunking/LOD parameters.
