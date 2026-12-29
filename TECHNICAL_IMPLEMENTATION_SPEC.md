# Technical Implementation Specification

**Title:** Rebuilding M2 Motorway Madness terrain & road systems in Three.js (Project: M2 Motorway Rush)
**Source:** Reverse-engineered from `https://phone-test.m2-motorway.pages.dev/play/?phone=1`
**Date:** 2026-12-30
**Confidence:** VERIFIED = from actual data; INFERRED = reasoned; UNKNOWN = not available

---

## 1. Overview

Rebuild an open-world driving world along Pakistan's M2 motorway (Lahore → Islamabad) using Three.js. The original uses:

- **Three.js** rendering (WebGL 2), single fullscreen `<canvas>`.
- HTML/CSS overlay for all UI (not Three.js UI).
- Hostname-encrypted `.m2d` game core (physics, traffic AI, vehicle handling) — contents NOT available for reuse.
- Data resources: route.json (road centerline + segments + rivers + lake + grid), height.dem (terrain elevation grid), plants.webp + plants.json (vegetation atlas), vehicle .m2d files (vehicle geometry, encrypted).

**Missing/encrypted:** vehicle source code, traffic AI, physics constants, vehicle geometry `.m2d` files, ground textures (exact URLs). These must be implemented independently.

---

## 2. Coordinate System & World Scale

### Verified (from route.json grid)

| Parameter | Value | Source |
|---|---|---|
| Grid origin X (x0) | -19968 m | route.json |
| Grid origin Z (z0) | -46752 m | route.json |
| Grid width (nx) | 1106 cells | route.json |
| Grid depth (nz) | 2220 cells | route.json |
| Cell size (G) | 24 m | route.json |
| Height base | 100 | route.json |
| Height scale | 40 | route.json |
| Route point spacing (ds) | 10 m | route.json |

World extent:
- X range: -19968 … (-19968 + 1106×24) ≈ -19968 … 6576
- Z range: -46752 … (-46752 + 2220×24) ≈ -46752 … 6528

Route runs from Lahore (point 0) to Islamabad (point 5573). First point approx (0, 208, 0); last point approx (-13463, 651, -39510).

**Implementation:** Use Three.js `BufferGeometry` with world units = meters. Center the world or offset camera so coordinates stay in float32-safe range (~±100k is fine for Three.js).

---

## 3. Road System

### 3.1 Road centerline — VERIFIED (route.json)

Structure:
```json
{
  "x": [5574], "y": [5574], "z": [5574],  // route polyline (m)
  "ds": 10,                                // approx point spacing (m)
  "segs": [6],                             // named road segments
  "grid": {...},
  "rivers": [4],
  "lake": {...}
}
```

Segments:
| Name | i0 | i1 | km0 | km1 | offset |
|---|---|---|---|---|---|
| lahore | 0 | 687 | 8.5 | 15.5 | 0 |
| chenab | 688 | 1167 | 128.5 | 133.5 | 17.79 |
| jhelum | 1168 | 1665 | 198 | 203 | 13.11 |
| saltrange | 1666 | 4233 | 218 | 244 | -33.99 |
| potohar | 4234 | 4777 | 293 | 298.5 | 274.17 |
| islamabad | 4778 | 5573 | 342 | 350 | 116.61 |

**Implementation:**
1. Load `route.json`, build a `THREE.CatmullRomCurve3` or `THREE.CubicBezierCurve3` through the 5574 (x,y,z) points — OR keep as polyline with linear segments.
2. Compute cumulative arclength `s` per point: `s[i+1] = s[i] + distance(p[i], p[i+1])`.
3. Store per-point: position, tangent (normalize p[i+1]-p[i-1]), normal/frame via Frenet or parallel-transport frame.
4. Road width: UNKNOWN (not in route.json). Estimate ~14-20 m (single carriageway ~7 m/lane, motorway ~2 lanes). Must be tuned visually.

### 3.2 Road mesh generation — UNKNOWN geometry

**INFERRED approach (original):**
- Road likely extruded along centerline with constant width, banked per segment curvature, with surface texture (`asphalt` + normal map).
- Edge lines / lane markings likely separate thin meshes or decals.

**Rebuild recipe:**
```
function buildRoad(centerline, width):
  for each segment i -> i+1:
    tangent = normalize(p[i+1] - p[i])
    normal  = perpendicular(tangent, worldUp)  // road cross direction
    quad = [p[i] - w*normal, p[i] + w*normal, p[i+1] + w*normal, p[i+1] - w*normal]
    push quad vertices + UVs
  merge into single BufferGeometry (Indexed)
```
- Elevation: sample heightmap at road center to drape road onto terrain (y = terrain(x,z) + roadThickness).
- Material: `MeshStandardMaterial` with asphalt albedo + normal + roughness. Use `side: DoubleSide` not needed (road faces up).

---

## 4. Terrain System

### 4.1 Heightmap — VERIFIED (height.dem)

- Format: **big-endian int16**, row-major, 1106 (nx) × 2220 (nz).
- Size: 1106×2220×2 = 4,910,640 bytes ✓ exact match.
- Height values: raw int16 in range [-32761, +32628]; convert via `height = base + raw/scale`? OR `height = raw * scale + base`? **UNKNOWN** mapping from int16 to world meters.
  - route.json gives `base: 100, scale: 40`. Likely: `worldY = base + (rawInt16 / 32767) * scale`? or `worldY = rawInt16 * scale + base`? Cannot confirm without source. Route point 0 y=207.8 ≈ terrain base area. Grid cell at origin maps to x0=-19968,z0=-46752.
  - Suggested: `heightMeters = (rawInt16 / 32767.0) * 40 + 100`? But raw values go ±32000 which would give huge range ±128000 m — implausible for terrain.
  - Alternative: int16 values already ARE height in some unit; `worldY = rawInt16 / 100 + base`? At raw≈10000, y≈200 → matches route point y≈208. So **heightMeters = base + raw/100** is plausible. UNKNOWN without source confirmation.

### 4.2 Terrain mesh — INFERRED

Build a `PlaneGeometry(1106*24, 2220*24, 1105, 2219)` then displace vertex Y by sampled heightmap. Or build custom `BufferGeometry` with 1106×2220 vertices and index buffer.

- Position each vertex at: `x = x0 + i*G`, `z = z0 + j*G`, `y = height(i,j)`.
- Compute normals analytically from height differences (or use `computeVertexNormals()`).
- Texture: tri-planar or single ground texture with detail blending by slope/height.

**Terrain chunking/LOD — UNKNOWN:**
Original likely chunks terrain for frustum culling / LOD (grid is 2.4M vertices — too many for one draw). Recommended: split into chunks (e.g., 64×64 cells per chunk), frustum-cull, render near chunks full LOD, far chunks lower LOD or impostors.

---

## 5. Vehicle System (to be implemented independently)

**UNKNOWN from source** (encrypted .m2d). Must build from scratch:

- Vehicle chassis as `BoxGeometry`/`CylinderGeometry` composite or loaded GLTF.
- Wheel colliders: raycast vehicle (Three.js has no built-in vehicle physics; use a physics library like Cannon-es / Rapier / Ammo, or implement simple raycast suspension).
- Inputs: steer, throttle, brake, handbrake (HTML/CSS touch controls already mapped in CSS: #steer, #pedals, #hand).
- Camera follow: chase camera behind vehicle, with look-ahead along road tangent. UNKNOWN original parameters (distance, height, lag, FOV).

---

## 6. Vegetation System — VERIFIED atlas format

### Plant atlas — VERIFIED (plants.json + plants.webp)

Structure (verified):
```json
{
  "cards": {
    "euc": [{uv:[u0,v0,u1,v1], ang, off, W, H, z0}, ...],   // eucalyptus
    "aca": [...],                                              // acacia
    "scr": [...],                                              // scrub
    "gra": [...],                                              // grass
    "ree": [...]                                               // tree
  },
  "far": {
    "euc": [[u0,v0,u1,v1], ...],   // far LOD UVs
    "aca": [...],
    "scr": [...]
  }
}
```

- `plants.webp`: 2,914,804 bytes texture atlas.
- UVs normalized 0-1.
- `W`,`H`: card world width/height (m). `ang`: rotation (rad). `off`: lateral offset (m). `z0`: vertical offset.

**Implementation:**
1. Load `plants.webp` as `THREE.Texture`.
2. For each card type, create an `InstancedMesh` using a plane/quad geometry with UV sub-rect from atlas.
3. Place instances along route at intervals (deterministic pseudo-random placement seeded by route position).
4. Use `far` UVs for distant LOD (lower-detail card variant).

**Vegetation placement algorithm (INFERRED):** deterministic scatter along route centerline +/- lateral offset, density per biome segment. UNKNOWN exact density/rules — tune to match visual.

---

## 7. Water (rivers + lake) — VERIFIED data

route.json `rivers` (4): Ravi, Chenab, Jhelum, Soan — each with `name, i0, i1, x, z, dx, dz, half, level, road, len`.
route.json `lake`: `{x, z, r, level}` — circular lake near Islamabad/Salt Range.

**Implementation:**
- Rivers: extrude a quad strip along direction `(dx,dz)` from route index `i0` to `i1`, at water level `level`, width `2*half`. `level` ≈ `road` + ~10 m (river surface slightly below road).
- Lake: circular disc / cylinder at `(x,z)`, radius `r`, height `level`.
- Material: `MeshStandardMaterial` with `transparency`, `roughness: 0.1`, `metalness: 0.8`, envMap reflections, animated normal for flow (rivers).

---

## 8. UI Overlay (already available — reuse structure)

The original UI is pure HTML/CSS (`#ui` div), verified in `game-wcxXX-3V.css`. For your Three.js project you can reuse the same DOM-overlay approach:

- HUD: speedometer (svg), position, location, cash, mini-map.
- Menu: car selector, setup (weather, traffic), start button.
- Map panel with route segments and service areas.
- Touch controls: steering pad, pedals, handbrake (phone media queries).

Recommendation: keep UI in HTML/CSS overlaid on the Three.js canvas (same as original), rather than Three.js CSS2DRenderer/SpriteText.

---

## 9. Asset Pipeline Summary

| Asset | Source | Format | Action |
|---|---|---|---|
| Route centerline | route.json | JSON | Load, build curve |
| Terrain heightmap | height.dem | int16 BE, 1106×2220 | Parse, build displaced plane/chunks |
| Road segments/rivers/lake | route.json | JSON | Extrude quads/discs |
| Vegetation atlas | plants.webp + plants.json | WEBP + JSON | InstancedMesh billboards |
| Vehicle geometry | vehicle .m2d | UNKNOWN (encrypted) | Build GLTF/Box composite independently |
| Ground textures | /play/tex/<name>_a.jpg + _n.jpg | UNKNOWN | Source CC0 asphalt/grass/rock textures independently |
| Icons | icon-32/192/512.png | PNG | Reuse or replace |

---

## 10. Recommended Three.js Implementation Steps

1. **Setup:** Scene, PerspectiveCamera (FOV ~60), WebGLRenderer (antialias, pixelRatio), OrbitControls disabled during drive, custom chase camera.
2. **Terrain:** Parse height.dem (DataView big-endian int16). Build chunked displaced plane. Apply ground material.
3. **Road:** Load route.json → CatmullRomCurve3 → extrude road mesh with width + lane markings. Drape to terrain.
4. **Water:** Rivers + lake quads at verified levels.
5. **Vegetation:** InstancedMesh billboards from plants.webp atlas + plants.json UVs; place along route.
6. **Vehicle:** Build simple car mesh; implement raycast vehicle physics (or integrate Cannon-es/Rapier).
7. **Camera:** Chase cam following vehicle with road-tangent lookahead.
8. **UI:** HTML/CSS overlay (reuse verified structure) for HUD/menu/controls.
9. **Loop:** requestAnimationFrame; update physics → vehicle → camera; render.

---

## 11. Things That Cannot Be Reproduced from Source (Unknown)

- Exact road width, lane count, banking, surface material parameters.
- Exact int16→meters height mapping.
- Vehicle mass, suspension, traction, gear ratios.
- Traffic AI spawning/despawning/lane-change logic.
- Terrain chunk size / LOD thresholds.
- Ground texture albedo/normal map images (exact filenames unknown).
- Vehicle geometry .m2d files.

These must be designed/tuned independently.
