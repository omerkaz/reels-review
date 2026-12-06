---
id: alengir-run-club-guy
title: THE RUN CLUB GUY
creator: "@alengir.jpg"
analysed: 2026-12-06
scores:
  hook: 4
  pacing: 4
  rhythm: 3
  narrative: 4
  continuity: 3
  visual: 4
  sound: 4
verdict: A satire built from 45 recognisable lines, one AI-illustrated picture per line (64 shots, 1.65 s median), with the brand's sweatshirt written into the punchline and the end card.
---

# @alengir.jpg: THE RUN CLUB GUY (Turkish, character-card satire)

Source: [instagram.com/reel/Dfuktq3x6ol](https://www.instagram.com/reel/Dfuktq3x6ol/), posted 2026-11-14, 36,746
likes and 389 comments (yt-dlp, 2026-12-06), views hidden. Caption: "sweat on, strava off". File:
`references/alengir-run-club-guy.mp4`, 960×720 (**4:3, not 9:16**), 30 fps, 111.57 s. Numbers come from
`measurements/alengir-run-club-guy/`. They replace the earlier notes in
`research/baseline-hermes/research/ig/Dfuktq3x6ol_BREAKDOWN.md` (that count was 40 shots at a 2.2 s median; the
tuned detector finds 64 shots at 1.65 s). *Judgement* marks opinions.

## 1. Hook: the first 2 seconds

![first 2 s, every 0.25 s](../frames/alengir-run-club-guy/hook.jpg)

- **Voice:** from **0.09 s**: "İstanbul'da beyaz yakalıların yeni bir hafta sonu ritüeli var." 9 words in 3.34 s
  (≈ **162 wpm**, the fastest line in the video). By 2.0 s: "İstanbul'da beyaz yakalıların yeni bir".
- **Text:** the whole sentence is on screen from frame 0, white, two lines, centred low.
- **Picture:** close-up of hands tying a running shoe on the Bosphorus promenade, bridge in the background. **Cut at
  1.63 s** to a crowd of runners. So there are two images in the first 2 s.
- **Mechanism:** recognition, not curiosity. It names a tribe (white-collar Istanbul), a place and a ritual, so the
  viewer immediately thinks of someone they know.
- *Judgement (4/5):* fast, specific, voice and text from frame 0, a cut inside 2 s. No surprise or number in the
  first line; the joke only starts at 8.5 s ("Pazartesi 9 toplantısına zor yetişiyordun").

## 2. Pacing: cuts per minute, typical shot length

| metric | value |
|---|---|
| shots / cuts | 64 shots, 63 hard cuts (no dissolves) |
| cuts per minute | **33.9** (37.1 → 30.7 → 33.9 by thirds) |
| shot length | median **1.65 s**, p10 0.84 s, p90 2.86 s, max 4.13 s |
| histogram | 0.5–1 s: 9 · 1–1.5 s: 17 · 1.5–2 s: 19 · 2–3 s: 14 · 3–4 s: 4 · 4–6 s: 1 |
| in-shot motion (median pix per shot) | **0.006** (image-to-video micro-motion; few camera moves) |
| sentences per cut | 0.70 (more cuts than lines) |

| act | time | shots | median shot |
|---|---|---|---|
| setup + character card | 0–17.2 s | 8 | 2.37 s |
| game 1 (the run) | 17.2–54.5 s | 28 | **1.32 s** |
| game 2 (the life around it) | 54.5–92.3 s | 19 | 1.87 s |
| turn + payoff | 92.3–109.2 s | 8 | 1.60 s |
| end card | 109.2–111.6 s | 1 | 2.3 s |

- One picture per line, and often two (a reaction or punch-in on the same line). The fastest stretch is the first
  game, where the jokes are shortest.
- *Judgement (4/5):* shot length follows the joke length, and the card at 14 s is a planned breather. It is close
  to uniform otherwise (p10–p90 is 0.8–2.9 s), with no slow beat before the payoff.

## 3. Rhythm: do cuts land on the voice and music beats

| cut → nearest … | median | chance | p (shift test) | share within 0.1 s (chance) |
|---|---|---|---|---|
| new sentence | **0.21 s** | 0.64 s | **0.00** | 22 % (8 %) |
| word start | 0.10 s | 0.13 s | 0.06 | 48 % (39 %) |
| VAD pause edge | 1.52 s | 1.42 s | 0.55 | 22 % (6 %) |
| music beat (112 BPM) | 0.15 s | 0.13 s | 0.78 | 29 % (36 %) |
| onset (full mix) | 0.05 s | 0.04 s | 0.80 | 86 % (91 %) |

- **Cuts follow the lines.** 63 % of cuts fall within 0.5 s of a new sentence (p 0.00 against shifted cut lists).
  The rest are mid-line punch-ins and reactions: **21 of 63 cuts (33 %) land inside a word**.
- Median lead/lag on the cuts that are near a line is +0.11 s: the picture changes just *before* the line.
- The voice barely pauses (median pause 0.2 s), so pause edges tell us nothing (p 0.55). 10 cuts fall in pauses.
- No relation to the music beat (p 0.78).
- *Judgement (3/5):* aligned to the script, not to sound. A third of the cuts land mid-word, which reads as
  slightly loose next to the rivet reel's chapter rhythm.

## 4. Narrative arc / beats

| time | beat | line (abridged) |
|---|---|---|
| 0.0–14.4 | **Hook / setup** | A new ritual: early to bed Saturday, 5 km on the Bosphorus at 7 on Sunday. Used to be late for the Monday 9:00 meeting, now first at the run |
| 14.4–17.3 | **Character card** | Turntable pedestal, pixel title "THE RUN CLUB GUY" types on, 2.9 s with music only |
| 17.2–54.5 | **Build, game 1**: the run | Apple Watch before the first run; Strava for the supermarket; "Kendim için koşuyorum" (Sude Naz was at every run); 4.98 km, so a lap around the café; 40 min running, 2 h sitting; 3 brands tagged; sprints for the marathon photographer; LinkedIn → "Disiplin!" |
| 54.5–92.3 | **Build, game 2**: the life | Leaves the rakı table: "Yarın erken koşu var"; late for the Monday 9:00 again (callback); "maraton koşmuşsun"; carbon plates for 5 km; a running vest that only fits the phone; a Strava heart, Sude Naz gives kudos (callback); "sakatlık" = the meyhane in Arnavutköy |
| 92.3–100.1 | **Turn** | Sleeps through the alarm, misses the run, reaches the coffee: everyone sweaty, he's showered and in his sweatshirt |
| 100.1–107.0 | **Payoff** | "Biraz ortaya geçeyim" → "O gün 1 metre koşmadın. Kulübün paylaşımında en öndeydin." |
| 108.4–111.6 | **CTA / product** | After a 1.5 s pause: "Link bir oda" in whisper, most likely "Link bio'da" (*judgement*). Product cut at 109.2 s: a studio shot of the sweatshirt, "alengir.co" |

- About 45 one-line observations escalate from the watch, to the people, to lying about it, to not running at
  all. Two callbacks (the Monday meeting at 8.5 → 61.3 s, Sude Naz at 27.3 → 84.2 s) make it feel written, not
  listed.
- **The product is inside the punchline:** "sweat'ini giymiştin" (97.8 s). The character wears the brand's
  sweatshirt in the payoff shots, and a background character wears it from 18.4 s on. The end card shows the same
  garment.
- *Judgement (4/5):* clear setup → escalation → turn → payoff, and the turn is earned. The middle runs long
  (75 s of game) and some beats could be cut without losing anything.

## 5. Continuity: transitions, camera moves

- **Transitions:** 63 hard cuts, no dissolves, no wipes. ffmpeg scores many of them only 0.13–0.25 because they
  join near-identical framings of different image-to-video takes (jump cuts, punch-ins). Checked on 15 fps strips:
  22.40, 28.23, 29.07, 29.90, 41.23, 47.50, 48.77, 58.60, 72.47, 101.50, 103.13 s are all real cuts (see
  `frames/alengir-run-club-guy/cutcheck.jpg`). The highest rejected peak (97.57 s, 0.09) is a caption change.
- **Camera:** almost none. Motion per shot has median 0.006, max 0.038; movement comes from the characters (walking,
  gestures), not the camera. Phone and watch screens are inserted as hand-held close-ups.
- **Character continuity:** one hero (dark hair, beard, grey tee) holds across all 64 shots, along with the
  recurring side characters (Sude Naz; the glasses-and-earphones guy in the AL-001 sweatshirt) and recurring places
  (promenade, café, office, meyhane).
- *Judgement (3/5):* consistent world and characters, but one transition type with no motivated cuts: no match
  cuts, no camera moves carried across a cut.

## 6. Storyboard

![storyboard every 2.5 s](../frames/alengir-run-club-guy/storyboard.jpg)

![first frame of each shot](../frames/alengir-run-club-guy/shots.jpg)

Key frames: 0:00 shoe-tying close-up · 0:14.2 turntable + pixel title card · 0:25 Strava on a phone at the market ·
0:32.5 watch showing 4.98 km · 0:47.5 marathon photographer · 0:52.5 LinkedIn post · 0:55 rakı table · 1:22.5 Strava
heart · 1:30 Arnavutköy meyhane · 1:37.5 showered hero in the sweatshirt among sweaty runners · 1:45 club photo,
hero front and centre · 1:50 product shot "alengir.co". About 10 of the 64 shots are phone or watch screens
(Strava, Instagram, LinkedIn, kudos): each one is a cheap visual punchline.

## 7. Visual style

- **3D or 2D:** 2D, semi-realistic stylised AI illustration, animated with image-to-video (*judgement*, consistent
  with the subtle in-shot motion of 0.006 and the take-to-take jump cuts).
- **Look:** warm, painterly, golden-hour and overcast Istanbul, muted greens, ochres and navy. Soft, flat light, no
  hard shadows. A game "character select" moment for the card (turntable pedestal, pixel font).
- **Captions:** one sentence per shot, white sans with a dark shadow, centred low, no word highlight and no karaoke.
  They're burned in and sometimes differ from the voice (e.g. "Sudenaz").
- **Frame:** 4:3 landscape inside a 9:16 feed, so a third of the phone screen is unused.
- *Judgement (4/5):* a recognisable, consistent look that carries the satire. The captions are plain and the 4:3
  frame wastes the screen.

## 8. Sound

| metric | value |
|---|---|
| loudness | **−14.7 LUFS** integrated, LRA 4.2 LU, true peak −0.6 dBTP |
| voice | one Turkish voice, second person (*judgement*: TTS or a very even read), 228 words, **134.5 wpm while speaking** (122.6 overall), coverage 91 %, median pause 0.2 s, only 2 pauses over 0.5 s (the card, 2.92 s; before the CTA, 1.54 s) |
| bed | −25.1 dBFS in pauses, voice only **8.3 dB** above it; 72 % of pause energy below 150 Hz. Sustained tonal lines in the spectrogram (`frames/…/spectrum.png`) → a real music bed, loud |
| tempo | 112 BPM estimate; cuts not on beats (p 0.78) |
| effects | 11 strong onsets outside speech (21.0, 25.6, 39.7, 56.7, 61.3 s and six in the end card, 103.2–111.3 s): hits or effects, not inspected one by one |
| structure | music alone carries the 2.9 s character card and the 1.5 s beat before "Link bio'da" |

- *Judgement (4/5):* the music does structural work: it fills the card, gives the CTA a beat, and keeps energy up
  under continuous talk. The bed is loud for an explainer but right for satire.

## 9. What we take for our reels

1. **THE TRIED-EVERYTHING GUY (S5) gets real numbers:** about 45 lines in 107 s, one picture per line, a median
   shot of 1.3 s in the game and about 2.4 s in the setup, the card held 3 s with music only. For a 45 s S5
   episode that means about 20 lines and 25–30 shots.
2. **Shots per line are cheap if most are cutaways.** About 10 of 64 shots are phone or watch screens, which we can
   build in HTML inside HyperFrames at zero cost (Strava, Instagram, a hair-loss forum, an Amazon cart of oils). In
   three.js, put one bathroom-cabinet set on many camera setups instead of 30 unique scenes.
3. **Put the offer inside the punchline.** Their product is named in the turn line ("sweat'ini giymiştin") and
   worn in the payoff shots before the end card. For Hüseyin, the "blood-test map" or the consultation should appear
   inside the turn ("Seven oils. One blood test."), then a 1–1.5 s music-only beat, then the spoken keyword.
4. **Callbacks make a list feel like a story.** Two callbacks (Monday 9:00, Sude Naz). Our S5 script should bring
   back one early object (the drain count, the "sorry for the lighting" caption) near the end.
5. **Test the card later.** They open with 14 s of recognition lines and put the card at 14.2 s as a re-hook; our
   S5 template puts it at 0–2 s. Worth an A/B on the first episode (*judgement*, unmeasured for our audience).
6. **Satire can take a louder bed (about 8–10 dB under the voice); explainers can't.** For the 3D explainers keep
   the voice 15–18 dB above the bed, like the rivet reel.
7. **Don't copy:** the 4:3 frame (we stay 9:16 and fill it), plain sentence captions (ours are word-timed), the
   33 % mid-word cuts (ours cut 0.06 s before a word), and the long middle. Cut the game to its best 60 %.

## Method

- **Cuts:** `uv run $RF/scripts/analysis/scenes.py alengir-run-club-guy --threshold 0.12` (ffmpeg scene score). The default 0.30
  found 39 cuts; `nearmiss.jpg` showed real cuts at 0.13–0.29, so the threshold was lowered and every cut between
  0.12 and 0.30 was checked on 15 fps strips (all real). Soft detection was off (no dissolves). Motion = median
  0.2 s frame difference per shot.
- **Transcript:** `$RF/scripts/analysis/transcribe.py --lang tr` (whisper.cpp small + Silero VAD). Mean word confidence 0.94.
  Whisper errors ("rütüveli", "Appleboch", "Link bir oda") don't change word counts.
- **Rhythm / audio / frames:** `$RF/scripts/analysis/rhythm.py`, `$RF/scripts/analysis/audio.py`, `$RF/scripts/analysis/frames.py` as documented in the README.
  Metadata: `uvx --from yt-dlp yt-dlp -j`, and the logged-out profile grid in a headless browser (views not shown).
