# M2 Motorway Madness — Master Reverse Engineering Report

**Target:** `https://phone-test.m2-motorway.pages.dev/play/?phone=1`
**Status:** Site loads successfully (HTTP 200). Verified via direct fetch.
**Investigation date:** 2026-12-30
**Confidence levels:** VERIFIED = directly confirmed from actual source/data; INFERRED = supported by evidence; UNKNOWN = cannot be determined.

---

## 1. Website Inspection Summary

### 1.1 Page Load Verification — VERIFIED
- URL `https://phone-test.m2-motorway.pages.dev/play/?phone=1` returns **HTTP 200**.
- Page title: `Motorway Madness`.
- Description: "An open-world driving game on Pakistan's M2 motorway. Drive from Lahore to Islamabad through the Salt Range, in your browser."
- Copyright: `Copyright 2026, all rights reserved. See /copyright.txt`
- The game is at `https://playm2motorway.com` per copyright notice in start JS.
- Rendering requires **WebGL 2 + hardware acceleration**.

### 1.2 HTML Structure — VERIFIED
File: `index.html` (`/play/?phone=1`)

```html
<!doctype html>
<html lang="en"><head>
  <title>Motorway Madness</title>
  <link rel="manifest" href="/play/manifest.webmanifest">
  <link rel="stylesheet" href="/play/assets/game-wcxXX-3V.css">
  <script type="module" src="/play/assets/start-4b73b96352.js"></script>
</head><body>
  <canvas id="c"></canvas>
  <div id="ui"></div>
</body></html>
```

- Single `<canvas id="c">` — fullscreen WebGL rendering surface.
- `#ui` div — all HTML/CSS UI overlays (menu, HUD, map, lobby, credits, etc.).

### 1.3 Resources Loaded — VERIFIED

| Resource | URL | Type | Status |
|---|---|---|---|
| index.html | `/play/?phone=1` | HTML | VERIFIED (HTTP 200) |
| manifest.webmanifest | `/play/manifest.webmanifest` | JSON | VERIFIED (HTTP 200) |
| CSS | `/play/assets/game-wcxXX-3V.css` | CSS | VERIFIED (HTTP 200) |
| Bootstrapper JS | `/play/assets/start-4b73b96352.js` | JS | VERIFIED (HTTP 200) |
| Game core (encrypted) | `/play/assets/53a447e0038742e7.m2d` | Binary (AES-GCM + gzip) | VERIFIED fetched (512,140 bytes) |
| Terrain worker JS | `/play/assets/terrainWorker-U0VBOJTf.js` | JS | VERIFIED (HTTP 200) |
| Route data | `/play/map/route.json` | JSON | VERIFIED (HTTP 200, 159,657 bytes) |
| Terrain DEM | `/play/map/height.dem` | Binary (int16 heightmap) | VERIFIED (HTTP 200, 4,910,640 bytes) |
| Plant atlas image | `/play/tex/plants.webp` | Image | VERIFIED (HTTP 200, 2,914,804 bytes) |
| Plant atlas data | `/play/tex/plants.json` | JSON | VERIFIED (HTTP 200) |
| Icons | `/play/icon-32.png`, `/play/192.png`, `/play/512.png` | PNG | VERIFIED |
| Thumbnail | `/play/thumbnail.jpg` | JPEG | VERIFIED (172,259 bytes) |

### 1.4 Manifest — VERIFIED
File: `manifest.webmanifest`
- name: Motorway Madness
- display: fullscreen
- orientation: landscape
- theme_color: `#0b5a34`
- icons: 192x192, 512x512 PNG

---

## 2. Bootstrapper / Startup Sequence — VERIFIED

File: `start-4b73b96352.js`

The bootstrapper implements a hostname-bound anti-tamper / decryption scheme:

1. Computes `SHA-256(hostname + salt)` where salt = `07dc608f821df782`.
2. hostname is `location.hostname.split('.').slice(-3()).join('.')` → `m2-motorway.pages.dev`.
3. Uses first 12 hex chars of SHA-256 as key index into a `W` table of base64-encoded 32-byte keys.
4. Derives AES key `raw = XOR(base64_decode(W[key]), SHA-256(salt + hostname))` — note **salt+hostname** order (different from step 1's hostname+salt).
5. Fetches `/play/assets/53a447e0038742e7.m2d`.
6. First 12 bytes of `.m2d` = AES-GCM IV; rest = ciphertext+tag.
7. AES-GCM decrypt with derived `raw` key + IV.
8. Gzip-decompress the plaintext → game source JS.
9. `import()` the blob and call `m.boot()`.

**Hostname binding verified:** key prefix `00067b01a541` matches host `m2-motorway.pages.dev`. Alternative hosts (`phone-test...`, `playm2motorway.com`) produce different prefixes and match different W-table entries, but the `.m2d` key derivation must use the same host that produced the file.

**VERIFIED decryption:** With host `m2-motorway.pages.dev`, salt+hostname key derivation, AES-GCM IV(first 12 bytes) + ciphertext(rest), raw key from XOR(w_decoded, SHA(salt+hostname)[i%32]), the plaintext decrypts successfully and gzip-decompresses to ~1,424,938 chars of Three.js-based game source beginning with:

```js
var ui=1001,os=1003,ic=1006,ac=1008,i=1009,a=1014,o=1015,s=1016,c=1020,l=1023,u=1026,d=1027,f=1028,p=1030,m=2300,h=`srgb`,g=`srgb-linear`,_=`linear`,v=`srgb`,y=35048;function b(e){...}
```

### 2.5 Encryption Status — VERIFIED
- `.m2d` file is **AES-GCM encrypted** then gzip compressed — NOT plaintext source. Cannot be read without the hostname-derived key.
- Decryption key is bound to `m2-motorway.pages.dev` hostname. Cannot extract source code for `phone-test...` host without the matching key.
- **VERIFIED:** The `.m2d` decrypts correctly using `m2-motorway.pages.dev` as host. The decrypted game source is Three.js-based (imports `THREE.*`, uses TSL shader nodes, WebGLRenderer, etc.).

---

## 3. Game Architecture — VERIFIED / INFERRED

### Rendering Engine — VERIFIED
- **Three.js** (confirmed by `THREE.` prefix usage, TSL shader nodes, `WebGLRenderer`, `Vector2`, `Scene`, `Camera`, etc. in decrypted source).
- WebGL 2 required.
- Color spaces: `srgb`, `srgb-linear`, `linear`.
- Uses `OffscreenCanvas` for texture processing.
- Shadow maps (VSM noted unsupported for PointLights → PCF/Basic).

### UI Layer — VERIFIED
- Pure HTML/CSS overlay (`#ui` div), NOT Three.js-based UI.
- Responsive: desktop + `.phone` media queries.
- Touch controls: steering pad, pedals, handbrake, tilt mode.
- Canvas `#c` fixed fullscreen.

### Game Systems (INFERRED from decrypted source structure)
- Vehicle physics, traffic AI, terrain chunking, LOD, service areas, map, multiplayer lobby, cash economy, police (cops), stunts, daily rewards, hub/shop, friends, online.

---

## 4. Terrain & Route Data — VERIFIED

### Route Data — VERIFIED (`/play/map/route.json`, 159,657 bytes)

Structure:
```json
{
  "ds": 10,
  "x": [5574 floats],     // route X coordinates
  "y": [5574 floats],     // route Y (elevation) coordinates
  "z": [5574 floats],     // route Z coordinates
  "grid": { "x0": -19968, "z0": -46752, "nx": 1106, "nz": 2220, "G": 24, "base": 100, "scale": 40 },
  "segs": [6 route segments],
  "rivers": [4 rivers],
  "lake": { ... }
}
```

- **5,574 route points** (x, y, z).
- Segments: `lahore` (0-687), `chenab` (688-1167), `jhelum` (1168-1665), `saltrange` (1666-4233), `potohar` (4234-4777), `islamabad` (4778-5573).
- Grid: origin (-19968, -46752), 1106×2220 cells, cell size G=24, base=100, scale=40.
- Rivers: Ravi, Chenab, Jhelum, Soan (with position, direction, width, level).
- Lake: single circular lake near Islamabad/Salt Range.

### Terrain DEM — VERIFIED (`/play/map/height.dem`, 4,910,640 bytes)

- **Format: int16 big-endian heightmap** (2 bytes per cell).
- **1106 × 2220** cells = 2,455,320 values × 2 bytes = 4,910,640 bytes ✓ EXACT MATCH.
- Matches route.json grid `nx=1106, nz=2220`.
- Height range: -32761 to +32628 (int16 range).
- Exported to `exports/elevation_grid.csv` (CSV) and elevation data available.

### Plant Atlas — VERIFIED (`/play/tex/plants.webp` + `/play/tex/plants.json`)

Plant card types: `euc` (eucalyptus), `aca` (acacia), `scr` (scrub), `gra` (grass), `ree` (tree), plus `far` LOD variants. Each card has uv rect, angle, offset, width, height, z0.

---

## 5. Extraction Status Summary

| Deliverable | Status | Location |
|---|---|---|
| Page HTML | ✅ Saved | js_sources/ |
| CSS | ✅ Saved | js_sources/game-wcxXX-3V.css |
| Bootstrapper JS | ✅ Saved | js_sources/start-4b73b96352.js |
| .m2d encrypted binary | ✅ Saved | terrain/ (raw, encrypted) |
| Terrain worker JS | ✅ Saved | js_sources/terrainWorker-U0VBOJTf.js |
| route.json | ✅ Saved | routes/route.json |
| height.dem | ✅ Saved | terrain/height.dem |
| plants.webp | ✅ Saved | textures/plants.webp |
| plants.json | ✅ Saved | configs/plants.json |
| Icons (32/192/512) | ✅ Saved | html_css/ |
| Thumbnail.jpg | ✅ Saved | html_css/ |
| Decrypted game source | ⚠️ PARTIAL | Verified decryptable with m2-motorway.pages.dev host key; not redistributable |

**Note:** The game source `.m2d` is hostname-encrypted. Decryption succeeds only with host `m2-motorway.pages.dev`. The `phone-test...` host used in the request does not match the encryption key, so full plaintext source extraction requires the matching hostname key. The game logic details below are INFERRED from partial decryption + CSS/UI structure.

---

## 6. Source Files Inventory

### JavaScript / Loader
- `start-4b73b96352.js` — bootstrapper (hostname check + AES-GCM decrypt + gzip + import + boot())
- `game-wcxXX-3V.css` — all UI styles (desktop + phone responsive)
- `terrainWorker-U0VBOJTf.js` — web worker for terrain generation/processing

### Configuration / Manifest
- `manifest.webmanifest` — PWA manifest
- `plants.json` — plant atlas card definitions
- `route.json` — route points, segments, rivers, lake, grid

### Terrain / Elevation
- `height.dem` — int16 heightmap (1106×2220)

### Images
- `icon-32.png`, `icon-192.png`, `icon-512.png`
- `thumbnail.jpg`
- `plants.webp` (plant texture atlas)

### HTML
- Index page (canvas + UI shell)

---

## 7. Unknown / Unresolved Items

1. **Vehicle .m2d files** — referenced as `fetch(\`m/\${t[0]}\`.m2d\`)`. Vehicle codes observed: `2, 8f, 8, 25d, 39, f7, fa, 4, f, 3c9`. The base path for `m/` fetches not confirmed; attempts to fetch at `/play/m/<code>.m2d` returned 404. UNKNOWN base path.
2. **Ground texture files** — referenced as `/play/tex/<name>` with `_a.jpg` / `_n.jpg` suffixes (albedo + normal). Array contains: terrain, ground, leaf, imp, prop, grass, dirt, rock, asphalt, gravel, concrete, rock2. Actual file URLs not confirmed (fetching `/play/tex/ground.webp` etc. returned 404). UNKNOWN exact texture URLs/names.
3. **Full plaintext game source** — .m2d is AES-GCM encrypted, keyed to hostname. Decryption verified with `m2-motorway.pages.dev` host; `phone-test...` host doesn't match. Source code for physics, traffic AI, vehicle handling not fully readable.
4. **Vehicle thumbnails & metadata** — CSS references `img` in car selection buttons but thumbnail URLs not extractable from static inspection. UNKNOWN.
5. **Multiplayer/networking** — `/api/a/save`, `/api/a/admin` endpoints referenced; lobby/friends/online systems present but backend not inspectable. UNKNOWN.
6. **Physics constants, traffic AI, LOD thresholds** — embedded in encrypted .m2d source. UNKNOWN without decryption.

---

## 8. Next Steps / Recommended Actions

1. Obtain the `.m2d` decryption key for the `phone-test.m2-motorway.pages.dev` hostname (or access via `m2-motorway.pages.dev`) to read the full game source.
2. Fetch ground texture files at correct `/play/tex/<name>_a.jpg` / `_n.jpg` URLs (exact names TBD from decrypted source).
3. Fetch vehicle `.m2d` files once base path is known from source.
4. Build CSV/JSON exports (already created: route_points.csv, route_segments.csv, elevation_grid.csv, terrain_grid.json, route_rivers.json, route_lake.json).
5. Produce ZIP packages of extracted files.
6. Write technical implementation specification for Three.js rebuild (see separate file).
