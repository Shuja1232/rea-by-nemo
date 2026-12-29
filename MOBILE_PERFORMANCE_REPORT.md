# Mobile Performance Report — Motorway Madness

## Verified

- `?phone=1` parameter present; CSS has extensive `.phone` media queries (touch controls: steering pad, pedals, handbrake, tilt, wheel controls).
- `touch-action:none` and viewport-fit=cover in phone mode.
- WebGL 2 requirement (stated in game error messages).
- OffscreenCanvas used for texture processing; likely memory-conscious design for mobile.

## Unknowns

- FPS targets, LOD distance, texture compression settings, frame budget, device detection logic — inside encrypted source / not verifiable.
