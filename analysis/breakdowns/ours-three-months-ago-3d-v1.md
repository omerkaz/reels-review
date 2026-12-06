---
id: ours-three-months-ago-3d-v1
title: What Happened Three Months Ago? (3D v1)
creator: "@huseyinajuz"
analysed: 2026-12-06
scores:
  hook: 4
  pacing: 4
  rhythm: 4
  narrative: 4
  continuity: 4
  visual: 4
  sound: 2
verdict: The fastest-cut of our three (14.9 cuts/min, 3.2 s median shot), hopping between the scalp and a 3D time ring on the voice's beats. But the voice runs 158 wpm with no bed and no effects.
---

# @huseyinajuz: What Happened Three Months Ago? (English, 3D explainer, v1 prototype)

Source: our master `video/reels-3d/three-months-ago/renders/three-months-ago-3d-v1.mp4`, symlinked as
`references/ours-three-months-ago-3d-v1.mp4`. 1080×1920, 30 fps, 40.3 s. Gemini TTS (en-us-tutor-5), three.js in
HyperFrames. Script and shots: `reels-3d/three-months-ago/SCRIPT.md`. Numbers come from
`measurements/ours-three-months-ago-3d-v1/`.

## 1. Hook: the first 2 seconds

![first 2 s, every 0.25 s](../frames/ours-three-months-ago-3d-v1/hook.jpg)

- **Voice:** from **0.10 s**: "Your hair didn't start falling today." By 2.0 s: "Your hair didn't start falling".
- **Text:** caption from frame 0; name card "Hüseyin Ajuz · Certified Trichologist" 0–2.4 s.
- **Picture:** the scalp cut open with one loose hair drifting down and the camera rising. First-shot motion
  **0.075**, the most of any of the five reels. First cut at **2.70 s**, to the time ring.
- **Mechanism:** denial of the obvious ("not today"); the real question ("three months ago") only comes at 2.7–5.1 s.
- *Judgement (4/5):* fast, moving, a cut inside 3 s, voice and text from frame 0. Not a 5: the surprising specific
  (three months) lands after 2 s, and the first line alone is a statement, not a question.

## 2. Pacing: cuts per minute, typical shot length

| metric | ours | rivets | run club |
|---|---|---|---|
| shots / cuts | 11 / 10 (all hard) | 13 / 12 | 64 / 63 |
| cuts per minute | **14.9** | 7.0 | 33.9 |
| median shot | **3.20 s** (p10 2.7, p90 5.8, max 6.1) | 7.6 s | 1.65 s |
| in-shot motion | **0.033** | 0.015 | 0.006 |

- Shots: 2.7 (today) · 2.8 (ring) · 3.8 (growth → shock) · 2.1 (resting) · 3.1 (shedding) · **6.1** (rewind, four
  objects) · 2.7 (settles) · 3.7 (keeps going) · 5.8 (inside: iron, thyroid, gut) · 3.2 (timeline) · 4.3 (CTA →
  loop).
- *Judgement (4/5):* a new shot every 2–6 s, nothing static, and shot length follows the line (the 6.1 s list
  shot carries four objects). Not a 5: no visible speed-up into the build or a held beat before the payoff.

## 3. Rhythm: do cuts land on the voice and music beats

| cut → nearest … | median | chance | p (shift) |
|---|---|---|---|
| new sentence | 0.24 s | 0.82 s | **0.00** |
| new phrase (incl. clauses) | **0.13 s** | 0.51 s | **0.00** |
| VAD pause edge | 0.19 s | 0.77 s | 0.04 |
| word start | 0.12 s | 0.12 s | 0.59 |

- 80 % of cuts fall within 0.5 s of a new phrase (70 % of a new sentence). Median lead is 0.11 s before the line.
  Beats start on clauses ("many roots switch to resting,"), which is why phrase fits better than sentence.
- 2 cuts are flagged mid-word (20.53 s "was", 32.77 s "your"), but both sit inside a VAD pause (20.32–20.77 s and
  32.61–33.03 s). Whisper's word times drift there; the cut is clean (*judgement*).
- No music, so no beat to land on.
- *Judgement (4/5):* every cut is on a phrase or a pause, with no real mid-word cuts. Nothing in the sound marks the
  turns, so not a 5.

## 4. Narrative arc / beats

| time | beat | line |
|---|---|---|
| 0.1–5.1 | **Hook** + open question | Your hair didn't start falling today. Something happened about three months ago. |
| 5.5–14.5 | **Build**: the mechanism | Hair grows in cycles… roots switch to resting… shedding shows up two to three months later. |
| 14.5–20.6 | Rewind (the list) | So rewind. An illness. A birth. A crash diet. A hard month. |
| 20.6–27.0 | **Turn** | If it was one shock, it often settles. If it keeps going, it's usually not just stress. |
| 27.0–32.8 | Inside | Something inside may still be off: iron stores, thyroid, gut. |
| 32.8–36.0 | **Payoff** (action) | Write your timeline down, and take it to your doctor. |
| 36.0–40.3 | CTA + loop | Comment TIMELINE… → frame 0 |

- *Judgement (4/5):* a clear detective structure with a real turn ("not just stress"), and the timeline payoff
  answers the "three months ago" hook. Not a 5: the "inside" beat names three things it doesn't pay off, and the
  payoff is an instruction rather than a memorable line.

## 5. Continuity: transitions, camera moves

- 10 hard cuts, 0 dissolves. Two sets on one navy floor: the scalp block and the time ring with four plinths. The
  camera moves inside every shot (motion 0.012–0.075); the plinth truck at 14.5–20.5 s is one continuous move (its
  0.35 hist peak is the lamp lighting up, not a cut).
- **Seamless loop:** the last frame matches the first (same camera; the falling hair at the same point of its path).
  The voice ends 0.33 s before the loop.
- *Judgement (4/5):* one world, consistent, and a loop. The hard cuts between ring and scalp are motivated by the
  voice, not by match moves (no object or motion carried across), so it sits one below Same Hormones.

## 6. Storyboard

![storyboard every 2.5 s](../frames/ours-three-months-ago-3d-v1/storyboard.jpg)

![first frame of each shot](../frames/ours-three-months-ago-3d-v1/shots.jpg)

## 7. Visual style

- **3D**, Look A tissue plus a dark anodised time ring with an amber hand and trail, and four object vignettes
  (thermometer, baby bottle, plate, desk lamp) on glass plinths. The green arc for the timeline payoff is the one
  "good" colour moment.
- **Captions:** as in the series (Inter 800, 78 px, top, key words green). Labels are 25 px pills (GROWING, RESTING,
  2–3 MONTHS LATER, IRON STORES…); TIMELINE card in League Gothic; red-flag line at about 24 px. The "Schematic"
  footer was removed in the re-rendered master (2026-12-06).
- *Judgement (4/5):* the ring and the objects make an abstract timeline concrete, the strongest visual idea of the
  three. Labels and the red-flag line are too small for a phone.

## 8. Sound

| metric | ours | rivets | run club |
|---|---|---|---|
| loudness | −14.0 LUFS, LRA **2.2**, TP −4.4 dBTP | −14.5, LRA 3.0, TP +0.1 | −14.7, LRA 4.2, TP −0.6 |
| speech rate while speaking | **158 wpm** (96 words, coverage 90 %) | 126 | 135 |
| pauses | median 0.30 s; only 3 over 0.4 s (5.12, 20.32, 32.61 s) | median 0.42 s, 8 over 0.5 s | median 0.20 s |
| under the voice | −32.5 dBFS in pauses, low-band share 0.01 → **no bed** | music bed | music bed |
| effects | 0 strong onsets off speech | 0 | 11 |

- *Judgement (2/5):* clean voice (confidence 0.96) at the right loudness, but nothing else. The "shock" wave, the
  rewinding hand and the objects rising all happen in silence.

## 9. What we take for our reels

1. **Sound the objects and the hand.** A tick-back on the rewind (14.5 s), one soft hit per object on its word
   (15.5–20.5 s), and a low pulse that falters on "iron stores, thyroid, gut" (27–32 s), matching the vessels. Add
   a bed 15–18 dB under the voice.
2. **Give the turn a breath.** Only 3 pauses over 0.4 s. Add 0.5–0.6 s before "If it keeps going" (23.3 s) and before
   "Write your timeline down" (32.8 s). Slow the take to about 140 wpm.
3. **Put "3 MONTHS" in the hook.** Bring "three months ago" into the first 2 s ("Your hair loss started three months
   ago."), or flash the ring's 3 MONTHS AGO label as a big card at 1–2 s.
4. **Labels from 25 px to ≥ 36 px;** the red-flag line to ≥ 30 px with more contrast.
5. **Carry an object across one cut,** e.g. the falling hair from the scalp into the ring shot, to turn the hard
   cuts into match cuts.

## Method

`scenes.py` default found 9 hard cuts; added 9.27 s (bulb macro → wide resting follicles, score 0.27) after
`nearmiss.jpg`. Rejected the 19.43 s hist peak (continuous plinth truck). `transcribe.py --lang en`; whisper writes
"Hussein" for Hüseyin. Bed label: −32.5 dBFS in short pauses is reverb tail (1 % below 150 Hz; dark gaps in
`frames/…/spectrum.png`).
