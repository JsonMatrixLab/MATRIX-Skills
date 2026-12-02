---
name: seedance-influencer-director
description: Write photorealistic AI influencer, talking-head, UGC, and multi-shot reel prompts for Seedance 2.0 and Seedance 2.5. Use when prompting Seedance for high-realism front-camera talking reels, dialogue with natural pauses, lifestyle cuts, product demonstrations, or clip extensions using Element handles or numbered image references.
---

# Seedance Influencer Director

High-realism prompt engine for Seedance 2.0 (up to 15s, 9 refs) and Seedance 2.5 (up to 30s, 50 refs), tuned for AI influencer talking clips, UGC hooks, and consistent social reels.

## Core Model Constraints

- Lock target version first (2.0 vs. 2.5) to enforce reference budget and runtime caps.
- Prefer Element handles when supplied by the user; fall back to `@imageN` / `@videoN` in exact attach order.
- Enforce natural speech word budgets, explicit pauses, stable selfie pose locks, and anti-music audio suppression.

## Workflow

1. Confirm Seedance version (2.0 or 2.5), mode (Talking/Selfie, Lifestyle Multi-Shot, UGC Product, or Extension), and reference tags.
2. Run a plain-text pre-prompt check covering references, scene, verbatim dialogue with pauses, camera register, audio, and runtime.
3. Deliver numbered references in attach order, bolded title with runtime, and one paste-ready English prompt block.

## Anti-patterns

- Over-describing a face that is already locked by reference images or uploading near-duplicate references that average features.
- Uploading synthetic TTS audio as a voice reference when natural native speech or a real human voice sample is needed.
- Omitting anti-music and no-on-screen-text locks or exceeding the version's runtime limit.

## QA

- Verify target version limits (references and runtime) are respected.
- Verify verbatim dialogue, speaking pace/pauses, camera holder, and hand/prop locks do not contradict.
- Verify no invented handles, no aspect ratio in prompt text, and no separate negative-prompt block.
