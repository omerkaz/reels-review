---
id: ours-same-hormones-3d-v1
title: Same Hormones, Different Hair (3D v1)
creator: "@huseyinajuz"
analysed: 2026-12-06
scores:
  hook: 4
  pacing: 3
  rhythm: 4
  narrative: 4
  continuity: 5
  visual: 4
  sound: 2
verdict: One 3D world on four shots held together by camera moves and a seamless loop. Cuts sit just before each line, but the voice runs 162 wpm with no bed, no effects and a 14.7 s gauge shot at the end.
---

# @huseyinajuz: Same Hormones, Different Hair (English, 3D explainer, v1 prototype)

Source: our master `video/reels-3d/same-hormones-different-hair/renders/same-hormones-3d-v1.mp4`, symlinked as
`references/ours-same-hormones-3d-v1.mp4`. 1080×1920, 30 fps, 37.0 s. Gemini TTS (en-us-tutor-5), three.js in
HyperFrames, word-timed captions. Script and shot list: `reels-3d/same-hormones-different-hair/SCRIPT.md`. Numbers come
from `measurements/ours-same-hormones-3d-v1/`. *Judgement* marks opinions. References for comparison: rivets
(3D explainer) and run club (satire).

## 1. Hook: the first 2 seconds

![first 2 s, every 0.25 s](../frames/ours-same-hormones-3d-v1/hook.jpg)

- **Voice:** from **0.21 s**: "Two people can have the same hormones, and only one loses his hair." By 2.0 s:
  "Two people can have the same hormones,".
- **Text:** the caption chunk is on screen from frame 0 (white, key words green, top), plus the name card
  "Hüseyin Ajuz · 12 years · 3,200+ cases" (0–2.6 s) and the PERSON A / PERSON B pills.
- **Picture:** two cut-open scalp blocks side by side, slow push down. First-shot motion **0.010**, the stillest
  opening of our three (references: rivets 0.007, run club cuts at 1.63 s). First hard cut at **8.40 s**. The
  caption changes at ~2.3 s.
- **Mechanism:** a paradox (same input, different outcome), the same move as the rivet reel's "why rivets, not
  screws".
- *Judgement (4/5):* voice, text and subject from frame 0, a real paradox, and a visual event inside 3 s. Not a 5:
  muted, the two blocks don't say "only one loses his hair". B's thinning only shows at 18 s.

## 2. Pacing: cuts per minute, typical shot length

| metric | ours | rivets | run club |
|---|---|---|---|
| shots / cuts | 4 / 3 (all hard) | 13 / 12 | 64 / 63 |
| cuts per minute | **4.9** | 7.0 | 33.9 |
| median shot | **9.13 s** (p10 5.4, p90 13.2, max **14.7**) | 7.6 s | 1.65 s |
| in-shot motion (median per shot) | **0.028** | 0.015 | 0.006 |

| shot | start | length | motion | content |
|---|---|---|---|---|
| 1 | 0.0 | 8.4 s | 0.010 | two samples, push down, crane to eye level (scripted shots 1–2, one move) |
| 2 | 8.4 | 9.9 s | 0.046 | papilla macro, whip to B, orbit and pull-back (scripted 3–4a) |
| 3 | 18.3 | 4.1 s | 0.008 | side by side, B shrinks on thinner / shorter / weaker |
| 4 | 22.3 | 14.7 s | 0.083 | gauge panel rises, both dials, close-ups, crane back to frame 0 (scripted 5–7) |

- The script lists 7–9 shots, but 4 of its boundaries are camera moves, not cuts (checked on `nearmiss.jpg`: the whip
  at 10.1 s, the panel rising at 23.1 s, the crane back at 33.8 s).
- *Judgement (3/5):* something new arrives every 1–3 s (labels, receptors, needles), and motion is twice the rivet
  reel's. But the last shot holds 14.7 s through four beats (dials, can't change, can change, CTA), and shot length
  doesn't follow the beats.

## 3. Rhythm: do cuts land on the voice and music beats

| cut → nearest … | median | chance | p (shift) |
|---|---|---|---|
| new sentence | 0.24 s | 0.74 s | 0.12 (only 3 cuts) |
| new phrase (incl. clauses) | 0.24 s | 0.56 s | 0.17 |
| VAD pause edge | 0.11 s | 0.49 s | 0.07 (all 3 cuts sit inside a pause) |
| word start | 0.24 s | 0.13 s | 0.79 (cuts sit in the gap before a word, not on one) |

- All 3 cuts fall 0.12–0.25 s **before** a new line ("But genes are real", "The hair comes back", "So picture two
  dials"), and none lands mid-word. The script sets 0.06 s before the word; the measured lead is longer
  (*judgement*: the cuts sit inside the preceding pause, and whisper word onsets drift by about 0.1–0.2 s).
- There's no music, so there are no beats to land on (librosa's 136 BPM is a grid fitted to the voice).
- Six pauses of 0.45–0.68 s (4.16, 5.25, 12.32, 21.79, 28.03, 32.93 s). Only the 21.79 s one holds a cut; the
  other two cuts sit in short pauses, and five long pauses pass under a moving camera.
- *Judgement (4/5):* every cut is on a line. With 3 cuts there isn't enough rhythm to call it more.

## 4. Narrative arc / beats

| time | beat | line |
|---|---|---|
| 0.2–5.7 | **Hook** | Two people can have the same hormones, and only one loses his hair. Here's why. |
| 5.7–8.4 | Same input | The same DHT reaches both roots. |
| 8.4–12.6 | **Build** (BUT) | But genes are real. They decide how sensitive your roots are. |
| 12.6–22.3 | Mechanism | DHT makes the follicle a little smaller with every cycle… thinner. Shorter. Weaker. |
| 22.3–28.5 | **Turn** (two dials) | So picture two dials. Genes set the sensitivity. The inside sets the speed. |
| 28.5–33.2 | **Payoff** | You can't change your genes. You can change what's happening inside. |
| 33.2–37.0 | CTA + loop | Comment MAP for the five places Hüseyin looks. → frame 0 |

- *Judgement (4/5):* every beat is there, and "two dials" is a good reframe. Not a 5: there's no second open loop
  (rivets plants one at 3.7 s), and the payoff arrives at 28.5 s and is spoken without any pause or sound change
  around it.

## 5. Continuity: transitions, camera moves

- 3 hard cuts, 0 dissolves. Everything else is camera choreography in one world: crane, macro track, a 0.9 s whip
  between the two papillae, an orbit, the gauge panel rising out of the same floor.
- **Seamless loop:** the last frame is frame 0's camera, and the voice ends 0.36 s before the file does (VAD).
- *Judgement (5/5):* one world, moves instead of cuts, and a loop. This matches the rivet reel at its best.

## 6. Storyboard

![storyboard every 2.5 s](../frames/ours-same-hormones-3d-v1/storyboard.jpg)

![first frame of each shot](../frames/ours-same-hormones-3d-v1/shots.jpg)

## 7. Visual style

- **3D**, Look A: stylised cut-open scalp tissue (epidermis, collagen, fat lobules), amber DHT molecules,
  anodised gauge panel. Navy studio sweep, soft key, shallow depth of field on the macros.
- **Captions:** Inter 800 at 78 px on a 1080 frame, top (y 262), white with key words in green #7eda57, no karaoke
  dimming. Labels are 25 px amber pills. CTA card in League Gothic. The "Schematic · Educational content, not
  medical advice." footer was taken off the re-rendered master (2026-12-06); the disclaimer now lives in the post
  caption.
- Compared with rivets: the same layered idea (claim / label / card), but no on-screen source line now, and our labels are about half
  the relative size of rivets' label pills, and we have no big colour-coded number or word moment.
- *Judgement (4/5):* a premium, consistent look where the materials explain the biology. Labels at 25 px are too
  small for a phone, and the hook uses the body caption style rather than a title treatment.

## 8. Sound

| metric | ours | rivets | run club |
|---|---|---|---|
| loudness | −14.0 LUFS, LRA **2.3**, TP −2.7 dBTP | −14.5, LRA 3.0, TP +0.1 | −14.7, LRA 4.2, TP −0.6 |
| speech rate while speaking | **161.5 wpm** (84 words, coverage 84 %) | 126 | 135 |
| median pause | 0.32 s | 0.42 s | 0.20 s |
| under the voice | −41.2 dBFS in pauses, low-band share 0.05 → **no bed** (voice tail only) | music bed, 17.9 dB under | music bed, 8.3 dB under |
| effects (strong onsets off speech) | 1 | 0 | 11 |

- Voice only: clean (mean word confidence 0.975), on target loudness and peak. Nothing under it, and no hit, swell or
  drop anywhere.
- *Judgement (2/5):* audible but flat. One voice at 162 wpm with LRA 2.3, and no sound marks the structure.

## 9. What we take for our reels

1. **Add a bed and three hits.** Put a low pad 15–18 dB under the voice, like rivets' 17.9 dB, and add soft hits
   on "But genes are real" (8.4 s), on each shrink step (thinner / shorter / weaker, 19–22 s), and on the padlock
   (24–25 s). Drop the bed for ~0.5 s before "You can't change your genes" (28.5 s), the way rivets goes silent
   before its payoff.
2. **Slow the voice and open the turns.** 162 wpm against 126–135 in the references. Re-take or stretch the voice to
   about 140 wpm, and widen the pauses before "So picture two dials" and "You can't change your genes" to 0.6 s.
   `words.js` re-times the film automatically.
3. **Split the 14.7 s gauge shot.** Cut 0.06 s before "Genes set" (24.1 s), "You can't change" (28.5 s) and "Comment"
   (33.3 s). That gives 7 shots and a median near 5 s, like Security Guards.
4. **Make the hook readable muted.** At 2–3 s, show B's surface hair thinning or a "ONLY ONE" word card, so the
   paradox is on screen, not only in the caption.
5. **Raise labels from 25 px to ≥ 36 px** and give the turn one big word (SENSITIVITY / SPEED in League Gothic).

## Method

Same tools as the references (README). Cuts: `scenes.py` default (ffmpeg scene ≥ 0.30) found 3 cuts, all matching
the script's "(cut)" marks; peaks at 10.1, 23.1 and 33.8 s are camera moves (`nearmiss.jpg`). Transcript:
`transcribe.py --lang en` (whisper hears "Hussein" for Hüseyin). Audio: `audio.py`. Bed label: pause level −41 dBFS
but only 5 % of its energy below 150 Hz, so it's the voice's tail, not music (`frames/…/spectrum.png` shows dark
gaps).
