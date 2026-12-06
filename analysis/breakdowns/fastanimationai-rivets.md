---
id: fastanimationai-rivets
title: Uçaklar neden vidayla değil perçinle birleştirilir?
creator: "@fastanimationai"
analysed: 2026-12-06
scores:
  hook: 3
  pacing: 3
  rhythm: 4
  narrative: 4
  continuity: 5
  visual: 4
  sound: 3
verdict: One continuous 3D world, 13 long shots joined by dissolves that land in the breath before each new chapter, and an end that loops seamlessly back into the opening frame.
---

# @fastanimationai: aircraft rivets (Turkish, 3D explainer)

Source: `references/fastanimationai-rivets.mp4`, 480×852, 30 fps, 103.66 s. This is an **earlier cut** than the public
reel ([Dgj-yf5xmvQ](https://www.instagram.com/reel/Dgj-yf5xmvQ/), 1080×1920, 101.38 s, posted 2026-12-05). The public
version swaps the hook (see section 1). Numbers below come from `measurements/fastanimationai-rivets/` (method per
section; full method at the end). Scores use the README rubric; everything marked *judgement* is an opinion.

## 1. Hook: the first 2 seconds

![first 2 s, every 0.25 s](../frames/fastanimationai-rivets/hook.jpg)

- **Voice:** starts at **0.07 s**: "Uçaklar neden vidayla değil perçinle birleştirilir?" (0.07–3.62 s, 6 words,
  99 wpm, slower than the 126 wpm body). By 2.0 s the viewer has heard "Uçaklar neden vidayla değil perçinle".
- **Text:** the full question is on screen from frame 0 as a four-line title, white with "PERÇİNLE" in yellow, top
  third. It stays until 3.5 s, then word-by-word captions take over.
- **Picture:** a mallet hanging next to a white wing over clouds, a nail driven into the skin. Almost static: the
  first shot's motion is 0.007 (pix, see Method), among the lowest in this video. First cut at **7.60 s**.
- **Second hook at 3.69 s:** "Üstelik bazı perçinler takılana kadar dondurucuda saklanıyor" plus a "DONDURUCUDA?"
  label. An odd specific (rivets kept in a freezer) that the video pays off at 49–66 s.
- **The public cut changes the hook** (checked by downloading it and running whisper): "Bir uçağı havada bir arada
  tutan şey ne? Vida değil, kaynak da değil." (0–5.48 s), title "BİR UÇAĞI HAVADA BİR ARADA TUTAN ŞEY NE?", and the
  freezer tease is gone. So the creator moved from "why X not Y" to an open "what holds it together?" plus the
  elimination ("not screws, not welds") in the first line.
- *Judgement (3/5):* a clear, odd question from frame 0, in voice and text together, and the freezer line at
  3.7 s is a strong second hook. By the rubric it stays at 3: the picture is static (motion 0.007) and the first new
  visual event comes at 3.5 s (title → captions), past the 3 s mark for a 4. The public re-cut shows the creator
  went after the opening too.

## 2. Pacing: cuts per minute, typical shot length

| metric | value |
|---|---|
| shots / cuts | 13 shots, 12 cuts, all soft (dissolves/morphs; none above ffmpeg scene score 0.28) |
| cuts per minute | **6.95** (8.7 → 6.9 → 5.2 by thirds: it slows down) |
| shot length | median **7.6 s**, p10 3.8 s, p90 13.6 s, max 15.9 s (shot 10, the wind-tunnel section) |
| histogram | 3–4 s: 2 · 4–6 s: 1 · 6–10 s: 8 · ≥10 s: 2 |
| in-shot motion (median pix per shot) | **0.015**, 2.5× the run-club reel's 0.006. Peaks 0.061 / 0.096 in the furnace and quench shots |
| sentences per cut | 2.17 |

- Long shots, but the picture keeps changing inside them: the camera pushes and pulls, objects swap, and a caption
  word lights up every ~0.5 s. A new label or stat appears every few seconds ("YALNIZCA SÜRTÜNME", "BOŞLUK",
  "%27", "%6", "6.000.000").
- The longest holds are shots 6 (34.4–49.1 s, 14.7 s: the rivet being bucked) and 10 (66.4–82.3 s, 15.9 s:
  protruding vs flush heads). Both run on in-shot animation and overlays.
- *Judgement (3/5):* fine for a mechanism explainer, but 7.6 s median shots with 13–16 s holds are slow for a
  100 s reel. The in-shot motion keeps it alive; the pacing doesn't build.

## 3. Rhythm: do cuts land on the voice and music beats

| cut → nearest … | median | chance | p (shift test) | share within 0.1 s (chance) |
|---|---|---|---|---|
| new sentence (first word of a line) | **0.20 s** | 1.01 s | **0.00** | 25 % (5 %) |
| VAD pause edge | 0.23 s | 0.74 s | 0.10 | 17 % (10 %) |
| word start | 0.13 s | 0.14 s | 0.35 | 42 % (37 %) |
| music beat (152 BPM) | 0.08 s | 0.10 s | 0.37 | 67 % (51 %) |
| onset (full mix) | 0.20 s | 0.06 s | 0.98 | 33 % (76 %) |

- **Cuts are tied to the narration's chapters, not to the music.** 11 of 12 cuts (92 %) fall within 0.5 s of a new
  sentence, and median lead/lag is +0.05 s. There are eight voice pauses longer than 0.5 s (starting 7.23, 24.64,
  30.49, 48.70, 66.01, 75.71, 82.05 and 89.37 s; 0.52–0.68 s each). Seven of them get a dissolve: six centred inside
  the pause, one (31.03 s) 0.02 s after the voice restarts. Only the 75.71 s pause (the %27 → %6 stat swap)
  has no cut. The voice takes a breath, the picture changes inside it, and the next line starts on the new image.
- Dissolves are 0.23–0.60 s long (hist half-peak width). They're timed by their midpoint, so 6 cuts count as
  "mid-word": the dissolve overlaps the first syllable of the new line ("Perçin", "usta", "Fırında", "Yani").
  It reads as a soft lead-in, not a mistake (*judgement*).
- Beat alignment is not significant (p 0.37), and cuts sit *away* from onsets (ratio 3.4) because they land in
  pauses.
- *Judgement (4/5):* deliberate chapter rhythm. It would be 5 if the beats or a sound hit marked the turns too.

## 4. Narrative arc / beats

| time | beat | line (abridged) |
|---|---|---|
| 0.0–3.6 | **Hook** (question) | Uçaklar neden vidayla değil perçinle birleştirilir? |
| 3.7–7.2 | Open loop 2 | Bazı perçinler takılana kadar dondurucuda saklanıyor |
| 7.8–17.3 | **Build**: option 1 fails | Çiviyle çakarsan… titreşimle kayıp çıkar |
| 17.3–25.1 | option 2 fails | Cıvatada boşluk kalır, somun döner ve düşer |
| 25.1–30.9 | option 3 fails | Kaynak yapsan… soğurken çatlar |
| 30.9–34.1 | **Turn** (reframe) | Perçin aslında ucu olmayan bir çividir |
| 34.1–49.2 | Mechanism | Usta vurur, karşı demir tutar, kuyruk şişer, ikinci baş oluşur → "boşluk yok" |
| 49.2–66.4 | Loop 2 paid | Sert perçinler fırın + soğuk su → yumuşar → dondurucuda günlerce: "buz dolabı perçini" |
| 66.4–82.4 | Extension: drag | Rüzgâr tüneli: çıkıntılı baş %27, gömme %6 → baş saca gömülür |
| 82.4–89.7 | Extension: scale | 6 milyon parça, yarısı bağlantı elemanı |
| 89.7–97.3 | Exception | Karbon fiberde perçin çakılmaz, delik zedelenir |
| 97.3–103.3 | **Payoff + loop** | Yani… uçağı havada tutan şey milyonlarca ucu olmayan çividir → the opening frame |

- An elimination structure (not a nail, not a bolt, not a weld), then a one-line reframe that makes the answer
  feel obvious. The second open loop (freezer) is planted at 3.7 s and paid at 49–66 s, the midpoint, which
  re-hooks the second half.
- *Judgement (4/5):* hook → build → turn → payoff is textbook, and the payoff restates the turn as a memorable line.
  The 66–97 s stretch is three loosely linked facts (drag, scale, carbon) that could be cut or reordered; that
  dilutes the ending.

## 5. Continuity: transitions, camera moves

- **Transitions:** 12 of 12 soft. The detector (lag-12 histogram distance) found 22 peaks; the visual check dropped
  10: in-shot motion (rivet gun and bucking bar entering at 35.1 and 38.0 s, restaging at 45.6 s), splash and steam
  inside the quench shot (54.5–56.7 s), overlay swaps (76.3, 76.7 s) and one duplicate peak. See
  `frames/fastanimationai-rivets/cutcheck.jpg` and `nearmiss.jpg`.
- **Match dissolves:** the nail panel becomes the bolt panel in the same framing (16.6 s). The rivet-head close-up
  carries from the bucking set to the wind-tunnel set (66.4 s). Weld cracks dissolve to loose rivets (31.0 s).
- **Camera:** slow continuous moves inside shots: pull-out along the fuselage (82–89 s, the 6-million-parts line,
  no cut), descent into the quench tank (53–57 s), push-ins on the rivet. Motion per shot 0.004–0.096.
- **Seamless loop:** the last shot (97.5 s) is the opening set (white wing, mallet), and the final frames fade into
  the opening title. A 0.51 s digital silence (97.07–97.58 s, silencedetect −50 dB) sits on the last transition, and
  the audio goes silent again at 103.09 s, so the replay starts clean.
- *Judgement (5/5):* continuity is a device here: one world, match dissolves, camera moves instead of cuts, and a
  loop.

## 6. Storyboard

![storyboard every 2.5 s](../frames/fastanimationai-rivets/storyboard.jpg)

![first frame of each shot](../frames/fastanimationai-rivets/shots.jpg)

| # | start | length | shot |
|---|---|---|---|
| 1 | 0:00.0 | 7.6 s | mallet + wing over clouds, title question |
| 2 | 0:07.6 | 9.0 s | green fuselage panel, nail through holes, vibrates loose |
| 3 | 0:16.6 | 8.4 s | same panel, bolt + nut, gap, nut spins off |
| 4 | 0:25.0 | 6.0 s | weld seam, sparks, crack ("ÇATLAR" in red) |
| 5 | 0:31.0 | 3.4 s | loose rivets on white ("UCU OLMAYAN ÇİVİ") |
| 6 | 0:34.4 | 14.7 s | cross-section: rivet gun + bucking bar, tail swells ("BOŞLUK YOK") |
| 7 | 0:49.1 | 4.4 s | chrome rivet pile, dark studio ("ÇAKILAMAYACAK KADAR SERT") |
| 8 | 0:53.5 | 3.6 s | furnace basket → quench tank, steam |
| 9 | 0:57.1 | 9.3 s | frosted rivet bed ("BİRKAÇ SAAT", "BUZ DOLABI PERÇİNİ") |
| 10 | 1:06.4 | 15.9 s | wing + engine, protruding vs flush head ("%27" red, "%6" teal) |
| 11 | 1:22.3 | 7.5 s | airliner exterior, pull-out ("6.000.000", "YARISI") |
| 12 | 1:29.7 | 7.8 s | carbon-fibre weave, rivet damages hole |
| 13 | 1:37.5 | 6.2 s | back to the opening wing + mallet (loop) |

## 7. Visual style

- **3D or 2D:** 3D, clean CG (*judgement*: a real-time or path-traced render with simple procedural materials,
  not photoreal).
- **Materials:** brushed aluminium and chrome rivets, painted green primer panels, matte white rivet stock, carbon
  weave, frosted metal. The material change *is* the explanation (chrome = hard, frost = cold-softened).
- **Light:** soft studio key with a sky/cloud backdrop for the aircraft sets. Dark studio for the rivet pile.
  Warm glow only for the furnace. Palette: sky blue, white, steel grey, olive green, plus one accent per stat.
- **Captions:** kinetic, word by word, top third: white bold sans, the active word in **yellow**, upcoming words
  dimmed. Second layer: small uppercase label pills near the bottom ("DONDURUCUDA?", "SOMUN GEVŞER") and big stat
  numbers colour-coded by meaning (red "%27" = bad, teal "%6" = good, yellow "6.000.000"). Third layer: a tiny
  source line at the bottom edge (e.g. "FAA-H-8083-31B", "NACA rüzgâr tüneli"), plus the @fastanimationai watermark.
- Local copy is only 480×852, so fine detail is soft. The public upload is 1080×1920.
- *Judgement (4/5):* a coherent, readable look with a smart caption hierarchy (claim / label / number / source).
  Not premium: flat materials, little depth of field, no grading.

## 8. Sound

| metric | value |
|---|---|
| loudness | **−14.5 LUFS** integrated, LRA 3.0 LU, true peak **+0.1 dBTP** (over 0: clipping risk on conversion) |
| voice | one Turkish voice (*judgement*: TTS, even prosody), 193 words, **126 wpm while speaking** (112 overall), coverage 88 %, 26 pauses (median 0.42 s) |
| bed | −35.4 dBFS in pauses, voice **17.9 dB** above it. 80 % of pause energy below 150 Hz (speech: 9 %): a low, bass-heavy bed (*judgement*: a sub/drone music bed, no clear melody in the spectrogram) |
| tempo | 152 BPM estimate. Cuts are not on the beats (p 0.37) |
| effects | **0** strong onsets outside speech: no SFX, not even for the mallet, gun or quench |
| structure | one deliberate drop: 0.51 s digital silence before the payoff line (97.07 s), then silence at the loop seam (103.09 s) |

- *Judgement (3/5):* clean, loud enough, the bed stays out of the way. But a mechanical subject with zero impact
  sounds, one flat bed for 100 s, and a true peak above 0 dBTP.

## 9. What we take for our reels

1. **Dissolve inside the breath.** Their chapter changes sit in 0.5–0.7 s voice pauses, with a 0.25–0.6 s dissolve
   centred within ±0.25 s of the next line's first word (median distance 0.20 s). Our sequences cut 0.06 s before the word that opens a beat
   (`reels-3d/security-guards/NOTES.md`). Keep that for hard cuts. For *chapter* changes, add a 0.5 s pause in
   the Gemini voice script and a ~0.4 s cross-dissolve (or a camera move through the set) centred 0.2 s before
   the next word.
2. **Long shots are OK in one 3D world if something moves every ~0.5 s.** 7.6 s median shots work here because the
   caption highlight, a label or the camera changes constantly (motion 0.015 vs 0.006). Our three.js shots can
   hold 4–8 s if the camera keeps travelling and a word-timed overlay lands on each beat. Don't hold a static frame
   with a static caption.
3. **Plant a second open loop at ~3–4 s and pay it at the midpoint.** "Some rivets are kept in a freezer" →
   "icebox rivet" at 49–66 s. For us: in "Same Hormones, Different Hair" plant the odd specific early (e.g. a
   number about receptor sensitivity) and pay it at ~20 s of 37 s.
4. **Elimination → reframe** is a good S3 Root-Cause structure: "not shampoo, not stress alone, not vitamins →
   it's the follicle's sensitivity". Then one sentence that sounds obvious once heard ("a rivet is a nail with no
   point").
5. **Caption hierarchy:** word-timed claim (top), a short uppercase label pill (bottom), colour-coded stat numbers
   (red = bad, teal = good), and a tiny source line. This fits our compliance needs (sources on screen) and our
   word-timed captions. Use red/teal only for meaning, never decoration.
6. **Loop the last shot into the first frame,** with a short silence at the seam. `three-months-ago` already
   matches the last frame to the first. Make it standard and end the voice ~0.5 s before the file ends.
7. **Don't copy:** the silent mechanics (add soft impact or foley hits on the turns: rivet strike, receptor
   "lock"), the +0.1 dBTP peak (keep ours ≤ −1 dBTP at −14 LUFS), and the drag/scale/carbon tail that dilutes the
   payoff.

## Method

- **Cuts:** `uv run $RF/scripts/analysis/scenes.py fastanimationai-rivets` with `--soft 0.12` (lag-12 RGB-histogram peaks; ffmpeg
  scene scores never exceed 0.28 here because every transition is a dissolve). 22 peaks found, 10 dropped after
  checking `cutcheck.jpg`, `nearmiss.jpg` and 5 fps strips (reasons in `measurements/…/cuts.config.json`).
  Motion = median 0.2 s frame difference of 36×64 frames per shot.
- **Transcript:** `$RF/scripts/analysis/transcribe.py --lang tr` (whisper.cpp small, token offsets → words; Silero VAD spans for
  speaking time and pauses). Mean word confidence 0.90. Whisper misspellings ("Sajlar", "demiz", "Gönme") don't
  change counts.
- **Rhythm:** `$RF/scripts/analysis/rhythm.py` (nearest-event distances, chance = 1000 evenly spaced times, p = 480 shifted cut
  lists).
- **Audio:** `$RF/scripts/analysis/audio.py` (ffmpeg ebur128; librosa HPSS beat track and onsets; RMS in VAD pauses; <150 Hz
  share). Silences: `ffmpeg -af silencedetect=n=-50dB:d=0.15`. Spectrogram: `frames/…/spectrum.png`.
- **Public version comparison:** downloaded Dgj-yf5xmvQ with `uvx --from yt-dlp yt-dlp` to /tmp, ffprobe +
  whisper on the first lines. Not kept in references/.
