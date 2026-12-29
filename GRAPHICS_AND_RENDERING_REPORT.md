# Graphics & Rendering Report — Motorway Madness

## Verified (from CSS + decrypted source + engine identification)

- Engine: **Three.js** (WebGL 2). Evidence: `THREE.` prefixes, `WebGLRenderer`, TSL shader node snippets (`#include <fog_vertex>`, `#include <map_fragment>`, textureLod, uniforms), `OffscreenCanvas` texture processing, color spaces srgb/srgb-linear/linear.
- Single fullscreen `<canvas id="c">`; all UI is HTML/CSS overlay in `#ui` div.
- Shader features present in source: fog (`fog_vertex`), map/roughness/metalness emissive maps, texture LOD (`textureLod(...,0.)`), neural query shaders (embedded GLSL), tri-planar-ish map UVs (`mix(FU[tq].xy,...)` pattern).
- Shadow maps configured (VSM unsupported for PointLights per error strings).
- Post-processing: `OffscreenCanvas` 2D for texture atlas slicing; no evidence of full post-processing pipeline (Bloom etc.) not confirmed.

## Terrain rendering

- Terrain from height.dem (int16 grid) + ground textures (filenames unknown).
- Vegetation via instanced billboards from plants.webp/plants.json.

## Unknowns

- Shader pass list, sky/fog color/density, draw distance/LOD thresholds, render order, post-processing stack, exact texture asset filenames.
