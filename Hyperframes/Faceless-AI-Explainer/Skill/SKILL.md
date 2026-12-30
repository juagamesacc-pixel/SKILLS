---
name: usmanwithai-pro-edits
description: >-
  Create vertical faceless AI-tool explainer videos in the exact UsmanWithAi
  "pro-level edits" style: dark warm backdrop with centre glow and dust,
  serif display headlines with coral italic accents, outline tool-number
  cards, real UI demo cards, mono kickers, and word-by-word karaoke captions
  with a salmon pill on the spoken word. Use for 9:16 listicle/explainer
  Shorts about AI tools, apps, or workflows with a TTS voiceover — whenever
  the user asks for this channel's style, "pro-level edits", faceless
  numbered-tool videos, or to mimic the reference video.
---

# UsmanWithAi Pro Edits — locked style skill

Reverse-engineered frame-by-frame from the reference: *"UsmanWithAi – Claude
Not Giving Pro-Level Edits？ Give It These 5 Tools"* (480×854, 30 fps, 3459
frames, 115.32 s, 303 spoken words). Every number in `references/` was
measured on that file (native HyperFrames `measure` + OpenCV/pill/OCR/audio
passes). Values marked *(est.)* are visual estimates; everything else is
measured. **Build to the measured values, not to taste.**

## The style in one line

Faceless vertical listicle: a near-black warm canvas, a soft warm radial glow
dead-centre, slow dust specks, cream serif headlines (one coral italic word
per statement), numbered tool cards with real app screenshots in dark
rounded cards, tiny mono kickers stamping each beat, and karaoke captions at
the bottom whose *current* word sits black-on-salmon in a pill. Voice is a
clean, fast, compressed TTS with **no music and no SFX**.

## Non-negotiable lock-ins

| Element | Locked value |
|---|---|
| Canvas | 9:16 vertical (1080×1920 build; reference measured at 480×854, scale ×2.25) |
| Background | Warm near-black `#171614` + radial glow centred (50%, 52%), peak +~23 luminance points, radius ≈300 px @480w |
| Grade | Luma ≈28, contrast ≈15–24, saturation ≈0.25, warmth ≈9 (very dark, muted, warm) |
| Headline type | Serif, cream `#EEF0EB`, ink height 48–66 px @480w; emphasis word in coral italic serif |
| Kicker type | Mono uppercase, ink ≈13 px @480w, wide tracking, `#D4D7CF`, sits 12–24 px above its headline |
| Caption type | Extra-bold sans, ink 31–40 px @480w, sentence case as spoken; spoken word = black `#181210` (est.) on salmon pill `#CE755A`; previous words cream white |
| Caption zone | Ink y 0.823–0.872 of frame height, block centred; pill height 43 px @480w, radius ≈12 px |
| Caption timing | Highlight switches on the word's start (median offset +0.01 s); pill grows left-origin ~4–6 frames @30 fps; outgoing group fades ~3 frames first |
| Pacing | Visual change every ~0.5–0.8 s (median hold 0.6 s); voice 2.6 words/s (158 wpm) |
| Tool cards | Outline numeral + `TOOL ONE` mono + icon tile + serif name + descriptor; entrances staggered (icon pop → blur-in name → descriptor fade ≈0.5 s later) |
| Transitions | Blur-in/deblur serif words, icon scale-pop, phrase flourish circle, stamp, selection-box, checklist ticks; ONE bloom-flash cut per act break (1-frame rise, ~10-frame decay) |
| Audio | Voice only. −16.1 LUFS integrated, TP −0.7 dBTP, LRA 1.8 LU, median pitch ≈205 Hz. No music, no SFX bed |
| End card | Logo, serif question with coral italic last word, fake comment pill, salmon CTA pill, tiny credit line |

Read `references/measured-parameters.md` for the full numeric spec,
`references/edit-grammar.md` for the beat-by-beat structure to reuse, and
`references/voice-and-audio.md` before generating any voiceover.

## Workflow (strict)

1. **Script to the cadence.** Short sentences, 1.5–3 s each; isolate tool
   names as their own slow lines ("Tool 1, FFmpeg."). Target 2.6 words/s.
   Structure: hook → problem reframe → numbered tools (3–5 s each) → bonus
   tool → setup/demo montage → "tools aren't enough" reframe → payoff
   (turn style into a skill) → 2–3 quick tips → CTA question. See the
   timestamped beat sheet in `references/edit-grammar.md`.
2. **Generate the voice** with HyperFrames TTS (Kokoro) and verify it:
   median pitch 190–220 Hz, −16 LUFS ±1, true peak ≤ −0.7 dBTP. Re-voice if
   outside. (`references/voice-and-audio.md`)
3. **Transcribe word-level** (`hyperframes transcribe`, Parakeet preferred).
   Caption timings come from these word starts — never hand-guessed.
4. **Build** per `references/hyperframes-build.md`: one sub-composition per
   beat/tool card, one captions host (`data-track-kind="captions"`), all
   times as `frame ÷ fps` rounded **down**. Background (glow + dust) is a
   shared full-bleed layer in every scene.
5. **Check then diff:** `hyperframes check` must pass; render and
   `hyperframes diff` against yourself at tool entrances, caption switches,
   and the flash frame. Caption ink height and pill position must match the
   measured boxes within a few px (scaled).

## Hard rules (deviations break the style)

- No music, no SFX, no whooshes. The reference is voice-only; 4 micro-bursts
  in 115 s are editing artifacts, not a sound bed.
- No camera footage, no talking head, no photo zooms (the reference mocks
  them). Visuals are HTML/CSS rebuilds and real UI screenshots in cards.
- No hard-cut caption swaps: outgoing words fade (~3 frames), the pill
  grows under the new word (~4–6 frames). No per-word pop/scale on the text.
- Serif headlines are cream, never white-pure and never bold; only the
  single emphasis word may be coral italic.
- Mono kickers are uppercase, tracked-out, and change only at beat changes.
- Keep the whole frame dark: if a scene's mean luminance exceeds ~35 @480w
  (outside flash frames), the card/glow is too bright.
- Times are frame-exact: `t = frame / fps` rounded down (frame 83 @30 fps =
  2.766666). A rounded-up time lands a frame late.

## Files

- `references/measured-parameters.md` — palette, zones, type sizes, caption
  system, particles/glow, pacing (all measured, dual-scale @480w/@1080w).
- `references/edit-grammar.md` — timestamped beat sheet + reusable scene
  patterns (tool card, stamp, eye, selection box, checklist, X-card, outro).
- `references/voice-and-audio.md` — voice profile and TTS/loudness spec.
- `references/hyperframes-build.md` — HyperFrames composition blueprint,
  pill/caption recipe, entrance recipes, font mapping, QA checklist.
