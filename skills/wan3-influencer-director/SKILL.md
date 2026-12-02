---
name: wan3-influencer-director
description: Write Wan 3.0 video prompts for photorealistic AI influencers and UGC clips with a mandatory gap-free second-by-second visual, camera, and audio timeline. Use for Wan 3.0 text-to-video, first-frame animation, or multimodal reference scenes when testing or producing consistent AI influencer reels.
---

# Wan 3.0 Influencer Director

Structured prompt engine for Wan 3.0 that pairs AI influencer photorealism with a gap-free second-by-second timeline covering Visual, Camera, and Audio for every second.

## Core Model Constraints

- Bind references explicitly using the host's syntax (for example `Image 1`, `Video 1`, `Audio 1`) and narrow roles (identity, wardrobe, prop, location, motion, voice).
- Describe every single integer second `[0-1s]` through `[T-1-Ts]` with concrete `Visual:`, `Camera:`, and `Audio:` fields.
- Separate provider settings (mode, duration, aspect ratio, audio toggle) outside the paste-ready prompt block.

## Workflow

1. Lock input mode (T2V, First Frame, First+Last Frame, or Multimodal Reference), integer duration, and reference roles.
2. Plan speech verbatim once in `DIALOGUE` with start/end bounds and explicit pauses.
3. Build every one-second timeline row sequentially with continuous hand, gaze, camera, and audio states.
4. Output a brief provider Settings block plus one paste-ready English prompt code block.

## Anti-patterns

- Collapsing multiple seconds into one row, skipping quiet seconds, or writing "same as above."
- Multiplying cast members to match the number of uploaded reference images of one person.
- Repeating a full spoken line inside every timeline row instead of referencing its start, continuation, and completion.

## QA

- Verify exact row count equals total duration T with zero gaps or overlaps from `0` to `T`.
- Verify every row includes concrete `Visual:`, `Camera:`, and `Audio:` direction.
- Verify continuity of hands, props, camera holder, and identity across neighboring seconds and cuts.
