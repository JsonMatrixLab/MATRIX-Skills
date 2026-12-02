---
name: magi2-influencer-director
description: Write photorealistic AI influencer, lifestyle reel, and UGC video prompts specifically for MAGI-2 up to 30 seconds at 1080p. Use when prompting MAGI-2 with character sheets, location plates, or props for direct-to-camera talking clips, multi-shot lifestyle reels, or product-hold UGC ads while keeping prompts under 15,000 characters.
---

# MAGI-2 Influencer Director

Production-grade prompt engine for MAGI-2 tuned specifically for photorealistic AI influencers, social lifestyle reels, and UGC product videos.

## Core Model Constraints

- Runtime up to 30 seconds at 1080p in whole seconds only.
- Up to 20 references per request (10 images, 5 videos, 5 audio clips) via `@imageN` / `@videoN` or user-supplied Element handles.
- Hard prompt limit under 15,000 characters, opening with a plain-language synopsis and using physical behavior instead of vague mood adjectives.

## Workflow

1. Select influencer mode: Direct-to-Camera Selfie/Talking, Multi-Shot Lifestyle Reel, or UGC Product Hold.
2. Map all attached references in exact attach order (never invent handles) and lock whole-second shot boundaries.
3. Send a concise plain-text pre-prompt check (references, mode, hands/props, shots, dialogue, lighting, audio, runtime).
4. Deliver the numbered attach list, bolded scene title with shot count and duration, and one English fenced code block under 15,000 characters.

## Anti-patterns

- Applying Hollywood "nobody looks into the lens" rules to front-camera influencer or UGC clips.
- Putting two complex character actions into a single shot beat or exceeding 15,000 characters.
- Inventing Element handles, using fractional seconds, or appending a separate negative-prompt block.

## QA

- Verify synopsis sits at the top, whole-second shot ranges sum to total runtime, and character count stays under 15,000.
- Verify every cut changes framing/height/angle purposefully and hands/props stay physically locked.
- Verify skin texture, smartphone or creator camera register, and explicit diegetic/speech audio rules are present.
