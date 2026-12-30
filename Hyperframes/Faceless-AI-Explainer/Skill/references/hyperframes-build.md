# HyperFrames build blueprint — UsmanWithAi style

Build in HyperFrames (HTML compositions, seeked paused timeline). Canvas:
build at **1080×1920 @30 fps** and scale the @480 measurements ×2.25, or build
at 480×854 exactly and let export upscale — either is valid; be consistent
and convert every px value below to your canvas.

## Composition architecture

- **Root** (`index.html`): `data-width/data-height/data-fps` = canvas,
  `data-duration` = total runtime (sum of scene slots, frame-exact).
  Root holds only: shared background layer, scene hosts, the captions host,
  and one `<audio>` (the voiceover, full length, with `id`).
- **One sub-composition per beat** in `compositions/`: hook, each tool card,
  bonus, setup montage, reframe, tips, outro. Scene `data-start`/`data-duration`
  from the voice word timings: `t = frame ÷ 30`, rounded **down**.
- **Background** is a full-bleed child (never the root fill): warm-black base
  `#171614` + centred radial glow + dust specks. Reuse the same component in
  every scene so the world never jumps at scene boundaries (the reference's
  only cut is a flash over a *continuing* background).
- **Captions host**: ONE host with `data-track-kind="captions"` holding every
  caption block; each block a `.clip` with stable id, `data-start`/`data-duration`,
  and per-word spans inside. Scene hosts and pill labels use
  `data-track-kind="graphics"`.
- **Demo visuals** are rebuilt HTML cards or real screenshots
  (`assets/` paths, no leading `/`); logos/icons are the real marks in tiles,
  never hand-drawn approximations.

## Background recipe (deterministic, seekable)

- Base: `#171614` full-bleed.
- Glow: `radial-gradient(ellipse 62% 44% at 50% 52%, rgba(214,164,124,.55), rgba(214,164,124,0) 70%)`
  over the base — tune so `measure look --grid` centre cells match measured
  luminance (peak ≈46, plateau ≈23 @480w scale). *(gradient stops est.;
  geometry/peak measured)*
- Dust: ~40 seeded dots @1080w (21 measured above threshold @480w + faint
  ones), 3–6 px @480w (7–14 px @1080w), opacity .25–.7, warm-white. Drift:
  GSAP sine tween `y ±3px` over 9–14 s per dot with per-dot phase from the
  seed — visible life must stay ≈1.5 px/s @480w. No `repeat:-1` on timed
  elements; use long finite tweens spanning the scene.

## Caption recipe (the signature pill)

Structure per block (2–3 words typical): inline spans in one centred line.
Active word wrapper: `position:relative`; its background is a `::before`
pill (`background:linear-gradient(#E89569,#C96A4E)`, `border-radius:28px`
@1080w, padding `10px 22px`, soft shadow `0 6px 24px rgba(206,117,90,.45)`)
tweened `scaleX:0→1` with `transform-origin:left center`, duration
**0.15–0.20 s, expo.out/power4.out** — matching the measured 4–6-frame growth.
Active word text `#181210` bold; inactive words `#EEF0EB`. All words
Inter 900, ≈86 px @1080w, `letter-spacing:-0.01em`.

Timeline per word switch (measured f132→141 pattern):
1. Outgoing block: `opacity→0` over **0.10 s** (3 frames), ease power2.in,
   then hard-kill at block end (`tl.set` visibility — never tween
   `display/visibility/autoAlpha` on a `.clip`; animate the inner wrapper).
2. New block starts at the word's start time (from transcribe); pill scales
   in over the new active word while the previous word (now inactive, cream)
   sits left of it. Text opacity ramp rides the same tween — fade the group
   OR the words, not both.
3. Within a block, when the next word starts, the pill's scaleX tween
   re-targets: previous word's pill collapses (scaleX→0, origin right) as
   the new pill grows — visually the pill "moves right" word to word.
   Implement as per-word pill layers, not one travelling pill.

Block breaking: reset (fade out/in) at sentence ends and at least every
3 words; never exceed 3 visible words. Fit text with
`fitTextFontSize` (maxWidth ≈900 portrait) so long words never overflow;
if a word needs emphasis scale, divide maxWidth by that scale.

## Scene recipes

- **Tool card:** numeral (outline text: `-webkit-text-stroke` ~2 px @480w
  in `#9A574D`, transparent fill), mono label, icon tile (pop:
  `scale .6→1, rotation -6→0`, 0.18 s, back.out(1.4)), serif name
  (blur 10px→0 + opacity, 0.22 s expo.out — blur via SVG filter on the
  wrapper for directional smear if it flies), descriptor fade at +0.5 s,
  demo card fade/rise, optional salmon pill label.
- **Serif fly-in phrase:** key word starts offset up-right (+120 px, −40 px
  @1080w est.), opacity 0, blur 14 px → lands in 0.35–0.45 s with
  directional motion blur peaking mid-flight; following line fades under it.
- **Flourish ellipse:** SVG ellipse path around the phrase, coral stroke
  3 px @1080w, `strokeDashoffset` tweened over the spoken phrase (≈0.4 s),
  slight hand-drawn overshoot (path not a perfect ellipse).
- **Stamp:** mono/outline text in `#9A574D`, border 2 px same colour,
  container rotated −6°, slam in scale 1.6→1 opacity 0→1 over 4 frames at
  the keyword.
- **Selection box:** absolute border box + 8 px square handles at corners/
  edges around the final serif word; box draws/fades in with the word.
- **Checklist:** rows appear per spoken item; green check circle pops
  (scale .5→1, 0.15 s) exactly on its item word.
- **X card:** dark placeholder card; two coral-red bars scaleX in
  (diagonal, ≠45° est. from frame) crossing the card on "No more…".
- **Bloom flash (act break):** full-frame radial warm-white layer,
  opacity 0→0.85 in 1 frame at the cut, decay `expo.out` to 0 over
  0.33 s (10 frames); background after settles ~10% darker (new scene).
- **End card:** static lockup, no tweens except a gentle logo settle;
  captions host ends before it (hard-kill last block at its end).

## Fonts

Bundled (resolve by name): **Inter** (captions/descriptors),
**JetBrains Mono** or **IBM Plex Mono** (kickers), **Playfair Display**
(serif substitute). Any other family needs `@font-face` to a file in
`assets/fonts/`. Serif fidelity: match by **ink box** — render the line,
measure its ink height/width (§QA), adjust font-size then letter-spacing
until within a few px of the targets in measured-parameters.md. Playfair
Display at the measured ink height is the sanctioned substitute; note it as
such in the project notes. Italic emphasis always uses the serif's true italic.

## QA checklist (run all, every build)

1. `hyperframes check --json` — zero errors; weigh warnings (static-scene
   warning only acceptable on a truly static end card with `data-no-timeline`).
2. `hyperframes measure look` on ≥3 windows: luma 26–32, saturation
   0.22–0.30, warmth 8–10 (their scale). Darken if brighter.
3. Caption ink height + pill cy/h vs spec (pill cy 0.844H, h 43 px @480w
   scale) via `measure frames --roi` on a switch frame + `snapshot`.
4. `hyperframes diff <reference-style-target> <render>` is for rebuilds;
   for new videos diff against your own storyboard snapshots at: each tool
   entrance (name settle frame), one caption switch triplet, the flash
   frame ±2, and the end card. Timings must land on the measured frames.
5. Audio: loudnorm −16 ±1 LUFS, TP ≤ −1 dBTP; pitch median 190–220 Hz
   (autocorrelation); transcript word count/rate 2.5–2.7 w/s.
6. No music/SFX in the mix: `hyperframes audio --read` should report
   voice lines only, 0 effects.
