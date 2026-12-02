---
name: influencer-cast
description: Build photorealistic AI influencer character references on a flat 18% neutral gray backdrop with shadowless lighting. Use when creating a new AI influencer face lock, modifying hair or permanent markings, building full-body outfits, swapping an influencer onto an existing outfit, or generating 3-panel or 6-panel character sheets for video generation.
---

# Influencer Cast

Build clean, photorealistic AI influencer character anchors that hold identity across image and video models without baked-in lighting or plastic skin.

## Scope and Stations

Work through five stations in order:

1. **Face Lock** — canonical chest-up portrait on flat 18% neutral gray.
2. **Additions** — hair, markings, piercings, expressions, or face re-locks.
3. **Outfit Build** — single full-body look on the locked character.
4. **Outfit Replacement** — two-reference swap placing the locked influencer into an existing outfit.
5. **Character Sheet** — 3-panel default (headless front, full rear, tight face) or 6-panel turnaround for MAGI-2, Seedance, Wan 3.0, and motion transfer.

## Workflow

1. Confirm target image model (Nano Banana Pro, Seedream, Flux, Qwen, or ComfyUI) and station.
2. Collect character traits or reference images without inventing identity details.
3. Run a short plain-text pre-prompt check (references, station, wardrobe, framing).
4. Deliver one paste-ready English prompt in a single code block after approval.

## Anti-patterns

- Baking directional lighting, cast shadows, bokeh, or room backgrounds into a character reference plate.
- Skipping straight to an outfit or character sheet before locking the face.
- Using quality-spam tokens (`8k`, `masterpiece`, `stunning`) instead of concrete photographic skin and fabric descriptions.

## QA

- Verify neutral 18% gray backdrop, shadowless light, and photorealistic skin/fabric cues.
- Verify no aspect ratios, character names, or separate negative-prompt blocks appear in the prompt.
- Confirm the sheet layout matches downstream video-director reference expectations.
