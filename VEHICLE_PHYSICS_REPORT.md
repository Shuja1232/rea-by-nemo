# Vehicle Physics Report — Motorway Madness

**Status: UNKNOWN (source encrypted)** — no vehicle physics source available.

## What is known

- Inputs (from CSS/JS/UI, VERIFIED):
  - Steering: touch steering pad (`#steer`), wheel options.
  - Throttle/brake: pedals (`#pedals`), handbrake (`#hand`).
  - Vehicle selection: car cards (images + names) in setup panel.
- Rendering dependencies (VERIFIED): Three.js classes for vehicle rig; source references `vCar` style variables, vehicle mesh construction snippets in decrypted source (e.g., material with vertexColors, roughness 0.46, metalness 0.7, side 2 for a mesh).
- Physics engines: no evidence of a specific physics library (no Cannon/Rapier/Ammo references found in decrypted source). **UNKNOWN.**

## Rebuild guidance (TECHNICAL_IMPLEMENTATION_SPEC.md §9)

Build a composite vehicle from primitives or GLTF; implement simple kinematic steering (steering angle → yaw rate), longitudinal acceleration/braking with drag, wheel-ground collision via raycast (ground detection at y≈0), and chase camera. Tune constants freely.

## Unknowns

- Mass, drag, engine power curve, gear ratios, suspension stiffness/damping, traction/road surface friction.
- Vehicle count and specific `.m2d` geometry files (codes listed in FILE_INVENTORY.csv).
