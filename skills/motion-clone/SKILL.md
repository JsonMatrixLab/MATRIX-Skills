---
name: motion-clone
description: Write AI influencer character-swap and viral reel motion-transfer prompts across MAGI-2, Seedance 2.5, Wan 3.0, and Higgsfield Genjutsu. Use when transferring movement, choreography, or camera motion from a reference reel onto a locked AI influencer while preserving identity, wardrobe, physics, and exact mouth-lock rules.
---

# Motion Clone

Dedicated character-swap and viral reel motion-transfer skill for AI influencers, supporting multi-model video-reference workflows from one unified production spine.

## Supported Modes and Models

- **Model adapter (Step 0):** MAGI-2 (`@video1` + `@imageN` / Elements), Seedance 2.5 (`@video1` + `@imageN` / Elements), Wan 3.0 (`Video 1` + `Image N`), or Higgsfield Genjutsu (separate untagged motion video + `<<<image_N>>>`).
- **Transfer forms:**
  1. **Character Swap (Same World)** — keep motion, camera, and setting feel while locking the AI influencer's face, body, and outfit.
  2. **Motion Copy (New Location)** — keep performer movement and timing inside a new environment plate.
  3. **Motion Copy + New Camera** — keep body motion while rebuilding natural handheld smartphone/creator camera movement.
  4. **Camera Copy** — carry only the reference video's camera path onto a fresh scene.

## Workflow

1. Inspect the reference video (performer count, screen positions, duration, speech/mouth state, camera, ground surface).
2. Lock target model, transfer form, and hard mouth lock (Closed, Exact Words, or Match Mouth).
3. Run a plain-text pre-prompt check mapping each influencer reference to the exact performer position.
4. Deliver numbered attach instructions, bolded scene title with runtime, and one paste-ready English prompt matching the selected model's tag syntax.

## Anti-patterns

- Letting the reference performer's face, body proportions, or outfit bleed into the swapped AI influencer.
- Mismatching prompt runtime against the reference motion video length (causes motion looping or rushing).
- Mixing model tag syntaxes (`<<<image_1>>>`, `@image1`, `Image 1`) or omitting the hard mouth lock.

## QA

- Verify target model tag syntax is consistent throughout the prompt.
- Verify performer-to-influencer role assignment, mouth lock, population lock, and ground-contact physics are explicit.
- Verify runtime equals the reference clip length and no on-screen text or music leaks into the generation.
