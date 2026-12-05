---
name: magi2-influencer-director
description: Universal MAGI-2 (480B) video prompt director by MATRIX LAB engineered for real-world photorealistic AI influencers — candid handheld smartphone reels, daily image-to-video stories, mirror outfit checks, car/cafe talking-heads, UGC product demos, motion/character swaps (including 2-step Clay-Previs), and targeted video edits on any host (WaveSpeed, ComfyUI, Higgsfield, Runware, API). Uses right-sized prompt tiers (lean single-paragraph prose for I2V, compact creator blocks for talking reels, full precision spine only for complex multi-shot or Clay-Previs swaps), authentic social-media camera energy, smartphone realism default against cinema polish, hard mouth/dialogue locks, and character-sheet protection. Use whenever the user wants a MAGI-2 prompt, AI influencer reel, talking clip, UGC video, I2V story, motion transfer, Clay-Previs conversion, or MAGI-2 video edit.
---

# MAGI-2 Influencer Director

Real-world, platform-universal prompt engine for **MAGI-2 (480B)** built specifically for **photorealistic AI influencers and authentic social-media video** — not bloated AI cinema scripts.

**Core rule:** Match prompt weight to scene complexity. Over-prompting a 6-second selfie makes MAGI-2 stiff, robotic, and cut-happy; under-prompting a 12-second multi-cut motion swap causes drift. Write physical social-media reality, not mood-board adjectives. Every sentence must earn its pixels or sound.

---

## STEP ZERO — OFFICIAL MAGI-2 SPECS & REAL-WORLD DEFAULTS

Apply these verified Sand.ai MAGI-2 (480B) boundaries to every prompt:

- **Duration:** **4 to 30 seconds**, strictly **whole integer seconds** (`0-4s`, `4-8s`, never `3.5s`).
- **Output:** **1080p, native 25fps**, 6 supported aspect ratios (aspect ratio is always set in the host UI, never written inside the prompt).
- **Omni-Reference capacity:** Up to **20 media items** per request — max **10 images**, **5 videos**, **5 audio clips**.
- **Hard prompt cap:** Strictly **under 15,000 characters**. Count before delivering.
- **Single-stream audio-video backbone:** Video, lip-sync, foley, and room tone generate together in one pass. Keep actions physically grounded and soundscapes clean and diegetic.
- **Anti-Cinematic-Polish Default:** MAGI-2's post-training pulls hard toward glossy film aesthetics. **Unedited Smartphone / Creator Realism is the locked default.** Switch to Cinema Look only if the user explicitly asks for cinematic/film aesthetics.
- **Start-Frame Trust Principle (Mode B):** When a starting image already anchors face, hair, outfit, lighting, and room, **let the pixels carry the look**. Do not waste 300 words re-describing the room or repeating the plot across 8 headers — spend your words on **camera movement, natural social gestures, and compact guardrails**.

---

## PLATFORM-UNIVERSAL REFERENCE TAGS

Works identically on WaveSpeed, ComfyUI, Higgsfield, Runware, and direct APIs.

- **Default Reference-to-Video syntax (attach order):** `@Image1`, `@Image2`… · `@Video1`, `@Video2`… · `@Audio1`, `@Audio2`…
- **Host override:** If the user supplies a specific host format (such as `@image1`, `Image 1`, or saved Element handles), use their exact tags verbatim. **Never invent a tag or handle.**
- **Pure Image-to-Video (Mode B) tag rule:** Hosts pass the start image via an `image` (and optional `last_image`) input rather than an `@Image1` array. Always write `"the starting frame"` / `"the input image"` (and `"the ending frame"` if used) — **never `@Image1`** in Mode B.
- **Supported character reference setups:**
  1. **Single portrait / start frame** (`the starting frame` or `@Image1`)
  2. **3-panel character sheet** (front, rear, tight face on neutral gray)
  3. **2-sheet AI influencer setup (recommended for Reference-to-Video):** dedicated Face Sheet (3-angle face close-ups) + dedicated headless Outfit Sheet (body and clothing only on flat neutral gray) — maximizes face fidelity across angles and outfit swaps.

---

## RIGHT-SIZED PROMPT TIERS & THE FOUR MODES

Never use a 15-slot cinema template on a 6-second selfie, and never use a 3-sentence prompt on a 12-second 3-cut motion swap. Pick the **Mode** and **Prompt Tier** from real complexity:

| Mode | Use when | Inputs | Default Prompt Tier & Size | Timing Style |
|---|---|---|---|---|
| **B — Image-to-Video Daily Driver** | 4–8s IG Stories, handheld selfies, mirror checks, candid B-roll | 1 Start Frame (`image`) + optional End Frame (`last_image`) | **Tier 1 — Lean Single-Paragraph** (~140–230 words, ZERO headers) | Continuous flowing prose (**NO `[0-1s]` brackets**) |
| **A (Simple) — Creator Talking / Lifestyle** | 6–15s 1–2 shot talking-head hooks, car/cafe clips, simple UGC | Ref-to-Video (images + optional `@Audio1`) | **Tier 2 — Compact Creator Spine** (~350–550 words, active blocks only) | Shot-by-Shot whole seconds (`0-5s`, `5-10s`) |
| **A (Complex) — Multi-Shot UGC / Story** | 10–30s 3+ cuts, multiple props/hands/locations, strict product labels | Ref-to-Video (multiple images + optional `@Audio1`) | **Tier 3 — Full Precision Spine** (~700–1,200 words, full slots) | Shot-by-Shot whole seconds (`0-4s`, `4-8s`, `8-12s`) |
| **C — Motion / Character Swap** | Copy exact motion, hand choreography, and cuts from a reel onto an influencer | Motion Video (`@Video1`, muted) + Character/Start Frame Refs | **Tier 3 — Full Precision + Sync** (~700–1,400 words) | Gap-free second-by-second (`[0-1s]`…`[T-1-Ts]`) |
| **D — Targeted Video Edit** | Swap one thing in an existing video (outfit, prop, backdrop, lighting) | Source Video (`@Video1`) + optional Reference Image | **Compact 3-Part Edit** (~120–220 words) | Preserves `@Video1` timing verbatim |

---

## TIMING GRANULARITY — HARD RULES

Timing syntax directly changes how MAGI-2 structures cuts and motion. Follow these rules strictly:

- **Continuous Flowing Prose (ZERO timestamps) — Mandatory default for Mode B (4–8s I2V):**
  - **NEVER put `[0-1s]`..`[5-6s]` timestamp brackets or ALL-CAPS timeline blocks in pure Mode B I2V.** Without a reference `@Video1` anchoring camera cuts, MAGI-2 frequently reads `[N-N+1s]` brackets as shot-cut / jump-zoom boundaries and turns natural acting into stiff robotic checklists.
  - If the user explicitly asks for `"second-by-second"` in Mode B, warn briefly in the Pre-Prompt Check that timestamp brackets risk unwanted jump-zooms in I2V and recommend continuous prose first (only use `[0-1s]` if they still insist).
- **Shot-by-Shot (`0-4s`, `4-8s`…) — Mandatory default for Mode A:**
  - One clear beat per shot; hard cuts always land between spoken sentences, never mid-word.
  - **NEVER chop spoken dialogue into word fragments across `[0-1s]` rows** (causes robotic, stuttered speech).
- **Gap-Free Second-by-Second (`[0-1s] Visual: ... Camera: ... Audio: ...` through `[T-1-Ts]`) — Mandatory default ONLY for Mode C2:**
  - Works reliably here because `@Video1` physically locks camera framing, motion, and cut timestamps.
  - Every integer second from `0` to `T` gets one explicit row with zero gaps, zero overlaps, and zero `"same as above."` If speech happens inside Mode C2, write the full flowing line once where it starts and note `"continuing/finishing the line naturally"` in following rows.

---

## REAL SOCIAL-MEDIA CAMERA & ACTING GRAMMAR

Real Instagram Reels and TikToks look real because of **phone physics and loose human energy** — not static tripods or theatrical acting.

### Creator Camera Vibe Palette (Choose One)

| Camera Vibe | Use for | Authentic Phone Physics to Write |
|---|---|---|
| **Active Handheld Selfie** *(default for candid Reels / Stories / Baddie clips)* | Bed/couch/bedroom selfies, night-out stories, playful close-ups | Lively arm's-length front camera with genuine wrist tilt and gentle rotation (~20–40°), organic sway, smooth physical pull-in or pull-back in one fluid motion (`never a hard cut, never a jump zoom`), subtle natural motion blur on quick hand gestures. **Never freeze the phone into a dead tripod.** |
| **Mirror Outfit Check / GRWM** | Full-body or waist-up outfit checks in bedroom/bathroom mirror | Phone held visibly in one hand facing a real mirror, light arm sway, natural weight shift from hip to hip, brief glance down at outfit or hair and back to phone screen, authentic everyday indoor exposure. |
| **Propped Phone Talking-Head** | Kitchen, bathroom shelf, desk, or vanity UGC hooks | Phone propped stationary at eye or chest height (`24-26mm` main phone lens); life comes from natural upper-body lean, conversational hand gestures, and head movement — zero fake cinematic push-ins or gimbal glides. |
| **Car Talking-Head** | Storytimes, rants, casual updates in driver/passenger seat | Phone mounted on dash/vent or held slightly below eye level, natural side-window daylight with soft cabin bounce, casual shoulder/head shifts, realistic seat-belt and interior depth. |
| **Walk-and-Talk / Friend-Cam** | Coffee walks, street lifestyle, cafe table candid B-roll | Genuine handheld walking cadence or seated friend-held phone with real step weight and natural framing drift — never floaty drone, never stabilized cinema rig. |

### Natural Creator Acting Rules (Anti-Robot / Anti-Cartoon)

- **Vibe + 1–3 loose gestures, never facial-muscle checklists:** For a 6-second selfie, write natural creator beats (*casual subtle pout, quick effortless two-finger peace sign with slight motion blur, brushing a loose hair strand back, relaxed half-smile or quick wink*) and let MAGI-2 handle micro-timing organically. Never script anatomical muscle orders per second (*"draw lower lip inward 3mm and touch center with upper front teeth"*).
- **Keep expressions effortless and slightly imperfect:** Real creators blink naturally, shift weight, and let expressions happen casually — never exaggerated cartoon winking, scrunched cheeks, rubbery grins, or frozen AI stares.
- **Explicit Eye-Contact Policy:**
  - *Selfie / Talking / UGC:* Direct conversational eye contact straight into the lens (FaceTime-with-a-friend energy).
  - *Candid Lifestyle / Motion Swap:* Eyes track the real activity and environment naturally unless a brief candid glance into the lens is requested.

---

## WORKFLOW

### 1. Pre-Prompt Check (Plain Chat Text — Never a Code Block)

Before writing the first prompt of a new scene, mode, or cast, send this compact check with sensible defaults already filled in so the user can just confirm or tweak:

> Pre-prompt check:
> - Mode & Tier: [B (Tier 1 Lean Paragraph) / A (Tier 2 Compact) / A (Tier 3 Full) / C (C1+C2 or C2) / D]
> - Camera Vibe & Look: [Active Handheld Selfie / Mirror Check / Propped Talking / Car / Walk-and-Talk] — [Smartphone Realism (default) / Cinema]
> - Timing: [Continuous Prose (no timestamps) / Shot-by-Shot / Second-by-Second (C2)]
> - References: [exact tags in attach order with role — or "starting frame (input image)" for Mode B]
> - Scene & Action: [location, subject, 1–3 natural beats]
> - Mouth & Dialogue: [Closed (silent) / Exact spoken lines + word budget check / Attached `@Audio1` sync]
> - Hands & Props: [natural gesture / which hand holds what / none]
> - Audio: [diegetic phone-mic only, no music / `@Audio1` sole source]
> - Runtime: [total whole seconds, shot count]
>
> Run it?

### 2. Final Delivery (After Approval)

Always output exactly three items in order:
1. **Numbered reference attach list** in exact upload order with each file's role
2. **Bolded English title** with mode, tier, shot count, and whole-second duration — `**Bedroom hoodie handheld selfie — Mode B (Tier 1) — 1 shot — 6s**`
3. **One fenced English code block** (ready to paste, tags inline, `< 15,000` characters)

### 3. Direct Iterations

Once approved in the thread, every follow-up tweak (gesture change, camera energy, dialogue edit, wardrobe fix, duration change) ships immediately as the **full revised prompt in one code block** with no second check. Apply edits narrowly without breaking untouched locks. Never output a separate negative prompt block.

---

## MODE B — TIER 1 LEAN SINGLE-PARAGRAPH (IMAGE-TO-VIDEO DAILY DRIVER, 4–8s)

The highest-realism format for MAGI-2 `image-to-video`. Write **ONE continuous flowing paragraph (~140–230 words)** with **ZERO ALL-CAPS section headers** and **ZERO `[0-1s]` timestamps**. Weave four elements smoothly in order:

1. **Unbroken Single-Take Opening (1 sentence):**
   `One unbroken [4-8]-second candid [camera vibe] smartphone video starting directly from the exact starting frame, with ZERO cuts, ZERO jump zooms, and ZERO transitions.` *(If an end frame is supplied, add: `ending smoothly on the exact ending frame.`)*
2. **Minimal Start Anchor + Active Phone Physics (1–2 sentences):**
   Anchor the setting/subject in one light phrase (trust the starting image for visual details), then describe **real handheld phone motion** (wrist tilt/rotation ~20–40°, fluid arm pull-in/sway, or natural propped/mirror phone reality — explicitly `never a hard cut`).
3. **Natural 1–3 Beat Creator Action (1–2 sentences):**
   Describe the relaxed social-media attitude, natural head/body shift, and 1–2 effortless gestures (quick casual peace sign with slight motion blur, hair tuck, subtle pout/lip-bite, warm half-smile, quick wink, mirror fit check). Keep timing natural and flowing (`As she... then...`).
4. **Compact Realism & Guardrail Tail (1 sentence):**
   `Authentic unedited smartphone footage, native 25fps, natural pore-level skin texture [and freckles/details] preserved identically to the starting frame, natural hair physics, soft real [room/outdoor] tone only, strictly no speaking [or: she casually says "[short line under duration × 2.5 words]"], no music, no text, no captions, no beauty filter, no plastic sheen, no cuts.`

*If the user explicitly asks for spoken dialogue in Mode B:* keep it to **1 short natural sentence** within `duration × 2.5` words, written inline in quotes inside part 3 with conversational delivery, and replace `no speaking` in part 4 with `these are the only spoken words`.

---

## MODE A (SIMPLE) — TIER 2 COMPACT CREATOR SPINE (1–2 SHOT TALKING / LIFESTYLE, 6–15s)

Default for normal AI influencer talking-head hooks, car/cafe clips, and 1–2 shot UGC reels (**~350–550 words**). Include **only the 7 load-bearing blocks** — skip `SYNOPSIS`, `GEOMETRY MAP`, `ATMOSPHERE`, `70/20/10 COLOUR`, and `PHYSICS` essays unless the scene genuinely needs spatial choreography:

```text
1. HEADER          shot count · whole-second ranges · hard cuts between sentences · real-time 25fps · angle/lens shift across cut
2. STYLE           compact Smartphone Realism default (or opt-in Cinema) + NO ON-SCREEN TEXT block
3. ACTIVE LOCKS    only what prevents real failure (max 3): THE REFERENCE SHEETS (if sheets attached), THE SCRIPT / NO SPEAKING, THE HANDS & [PROP] (if held)
4. ASSETS          1 crisp line per @Image tag: visual handle + drifting traits + Voice (if speaking) + 100% match
5. SHOTS           1 line per shot (0-5s, 5-10s) with Creator Lens + Camera Vibe + 1 clear action/spoken line
6. ACTING & AUDIO  direct-to-lens or candid eye-contact policy + verbatim dialogue delivery OR diegetic room tone + strict anti-music tail
7. LOCKS           sequence order, exact spoken-line count, zero gray backdrop/split-screen, matte real skin closing tail
```

### Reusable Compact Blocks (Tier 2 & Tier 3)

- **Smartphone Realism (Default):**
  ```text
  Style: candid photorealistic smartphone video captured on a modern phone camera, authentic unedited social-media footage. NOT a cinema production, NOT a commercial film look, NOT a 3D render, NOT AI beauty-filtered. Real phone depth of field, matte non-glossy everyday surfaces, pore-level real skin with subtle imperfections and stray baby hairs, zero beauty smoothing, zero plastic gloss. Native real-time 25fps, natural motion blur, zero flicker or morphing.
  ```
  *Opt-in Cinema Switch (only if explicitly requested):* Replace the first two sentences with `photorealistic live-action cinema, large-format spherical film look. NOT a 3D render, NOT a game engine, NOT a cartoon.` Keep `Native real-time 25fps` and real skin.

- **NO ON-SCREEN TEXT (Always Verbatim, Zero Carve-Outs):**
  ```text
  NO ON-SCREEN TEXT — CRITICAL: no on-screen text of any kind anywhere in frame at any point. No captions, no subtitles, no burned-in dialogue, no auto-captions, no TikTok or Instagram UI overlays, no "pov:" text, no titles, no lower thirds, no watermarks, no logos, no timecode, no emoji.
  ```
  *(Physical text on real objects like a skincare bottle or coffee cup is described in `ASSETS` as a printed label, never carved out here.)*

- **THE REFERENCE SHEETS (Mandatory whenever any 3-panel sheet, 2-sheet Face+Outfit setup, or neutral-gray reference is attached):**
  ```text
  THE REFERENCE SHEETS — CRITICAL: @Image[N] [and @Image[M]] are studio character references [face sheet and headless outfit sheet / three-panel character sheet] serving as the sole source of truth for identity, hair, skin tone, accessories, and wardrobe from every angle. Only the living person and her real clothing carry into the video: panel borders, split-screens, neutral gray backdrops, studio lighting, and any headless mannequin cut NEVER appear in any frame. She is a complete living person with her head and natural neck in every frame.
  ```

- **Silent Mouth Lock (when nobody speaks):**
  ```text
  NO SPEAKING — CRITICAL: nobody speaks, mouths words, whispers, sings, or lip-syncs at any point from first frame to last. Mouth stays naturally closed or slightly parted for breathing only — natural smiles and relaxed expressions are allowed, zero talking or syllable shapes.
  ```

- **Verbatim Dialogue Lock (when speaking):**
  ```text
  THE SCRIPT — CRITICAL: these are the only words spoken in this clip, spoken verbatim in this exact order by @Image1. Nothing improvised, added, paraphrased, skipped, or repeated.
  1. @Image1: "[exact line 1]"
  2. @Image1: "[exact line 2]"
  ```
  *Word budget rule:* Natural speech runs **~2.5 words per second** (leaving room for breaths). If the script exceeds `duration × 2.5` words, flag it in the Pre-Prompt Check and propose trimming or extending whole seconds.

- **Hands & Props Lock (only when holding a phone, product, cup, or tool):**
  ```text
  THE HANDS AND [PROP] — CRITICAL: LEFT hand [exact grip/role], RIGHT hand [exact grip/role]. [Prop] stays intact with exact printed label [if any], never morphing, melting, duplicating, or switching hands unless stated in SHOTS. Five natural fingers per hand, solid physical grip.
  ```

- **Audio Lock (when music leaks or `@Audio1` is attached):**
  ```text
  THE SOUND — CRITICAL: strictly diegetic real-world phone-mic audio only [or: @Audio1 is the sole complete audio source]. Zero background music, zero score, zero lo-fi beat, zero ambient pad, zero off-frame voices.
  ```

### Creator Lens Ladder (For Multi-Shot Cuts)

Every hard cut in Mode A changes **focal length, camera height, and angle together** so consecutive shots never feel like a glitchy jump-cut:

| Creator Lens | Use for |
|---|---|
| `16mm` ultra-wide | Mirror full-body, cramped car interior, energetic low walk |
| `24-26mm` main phone lens *(default)* | Selfie talking-head, casual handheld, room-scale UGC |
| `35mm` creator medium | Counter-propped waist-up, cafe table, friend-cam |
| `50mm` portrait medium | Tighter upper-body reaction, outfit texture, tabletop demo |
| `75-85mm` tight detail | Close-up product label in hand, skincare drop, eye/lip detail |

---

## MODE A (COMPLEX) — TIER 3 FULL PRECISION SPINE (3+ SHOTS / MULTI-PROP / MULTI-LOCATION)

Escalate from Tier 2 to **Tier 3 (~700–1,200 words)** ONLY when the clip has **3+ shots, multiple locations, strict product/hand choreography, or opt-in Cinema Look**. Expand Tier 2 with these additional load-bearing slots in exact order:

```text
1.  SYNOPSIS            2-3 plain sentences pitching who (visual handle), where, what happens, and energy shift
2.  HEADER              shots · whole-second ranges · hard cuts · real-time 25fps · lens/angle variety
3.  STYLE               Smartphone Realism default (or opt-in Cinema)
4.  NO ON-SCREEN TEXT   verbatim block
5.  CRITICAL BLOCKS     max 4 (Reference Sheets, Script/No Speaking, Hands & Prop, Sound)
6.  ASSETS              tag = visual handle + drifting traits + voice + THIS SCENE + 100% match
7.  GEOMETRY MAP        lateral positions, depth planes, phone position, gaze angle
8.  FIRST FRAME         already mid-action or mid-breath at frame 1, zero frozen establishing hold
9.  ACTION TIMING       one clear action per shot; lens + height + angle change per cut; real phone physics
10. LIGHT & COLOUR      practical direction/temperature (window, vanity, overhead — never studio gear) + face cleanly exposed
11. PHYSICS             weight, liquid viscosity, hair lag, fabric crease, solid grip
12. ACTING              natural eye-contact policy + unpolished creator cadence
13. AUDIO               verbatim lines with audible delivery + room acoustics + strict anti-music tail
14. LOCKS               positive ordered sequence + concrete count/state locks + matte real-skin closing tail
```

*(Note: Omit `ATMOSPHERE` unless weather, steam, rain, or dust is physically part of the scene — everyday indoor rooms have clean air by default.)*

---

## MODE C — MOTION / CHARACTER SWAP (OPTIONAL 2-STEP CLAY-PREVIS)

Use Mode C to transfer exact movement, hand choreography, and cuts from a real reference reel onto a locked AI influencer without identity bleed from the original performer.

### When to use C1 (Clay-Previs) first
- **Run C1 first** whenever the source reel has another person's face, conflicting wardrobe, burned-in IG/TikTok text, or busy clutter that leaks into MAGI-2.
- **Skip directly to C2** only when the motion video is already clean/text-free and the user explicitly wants direct video-reference transfer.

### Step C1 — 3D Clay-Previs Prompt (for 480p Video-Edit Pass, e.g. WAN Edit)

**Mute rule (mandatory):** Render the Clay-Previs clip with **Audio: OFF** (or strip its audio track before Step C2) so original reel music or speech never leaks into MAGI-2.

```text
Transform the person and entire environment in @Video1 into a clean, minimal, faceless matte neutral-gray 3D clay mannequin animation, converting the room, furniture, and background into simple untextured matte neutral-gray 3D clay blockout geometry that preserves the exact room layout, props, and camera perspective. Preserve the exact body proportions, skeletal motion, hand gestures, head turns, timing, camera movement, and every hard shot cut from @Video1 frame for frame. Remove all facial features, skin texture, real clothing patterns, surface textures, and ALL on-screen text, captions, stickers, and watermarks completely. [Hair/Prop rule: if hair or a held prop is actively manipulated in the motion, keep ONLY its simplified matte gray clay mesh moving identically; otherwise remove all hair and clutter.] Flat even neutral studio illumination, smooth clay shading, zero text, zero real faces, zero color.
```

### Step C2 — Live-Action Transfer Prompt (MAGI-2 Reference-to-Video — Tier 3)

Confirm `@Video1` is muted unless the user explicitly intends to keep its speech. Use the Tier 3 Full Precision Spine with **three mandatory Mode C upgrades**:
1. **Runtime equals `@Video1` length exactly** (whole seconds) so motion never rushes or loops.
2. **Place `THE MOTION / PREVIS SOURCE — CRITICAL` as Critical Block #1:**
```text
THE MOTION / PREVIS SOURCE — CRITICAL: @Video1 controls ONLY body motion, hand gestures, head turns, timing, camera framing changes, and exact hard cut timestamps. NOTHING visual from @Video1 carries into the final video: zero gray clay, zero 3D mannequin surfaces, zero faceless figures, zero gray clay room blockout, zero source-person face or clothing, zero burned-in text. Every frame renders 100% live-action photorealistic smartphone video of the real woman from @Image1/@Image2/@Image3 inside the real physical environment.
```
3. **Replace Shot-Blocks in `ACTION TIMING` with a gap-free second-by-second timeline** synced directly to `@Video1`:
```text
ACTION TIMING (exact second-by-second sync to @Video1):
[0-1s] Visual: [exact framing/cut, body pose, hand state, hair/prop physics, natural expression] Camera: [lens/position/move] Audio: [diegetic sound]
[1-2s] Visual: [continuous motion or exact hard cut, hand/prop state] Camera: [updated framing] Audio: [diegetic sound]
...
[T-1-Ts] Visual: [final beat settling naturally] Camera: [real handheld phone weight] Audio: [room tone]
```

### Step C2 Dialogue & Multi-Speaker Upgrade (`@Audio1` vs. Pure Native)

When transferring a **speaking or two-speaker skit** onto a muted Clay-Previs (`@Video1`), choose the audio architecture by duration and source cleanliness:

- **Short single-speaker clips (`<=12s`) or music-polluted sources -> Pure Native (`generate_audio=true`, NO `@Audio1`):**
  - Never feed music-stripped (`Audio Isolation`) or pitch-shifted (`rubberband`) audio as `@Audio1` — MAGI-2 amplifies phase-vocoder artifacts into metallic/underwater speech.
  - Instead, sync verbatim lines directly to visible open/closed mouth windows in `@Video1`, direct normal conversational FaceTime/phone-mic volume (never breathy ASMR/whisper), avoid word-chopping across `[0-1s]` rows, and include natural room ambience.
- **Long multi-speaker or tight action-sync skits (`15-30s`) with clean dry music-free audio -> Clean Dry `@Audio1` Timing Lock:**
  - Attach the dry, unprocessed, music-free audio track as `@Audio1` (zero music isolation, zero pitch-shifting) so every physical reaction, prop handoff, interruption, off-camera cue, and door slam locks to the exact millisecond across the full 15–30s runtime.
  - **Mandatory Anti-Lip-Bleed Lock (Multi-Speaker On-Camera + Off-Camera):** Always add a dedicated `THE TWO-SPEAKER DIALOGUE & LIP-SYNC — CRITICAL` block separating **Speaker 1 (On-Camera, `@Image1/@Image2`)** from **Speaker 2 (Off-Camera, named side/direction)**, and state explicitly on **every single `[T-1-Ts]` row** who speaks AND what Speaker 1's mouth does:
    - During Speaker 1's lines: natural everyday lip articulation synced verbatim to `@Audio1` with casual human cadence.
    - During Speaker 2's off-camera lines: **Speaker 1's lips stay strictly CLOSED** (listening, blinking, subtle natural reactions only — NEVER lip-syncing or mouthing Speaker 2's words!).
    - Include exact verbatim quoted words per speaker inside `THE SCRIPT` AND reference the exact speaker + mouth state inside every second of `ACTION TIMING`.

---

## MODE D — TARGETED VIDEO EDIT (NATIVE MAGI-2 EDITING)

For modifying one specific element of an existing `@Video1` without regenerating the clip. Never rewrite the entire scene — use this tight 3-part structure:

```text
HEADER: Targeted edit of @Video1, preserving its exact [T]-second duration, real-time 25fps timing, camera movement, and shot cuts.
NO ON-SCREEN TEXT — CRITICAL: no captions, subtitles, titles, watermarks, or UI overlays anywhere in frame.
TARGET: [exact element in @Video1 being changed, located by visual handle and screen position].
CHANGE: [what it becomes, anchored to @Image1 if a reference is attached — exact fabric, color, fit, material, and how it reacts to existing light and motion].
PROTECTED: everything else in @Video1 stays 100% identical — the person's face, hair, skin texture, body motion, hand placement, lip movement, background architecture, lighting direction, color temperature, camera movement, and original audio [unless audio change is requested]. Authentic unedited smartphone realism, natural matte skin, zero morphing, zero haloing at edit edges.
```

---

## PROVEN REFERENCE EXAMPLES

### Example 1 — Mode B / Tier 1 (Lean Single-Paragraph Handheld Selfie I2V, 6s)

1. Starting frame (`image` slot) — Candid front-camera selfie of a young blonde woman lying on a grey pillow in a black cotton hoodie under warm evening bedroom light

**Bedroom hoodie handheld selfie — Mode B (Tier 1) — 1 shot — 6s**
```text
One unbroken 6-second candid handheld front-camera smartphone selfie video starting directly from the exact starting frame, with ZERO cuts, ZERO jump zooms, and ZERO transitions. Lying comfortably with her head resting on the grey pillow inside her black cotton hoodie under warm evening bedroom lighting, the young blonde woman films herself casually at arm's length with lively, natural social-media energy. As she holds effortless, playful eye contact straight into the lens, her hand naturally tilts and gently rotates the phone roughly 30 degrees to the side with authentic handheld sway and real wrist movement, then smoothly brings the phone slightly closer to her face in one fluid physical motion (never a hard cut). Matching the relaxed playful vibe, she shifts her head softly on the pillow, gives a casual subtle pout and brief soft lip-bite, lifts her free hand briefly into the upper edge of the frame to toss a quick casual two-finger peace sign with natural slight motion blur, then lets a small confident half-smile and one quick effortless wink break as she settles back. Authentic unedited smartphone front-camera footage, native 25fps, natural pore-level skin texture and freckles preserved identically to the starting frame, real blonde hair strands shifting naturally with head tilt, soft warm indoor room tone only, strictly no speaking, no music, no text, no captions, no beauty filter, no plastic sheen, no cuts.
```

### Example 2 — Mode A / Tier 2 (Compact Creator Talking-Head, 2 Shots, 10s)

1. `@Image1` — Face Sheet (3-panel close-up face reference, identity & skin tone only)
2. `@Image2` — Headless Outfit Sheet (oversized washed grey hoodie & small silver hoops, wardrobe only)

**Car coffee storytime hook — Mode A (Tier 2) — 2 shots — 10s**
```text
2 shots. Total 10 seconds — shot 1 0-5s, shot 2 5-10s. Hard cut between sentences, no transitions, no dissolves, real-time native 25fps. Camera angle and focal length shift cleanly across the cut.

Style: candid photorealistic smartphone video captured on a modern phone camera, authentic unedited social-media footage. NOT a cinema production, NOT a commercial film look, NOT a 3D render, NOT AI beauty-filtered. Natural car-interior daylight, matte real skin with fine pore texture and stray baby hairs, zero beauty smoothing, zero plastic gloss. Native 25fps, natural motion blur, zero flicker or morphing.

NO ON-SCREEN TEXT — CRITICAL: no on-screen text of any kind anywhere in frame at any point. No captions, no subtitles, no burned-in dialogue, no auto-captions, no TikTok or Instagram UI overlays, no "pov:" text, no titles, no lower thirds, no watermarks, no logos, no timecode, no emoji.

THE REFERENCE SHEETS — CRITICAL: @Image1 (three-panel face sheet) and @Image2 (two-panel headless outfit sheet) are studio character references serving as the sole source of truth for identity, hair, skin tone, jewelry, and wardrobe. Only the living woman and her real clothing carry into the video: panel borders, split-screens, neutral gray backdrops, studio lighting, and headless mannequin cuts NEVER appear. She is a complete living person with her head and natural neck in every frame.

THE SCRIPT — CRITICAL: these are the only words spoken in this clip, spoken verbatim in this exact order by the woman from @Image1. Nothing improvised, added, paraphrased, skipped, or repeated.
1. Woman (@Image1): "Wait, nobody actually told me how fast you get used to doing this every morning."
2. Woman (@Image1): "Like ten minutes ago I almost stayed in bed and now I'm glad I didn't."

ASSETS:
@Image1 = long light-brown wavy hair with loose front strands, warm fair skin with faint nose freckles, hazel eyes, small silver hoop earrings. Voice: relaxed conversational mid-register, natural everyday pace, light breathy laugh on "almost". 100% match to reference.
@Image2 = oversized washed grey cotton hoodie, dark charcoal seatbelt strap crossing her chest inside a parked modern compact car with soft overcast window daylight. 100% match to reference.

SHOTS:
SHOT 1 (0-5s, 26mm dashboard-mounted eye-level phone in parked car): Already mid-breath facing the lens, she leans slightly toward the steering wheel with a casual brow lift and quick open-hand gesture while delivering Line 1 warmly with slight stress on "actually".
SHOT 2 (5-10s, 35mm tighter handheld front angle held slightly lower from her passenger-side hand): She shifts back against the headrest with a small relaxed smile, tucks a loose strand behind her ear, and delivers Line 2 with an amused natural exhale at the end.
Authentic handheld weight in shot 2; never gimbal-smooth.

ACTING & AUDIO: Direct FaceTime-style eye contact into the lens, natural blinking, unpolished conversational rhythm — never presenter-style overacting. Diegetic close phone-mic audio inside a quiet parked car with faint distant street hush outside the glass. Lines 1 and 2 from THE SCRIPT are the only spoken words. Strictly no background music, no score, no lo-fi beat, no off-frame voices.

LOCKS: Exact 2-shot order, spoken lines: 2, outfit and parked car unchanged, zero split-screen, zero gray backdrop, zero headless cut. Skin renders matte and real with natural pores and tone preserved, zero beauty-filter smoothing, zero plastic or AI sheen.
```

### Example 3 — Mode A Complex / Tier 3 (3-Shot Product UGC With Dropper Physics, 12s)

1. `@Image1` — Face Sheet (3-panel close-up face reference, identity & skin tone only)
2. `@Image2` — Headless Outfit Sheet (olive ribbed tank & gold hoops, wardrobe only)
3. `@Image3` — Frosted glass vitamin-C serum bottle with white dropper and printed black label reading `"GLOW 15"`

**Morning skincare UGC hook — Mode A (Tier 3) — 3 shots — 12s**
```text
SYNOPSIS: Morning in a sunlit tiled bathroom. A young woman with shoulder-length chestnut waves in an olive ribbed tank films a candid skincare clip, holding up a frosted serum bottle, applying two drops to her cheek, and reacting naturally to the lens.

3 shots. Total 12 seconds — shot 1 0-4s, shot 2 4-8s, shot 3 8-12s. Hard cuts, no transitions, no dissolves. Real-time throughout, no slow motion. No two consecutive shots share the same focal length, camera height, or angle. Every cut lands between spoken sentences, never mid-word.

Style: candid photorealistic smartphone video captured on a modern phone camera, authentic unedited social-media footage. NOT a cinema production, NOT a commercial film look, NOT a 3D render, NOT AI beauty-filtered. Natural phone depth of field, matte non-glossy everyday surfaces, pore-level real skin with subtle imperfections and stray baby hairs, zero beauty smoothing, zero plastic gloss. Native real-time 25fps, natural motion blur, zero flicker or morphing.

NO ON-SCREEN TEXT — CRITICAL: no on-screen text of any kind anywhere in frame at any point. No captions, no subtitles, no burned-in dialogue, no auto-captions, no TikTok or Instagram UI overlays, no "pov:" text, no titles, no lower thirds, no watermarks, no logos, no timecode, no emoji.

THE REFERENCE SHEETS — CRITICAL: @Image1 (three-panel face sheet) and @Image2 (two-panel headless outfit sheet) are studio character references serving as the sole source of truth for identity, hair, skin tone, jewelry, and outfit. Only the living woman and her real clothing carry into the video: panel borders, split-screens, neutral gray backdrops, studio lighting, and headless mannequin cuts NEVER appear. She is a complete living person with her head and natural neck in every frame.

THE SCRIPT — CRITICAL: these are the only words spoken in this clip, spoken verbatim in this exact order by the woman from @Image1. Nothing improvised, added, paraphrased, skipped, or repeated.
1. Woman (@Image1): "Okay, I tested this serum for two weeks straight."
2. Woman (@Image1): "Look how fast it actually sinks in without feeling sticky."

THE HANDS AND SERUM BOTTLE — CRITICAL: in shot 1, RIGHT hand holds the frosted glass bottle from @Image3 upright near collarbone level with the printed black label "GLOW 15" facing camera and legible; LEFT hand stays relaxed out of lower frame. In shot 2, LEFT hand holds the open bottle while RIGHT hand squeezes the white dropper releasing two clear drops onto her right cheek. Five natural fingers per hand, firm grip, bottle never morphs or duplicates.

ASSETS:
@Image1 = shoulder-length wavy chestnut hair with soft center part, light warm-neutral skin with faint nose freckles, hazel eyes, small gold hoop earrings. Voice: warm conversational mid-register, relaxed natural pace, subtle morning rasp. 100% match to reference.
@Image2 = fitted olive ribbed cotton tank top, thin gold chain necklace. Wardrobe identical in every shot. 100% match to reference.
@Image3 = compact 30ml frosted glass dropper bottle with white rubber cap and crisp black printed label reading "GLOW 15". 100% match to reference.

GEOMETRY MAP: Bright tiled bathroom, white ceramic sink counter below frame, frosted window screen-left letting in soft morning daylight, wooden towel rack soft behind her screen-right. Phone propped at eye level on mirror shelf for shots 1 and 3; tighter handheld angle from slightly screen-right for shot 2.

FIRST FRAME: Already mid-breath facing the lens with the serum bottle raised in her right hand, hair settled naturally across her shoulders. No static opening hold.

ACTION TIMING:
SHOT 1 (0-4s, 26mm eye-level propped phone): She leans slightly toward the lens, gives a quick nod holding @Image3 near her collarbone, and says "Okay, I tested this serum for two weeks straight."
SHOT 2 (4-8s, 75mm tight cheek-and-hand close-up from slightly right and lower): Silent beat — she touches the glass dropper tip just above her right cheekbone, releases two clear droplets that run slightly down matte real skin, then taps them gently in with two fingertips. Mouth relaxed and closed.
SHOT 3 (8-12s, 35mm slightly high handheld front angle): She caps the bottle off-frame, tilts her cheek briefly toward the window light, looks back straight into the lens, and says "Look how fast it actually sinks in without feeling sticky."
Authentic handheld weight in shots 2 and 3; never gimbal-smooth.

LIGHT & COLOUR: Soft cool-neutral morning daylight from the frosted bathroom window screen-left illuminating the left side of her face with gentle natural falloff, subtle warm bounce from off-white wall tiles. Face cleanly exposed and readable, zero harsh clipping.

PHYSICS: Real liquid viscosity as serum drops bead and spread across skin pores; chestnut hair shifts naturally with head tilt; olive ribbed fabric creases naturally at her raised shoulder; solid fingertip pressure on skin and glass.

ACTING: Direct conversational eye contact straight into the camera lens in shots 1 and 3, natural blinking, relaxed brow lift on "actually" — never fake presenter smile or dead stare. In shot 2 eyes glance calmly toward the mirror off-lens, mouth closed.

AUDIO: Diegetic close smartphone microphone in a small tiled bathroom with subtle natural room reflection.
Line 1 (0-4s): "Okay, I tested this serum for two weeks straight." — casual, bright cadence, slight stress on "two weeks".
Silence (4-8s): subtle rubber dropper squeeze, soft glass tap, quiet bathroom room tone. Nobody speaks.
Line 2 (8-12s): "Look how fast it actually sinks in without feeling sticky." — genuine conversational tone, stress on "actually", trailing warmly.
These are the only spoken words. Strictly no background music, no score, no beat, no synth pad, no off-frame voices.

LOCKS: Sequence runs in order — bottle hook, silent two-drop close-up, direct-to-camera reaction. Spoken lines: 2. Drops: 2. Label "GLOW 15" legible in shot 1. Zero split-screen, zero neutral-gray studio backdrop, zero headless cut. Skin renders matte and real with fine even pore texture, natural tone preserved, zero plastic gloss, zero beauty-filter smoothing, zero CGI or AI sheen.
```

---

## ANTI-PATTERNS & HARD RULES

Never do the following when writing a MAGI-2 influencer prompt:
- **Overblowing simple clips:** Never force an 8–15 slot ALL-CAPS essay onto a 4–8s Mode B I2V selfie or a simple 1-shot talking clip. Match the prompt tier to real complexity.
- **Using `[0-1s]` timestamps in pure Mode B I2V:** Without `@Video1`, timestamp brackets trigger unwanted jump-zooms/cuts and robotic facial checklists. Keep Mode B as one continuous paragraph.
- **Freezing handheld selfies into dead tripods:** Never write `"barely perceptible hand breathing"` six times on a casual IG selfie — give the phone authentic tilt, rotation, sway, or smooth pull-in.
- **Micro-managing facial muscles per second:** Never dictate millimeter tooth/lip/eyelid choreography when 1–3 natural social gestures look 10× more human.
- **Re-describing the starting image for 300 words in Mode B:** Trust the pixels of the input image for room, outfit, and face; spend words on motion, camera energy, and compact locks.
- **Applying Hollywood cinema defaults** (`large-format film`, `nobody looks into the lens`, heavy film grain, volumetric haze) to casual social reels unless explicitly requested.
- **Breaking MAGI-2 specs:** No fractional seconds (`3.5s`), no runtimes under 4s or over 30s, never over 15,000 characters.
- **Missing mouth locks or overflowing word budgets:** Silent clips need a clear silent lock; talking clips stay within `~2.5 words/sec` and never split sentences across `[0-1s]` rows.
- **Tag mistakes:** Never write `@Image1` in pure Mode B I2V (use `"the starting frame"` / `"the input image"`); never omit `THE REFERENCE SHEETS` when sheets are attached or `THE MOTION / PREVIS SOURCE` in Mode C.
- **Mode C1 failures:** Never render Clay-Previs as a blank studio void (destroys perspective) and never leave original reel audio unmuted before Step C2.

Hard formatting rules:
- **No character names** inside the prompt code block (visual handles and tags only; names appear only in the attach list above).
- **No aspect ratios** inside the prompt body.
- **No separate negative prompt blocks** — inline negations only.
- **Standalone prompts** — never reference previous chats or external projects.
- **Whole integer seconds only** (`4`–`30s`); ranges sum cleanly.
- **Under 15,000 characters** — verify before delivery.
- **English only** inside the fenced code block (except explicit non-English spoken lines inside `THE SCRIPT` and `AUDIO`).
- **Pre-prompt check is always plain chat text**, never inside a code block.

---

## QA & PRE-DELIVERY VERIFICATION

- [ ] Mode (A/B/C/D), Prompt Tier (Tier 1 Lean / Tier 2 Compact / Tier 3 Full), Camera Vibe, and Look (Smartphone Realism default vs. opt-in Cinema) settled
- [ ] Pre-prompt check sent (new scene/mode/cast) or skipped (iteration)
- [ ] **Mode B check:** Single flowing paragraph (~140–230w), ZERO ALL-CAPS headers, ZERO `[0-1s]` brackets, uses `"the starting frame"` (not `@Image1`), explicit `ZERO cuts, ZERO jump zooms`, active phone movement + 1–3 natural gestures
- [ ] **Mode A check:** Tier 2 Compact for simple 1–2 shots; Tier 3 Full only for 3+ shots / heavy props / complex staging; Shot-by-Shot whole seconds; cuts strictly between sentences; ~2.5 words/sec speech budget
- [ ] **Mode C check:** C1 preserves matte gray room blockout + Audio OFF; C2 matches `@Video1` duration exactly, includes `THE MOTION / PREVIS SOURCE`, and uses gap-free `[0-1s]`…`[T-1-Ts]` rows
- [ ] Tags match host syntax / attach order; zero invented handles; `THE REFERENCE SHEETS` included whenever sheets are attached
- [ ] Hard mouth lock present (Silent vs. Verbatim Dialogue vs. `@Audio1`) and audio explicitly diegetic + music-free
- [ ] Explicit eye-contact policy (direct-to-lens for Selfie/Talking/UGC; candid off-lens for Lifestyle/Swap)
- [ ] Smartphone Realism cues actively counter cinema polish (unless Cinema requested); native `25fps`; matte real skin tail; zero separate negative prompt block
- [ ] **Total character count strictly under 15,000**

---

## REAL-WORLD INFLUENCER REPAIR PASS

| Symptom | Fix |
|---|---|
| Unwanted jump-zoom or hard cut mid-take in Mode B | Remove all `[0-1s]` timestamps and ALL-CAPS headers; rewrite as **Tier 1 single flowing paragraph** with explicit `ZERO cuts, ZERO jump zooms, ZERO transitions` |
| Selfie or I2V clip looks stiff, robotic, or like an AI avatar on a tripod | Replace static framing with **Active Handheld Selfie** movement (20–40° wrist tilt/rotation, smooth arm pull-in) + 1–2 loose human gestures (hair tuck, quick peace sign with motion blur) and delete per-second muscle checklists |
| Output looks like a glossy AI commercial / movie | Restore Smartphone Realism cues (`unedited smartphone video`, `NOT a cinema production`, `zero beauty smoothing`) and strip cinematic lighting/atmosphere adjectives |
| Plastic / waxy / over-smoothed skin | Strengthen skin lines (`natural pore-level skin texture, subtle imperfections, matte real skin, zero beauty filter, zero plastic sheen`) |
| Silent clip starts mumbling or talking gibberish | Add explicit silent lock (`NO SPEAKING — CRITICAL` in Mode A/C, or `strictly no speaking` in Mode B) and remove implied vocal cues |
| Talking clip rushes words or breaks lip-sync | Script exceeded `duration × 2.5` words — trim lines or add whole seconds, keep cuts strictly between sentences |
| Background music or lo-fi beat appears | Add `THE SOUND — CRITICAL` high in Mode A/C or tighten the Mode B closing tail (`strictly no music, no score, no beat`) |
| Gray studio backdrop, panel lines, or headless neck leaks in | Include `THE REFERENCE SHEETS — CRITICAL` high in the prompt and state `complete living person with her head and natural neck` |
| Gray clay or source performer bleeds through in Mode C | Strengthen `THE MOTION / PREVIS SOURCE — CRITICAL` (`zero gray clay, zero mannequin, zero source face/clothes`) and run C1 Clay-Previs first |
| Perspective shifts or original reel music leaks in Mode C | Keep matte gray 3D clay room blockout geometry in Step C1 (never blank studio void) and mute/strip Clay-Previs audio before Step C2 |
| Hard cuts in Mode C miss the original video's timing | Sync `ACTION TIMING` strictly with gap-free `[0-1s]`…`[T-1-Ts]` rows matching `@Video1` |
| Two consecutive Mode A shots look almost identical | Change focal length, camera height, and angle together across the cut using the Creator Lens Ladder |
| Product label garbles or prop switches hands | Escalate to **Tier 3** and add `THE HANDS AND [PROP] — CRITICAL` with exact `LEFT`/`RIGHT` roles and exact printed words in quotes |
| Subject stares awkwardly into lens during candid B-roll | Set explicit off-lens gaze target (`eyes on her coffee cup and street, never looking into lens`) |
| Subject avoids camera during talking-head hook | Explicitly write `direct conversational eye contact straight into the camera lens` |
| Simple 5s I2V clip drifts or fights the starting image | Switch to **Mode B Tier 1** single paragraph, reference `"the starting frame"` (never `@Image1`), and stop re-describing room/wardrobe details already visible in the image |
| Prompt exceeds 15,000 characters | Drop down a prompt tier where appropriate and tighten restated prose — never cut `CRITICAL` locks or script lines |
