# Unknown & Unresolved Items

Items that could not be verified from publicly accessible resources.

---

## 1. Full plaintext game source

**Status: UNKNOWN (cannot extract)**

- The `.m2d` game core (`/play/assets/53a447e0038742e7.m2d`) is encrypted with AES-GCM + gzip.
- Decryption verified only for hostname `m2-motorway.pages.dev`. The request URL host is `phone-test.m2-motorway.pages.dev`, which binds a different key, so full source (physics, traffic AI, vehicle handling) is not readable from this host.

## 2. Vehicle .m2d files

**Status: UNKNOWN (URL base path not confirmed)**

- Source contains `fetch(\`m/\${t[0]}\`.m2d)` style references.
- Vehicle codes observed: `2, 8f, 8, 25d, 39, f7, fa, 4, f, 3c9`.
- Attempts to fetch `/play/m/<code>.m2d` returned 404. Base path not determined.

## 3. Ground texture files

**Status: UNKNOWN (exact URLs not confirmed)**

- Source references `/play/tex/<name>` with `_a.jpg` / `_n.jpg` suffixes (albedo/normal).
- Texture name candidates from source arrays: `terrain, ground, grass, dirt, rock, asphalt, gravel, concrete, rock2, leaf, imp, prop`.
- Attempts to fetch common `<name>.webp`/`.png` returned 404. Exact filenames not confirmed.

## 4. Vehicle thumbnails & metadata

**Status: UNKNOWN**

- CSS references car thumbnails via `img` in car selection panels.
- Thumbnail URLs not extractable from static HTML/CSS/source without full source.

## 5. Plants.json base path

**Status: RESOLVED (found)**

- Correct URL: `https://phone-test.m2-motorway.pages.dev/play/tex/plants.json` (not `/play/plants.json`).

## 6. Multiplayer / API endpoints

**Status: PARTIALLY known**

- Source references `fetch(\`/api/a/save\`)` and `/api/a/admin`.
- Backend availability not verified.

## 7. Traffic AI, vehicle physics constants, LOD thresholds

**Status: UNKNOWN (inside encrypted source)**

---

## 8. What WAS resolved

- Site loads (HTTP 200).
- Page HTML, CSS, bootstrap JS, manifest, icons, thumbnail fetched and saved.
- route.json (5,574 points, 6 segments, 4 rivers, lake) fetched and parsed.
- height.dem (int16 1106×2220) fetched and parsed.
- plants.webp + plants.json fetched.
- terrainWorker JS fetched.
- .m2d game core fetched (encrypted) — decryption key requires correct hostname.
