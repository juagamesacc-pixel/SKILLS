# Measured parameters — UsmanWithAi reference (strict spec)

Source: 480×854 @30 fps, 3459 frames, 115.32 s. Methods: HyperFrames
`measure probe/cuts/events/look`, PySceneDetect, OpenCV per-frame pass,
salmon-pill segmentation (all frames), RapidOCR on 58 uniform frames,
ffmpeg loudnorm/astats, autocorrelation F0, Parakeet + Whisper-small
word timings. Scale column = ×2.25 for a 1080×1920 build (1920/854 = 2.248).

## Canvas & grade

| Parameter | Measured @480×854 | @1080×1920 |
|---|---|---|
| Size / fps | 480×854, 30/1 CFR, VFR no | 1080×1920 @30 |
| Duration | 115.321 s (3459 frames) | same |
| Codec in ref | H.264 + Opus, 451 kb/s total | — (render delivery differs) |
| Mean luma (look windows) | 26.8 / 30.3 / 27.8 / 27.9 | keep ≈27–30 |
| Contrast (look) | 15.2–23.8 | same (grade property, not px) |
| Saturation (look) | 0.242–0.262 | same |
| Warmth (look) | 8.6–9.4 | same |
| B/W share | 0 | same |

Grade translation: near-black background, muted colours, everything warm.
If your render's `measure look` luma > ~35 or saturation > ~0.35, darken/desaturate.

## Palette (sampled medians)

| Swatch | Hex | Used for |
|---|---|---|
| Background | `#171614` | Canvas base (warm black; corners sampled) |
| Glow centre (mean over centre box) | `#322722` | Radial glow falloff mid-zone |
| Glow peak (smoothed luminance) | ≈46 vs bg ≈23 | Glow adds ~+23 luma at centre |
| Caption pill | `#CE755A` | Active-word pill fill (interior median, gradient shaded) |
| Pill gradient (build recipe) | `#E89569 → #C96A4E` (est. from interior percentiles) | Vertical pill gradient + soft glow shadow beneath |
| Serif text | `#EEF0EB` | Headlines (bright-pixel median) |
| Mono text | `#D4D7CF` | Kickers/labels |
| Stamp red | `#9A574D` | "NOT ENOUGH" outline stamp glyph cores |
| Active caption word | `#181210` (est.) | Black text on pill |
| Inactive caption words | `#EEF0EB` | Same cream as serif |
| Coral accent (italic words, logo) | `#CE755A` family | Emphasis words, asterisk logo, pill labels |
| UI card | ≈#24211D fill, rows #2E2B26 (est. from frames) | Screenshot/demo cards, 1px rgba(255,255,255,.08) border (est.) |
| Terminal green | ≈#8FE388 progress (est. from frame) | Only inside demo UI, never chrome |

## Layout zones (normalised to frame height; ink boxes from OCR)

| Zone | y (norm) | Ink height @480 | Ink @1080 build | Notes |
|---|---|---|---|---|
| Outline numeral | ≈0.10–0.19 | ~55–70 px glyphs (est.) | ~125–155 px | Thin outline stroke, muted salmon-red; centred |
| Tool mono label (`TOOL ONE`) | 0.194–0.210 | 13 px | 29 px | Directly under numeral |
| Phrase kicker (mono) | 0.218–0.317 (scene-dependent) | 11–14 px | 25–32 px | 12–24 px @480 above its headline; opening kicker lowest (0.302) under shrinking logo |
| Icon tile | ≈0.23–0.33 | tile ≈64 px square (est. from frames) | ≈144 px | Dark rounded square (≈18% radius), brand glyph centred |
| Serif headline (tool name / statement) | 0.29–0.48 (2-line statements 0.32–0.47) | 48–66 px | 108–148 px | Centred; second line slightly smaller in 2-line settings |
| Descriptor (sans under tool name) | 0.46–0.477 | 14 px | 32 px | e.g. "cuts · joins · exports" |
| Demo card (screenshot/terminal/waveform) | ≈0.48–0.68 | — | — | Centred, width ≈86% of frame (est. from frames) |
| Caption ink | 0.823–0.872 | 31 px median (28–40 range) | 70 px (63–90) | Block centred horizontally |
| Caption pill | centre y 0.844 | height 43 px (p10–p90: 42–43) | 97 px | Radius ≈12 px @480 (28 @1080); present in 79.8% of frames |

## Typography

| Role | Family (build) | Size @480w (est. font-size) | @1080w | Weight / style | Tracking |
|---|---|---|---|---|---|
| Serif headline | Playfair Display (bundled substitute; see build notes) | 54–64 px | 122–144 px | Regular/medium, NOT bold | −0.01em (est.) |
| Serif emphasis word | same, italic | same as headline | same | Italic, coral `#CE755A` | same |
| Mono kicker/label | JetBrains Mono or IBM Plex Mono (bundled) | ≈18 px | ≈41 px | Regular, uppercase | +0.18em (est.) |
| Caption | Inter (bundled) | ≈38 px | ≈86 px | 900 (bundle max; visual = extra-bold) | −0.01em (est.) |
| Descriptor | Inter | ≈19 px | ≈43 px | 400 | 0 |
| Pill labels (`★ BONUS TOOL`) | Inter | ≈20 px (est.) | ≈45 px | 700, black on salmon pill | +0.02em (est.) |

Font-size figures are estimates derived from measured ink heights
(serif ink = ascender→baseline ≈0.8×font-size; mono caps ink ≈0.72×;
caption mixed-case ink to descender ≈1.0×). **Match by ink height**
(§QA in hyperframes-build.md), not by nominal size.

Serif identity traits (measured frames): modern high-contrast serif,
large x-height relative to caps, bracketed serifs, italic is a true italic
with swash-less forms ("pro-level", "mean.", "next?"). Playfair Display is
the closest *bundled* match; EB Garamond reads too light/small. For a closer
match ship a serif via `@font-face` in `assets/fonts/` — never an unbundled
family name without the file.

## Caption system (strict)

- **Words shown:** trailing window — the current word plus up to 2 preceding
  words (typical visible block 2 words; max 3). Block resets with a fade at
  phrase/sentence boundaries. Pill-gap segmentation of the reference:
  112 blocks, median block duration 0.64 s, block sizes 1 word ×43,
  2 ×48, 3 ×19 (segmentation misses some continuous pill moves; treat as
  approximate distribution, visual rule above is normative).
- **Active word:** black text on salmon pill, pill height 43 px @480w,
  horizontal padding ≈10–12 px, radius ≈12 px, soft warm glow/shadow under
  the pill (blurred offset copy, est. dy +4 px, blur 10 px @480w).
- **Inactive words:** cream `#EEF0EB`, same size/weight, tight word spacing.
- **Sync:** switch lands on the word's start. Measured offset of block
  starts vs Parakeet word starts: median +0.01 s (min −0.25, max +0.22).
  The pill highlight moves at each new word's start *inside* a block.
- **Transition (measured on consecutive frames, e.g. f132–147 "graphics." →
  "The problem"):** outgoing pill+word fade to ~0 over ≈3 frames; ~1 frame
  near-empty; new word fades in as the pill grows scaleX from **left origin**
  over ≈4–6 frames with slight overshoot glow; stable by ≈8 frames
  (0.27 s) after exit start. Text itself does not pop/scale.
- **Presence:** pill visible 79.8% of frames — blocks fade fully out between
  phrases, and captions are absent on the final end card.
- **Case/punctuation:** exactly as spoken/transcribed (sentence case,
  trailing periods kept when spoken as line ends).

## Background: glow + dust

- **Glow:** radial warm gradient centred at (0.500, 0.519) of frame;
  smoothed-luminance radial profile @480w (60 px bins from centre):
  44.3 → 35.9 → 28.3 → 24.4 → 23.0 → plateau ≈23 (bg). Corners ≈19–22.
  Build: radial-gradient ellipse, centre `#4A3A30` (est. peak colour)
  fading to transparent by ≈65% of half-width. Verify with `measure look --grid`.
- **Dust/specks:** median 21 specks/frame above grey-85 threshold in empty
  segments (real count higher incl. faint ones); speck area median 9 px²,
  p90 24 px² @480w (≈3–6 px soft bokeh dots, low opacity). Drift median
  0.77 px per 0.5 s (≈1.5 px/s @480w) — near-static, very slow float.
  Build: seeded pseudo-random dots (deterministic), slow sine drift only.

## Pacing & structure metrics

- 1 hard cut in 115.3 s (frame 2297, t=76.567, change 20.5) — a scene/act
  boundary, masked by a **bloom flash**: luminance 32.2 (median before) →
  54.7 (cut frame) → **69.1 peak (next frame)** → exponential decay
  (62.7, 56.2, 50.4, 46.6, 42.4, 40.0, 37.2, 35.2 …), 90% decay in 8 frames,
  settles slightly darker (≈25) in the new scene. Build: warm radial flash
  layer, opacity spike 1 frame, expo decay ~10 frames.
- Native events: 253 changes, 35 appears, 44 disappears, 92 holds; hold
  durations median 0.60 s (p10 0.50, p90 0.83, max 1.47) — something changes
  on screen roughly every 0.6 s (caption word switches dominate).
- Shots: 0–76.57 s and 76.57–115.32 s (one continuous graphic world; the
  "cut" is a flash at an act break, not a camera change).
- Tool-card spans (voice lines): T1 24.9–30.3 (5.4 s), T2 30.9–34.2 (3.3 s),
  T3 34.6–39.8 (5.1 s), T4 40.2–44.1 (3.9 s), T5 44.6–51.2 (6.6 s incl.
  sync explainer), Voice/Kokoro 51.2–56.3 (5.1 s), Bonus 57.1–63.0 (6.0 s).
- Entrances (consecutive-frame strips): icon tile scale/rotate pop ≈5–6
  frames; serif name blur-in + deblur ≈6–8 frames (starts blurred, y-offset
  small, opacity ramp); descriptor fade starts ≈0.5 s after name settles;
  serif phrase words fly in diagonally with motion blur (e.g. "pro-level"
  enters from upper-right f46→f58 ≈12 frames) then a hand-drawn coral
  ellipse strokes around the phrase over ≈0.4 s (f61→f70+, est.).
