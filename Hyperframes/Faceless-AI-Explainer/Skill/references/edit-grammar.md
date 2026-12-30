# Edit grammar — beat sheet and scene patterns

Timestamped structure of the reference (115.32 s). Reuse the *shape* for new
topics: same act order, same card anatomy, timings re-derived from the new
script's word timings (tool line = card build trigger).

## Beat sheet

| Time | Voice line | Visual | Pattern |
|---|---|---|---|
| 0.1–4.0 | "Claude not giving you pro-level edits. No real motion graphics." | Logo asterisk shrinks up; mono `CLAUDE NOT GIVING YOU`; serif italic coral "pro-level" flies in blurred, "edits?" fades under it; coral ellipse strokes around phrase | Hook kinetic type |
| 4.6–6.7 | "The problem isn't Claude, it's your setup." | Serif statement "It's your setup." (setup emphasised) | Statement reframe |
| 7.5–9.6 | "Most people just type, make me a video." | Mono `MOST PEOPLE JUST TYPE`; prompt-typing motif | Mock user behaviour |
| 10.1–13.2 | "So Claude takes the easy road. A few photos and a zoom." | Blurred serif "the easy road" fly-in; (photos/zoom named as the *bad* way) | Anti-pattern callout |
| 14.0–16.9 | "Before you ask for high-end editing, give Claude the right tools." | Mono `BEFORE HIGH-END EDITING` alone over glow + captions | Breath beat (empty frame) |
| 17.8–24.9 | "You'll need Claude Pro. Open the desktop app, go to Code tab, pick Opus 5.5." | Real Claude app window in dark card, cursor on Code; salmon pill label `✳ Claude Pro` above card | Demo card + pill label |
| 24.9–30.3 | "Tool 1, FFmpeg. It cuts, joins, and exports…" | Tool card 01 (below) + demo visual | Tool card |
| 30.9–34.2 | "Tool 2, Node.js. The engine…" | Tool card 02 + JS logo constellation visual | Tool card |
| 34.6–39.8 | "Tool 3, HyperFrames. Text, animation… as code." | Tool card 03 + code editor card (`index.html`, `tl.from…`) | Tool card |
| 40.2–44.1 | "Tool 4, Three.js. Real 3D with a camera that moves." | Tool card 04 + camera-move visual | Tool card |
| 44.6–51.2 | "Tool 5, Whisper. It hears every word and times it, so captions… stay in sync" | Tool card 05 + coral waveform card + word-timing chips (`0.42s hears`…) + pill `captions ↔ voice · in sync` | Tool card + proof visual |
| 51.2–56.3 | "For the voiceover, use Kokoro. It's free…" | Mono `FOR THE VOICEOVER` + voice card | Tool card variant |
| 57.1–63.0 | "Bonus tool, yt-dlp. Claude can pull any reference video and study it, frame by frame." | Pill `★ BONUS TOOL`; serif "yt-dlp"; terminal card with command + green progress 43% | Bonus card |
| 63.8–76.5 | "Set up super simple. Open a chat… Install FFmpeg, Node.js, HyperFrames, Three.js, Whisper. Then check every version…" | Real Claude Code session card: prompt, bash rows ticking green (`winget install ffmpeg ✓`…), serif italic "Done." flies in | Setup montage (real UI) |
| **76.57** | "Done." ends | **Bloom-flash cut** (only hard cut) | Act break |
| 77.2–80.6 | "But tools alone aren't enough. Claude needs to see what you mean." | Row of dim tool icons; serif "tools alone" + rotated red outline stamp `NOT ENOUGH`; line-eye icon; "see what you *mean*." coral italic | Stamp + eye reframe |
| 80.6–87.4 | "So give it a reference video and say, 'Analyze this frame by frame.' The fonts, the colors, how the camera moves." | Demo/reference framing | Instruction beat |
| 88.1–90.1 | "Then say, turn this style into a skill." | Mono `TURN THIS STYLE INTO A` + serif "skill." inside editor selection box (handles + border) | Selection-box motif |
| 90.8–94.8 | "A skill is one file with all the rules and Claude follows it every time." | Skill-file visual | Payoff statement |
| 95.5–105.5 | "Three quick tips. Test 10 seconds first… Fix one thing at a time… side by side…" | Mono `QUICK TIPS`; checklist cards ticking one by one (`TIP 1`, `TIP 2` with rows Logo timing ✓ / Font size / Colour grade) | Tips checklist |
| 105.5–110.7 | "From now on every video, same tools, same skill. No more photo zooms." | Mono `FROM NOW ON, EVERY VIDEO`; pill chips `same tools` / `same skill`; big **X** over a placeholder card | Anti-pattern crossed out |
| 111.1–115.3 | "What should Claude make next? Tell me in the comments." | End card: logo, serif "What should Claude make *next*?", fake comment bar, salmon pill `tell me in the comments`, credit `✳ Claude Pro · Opus 5.5` | CTA outro (no captions) |

## Tool-card anatomy (build order per card)

1. **Numeral** — outline-only `01`, thin muted salmon-red stroke, centred top.
2. **Mono label** — `TOOL ONE` / `TOOL TWO` … under the numeral (changes with card).
3. **Icon tile** — dark rounded square with the real brand glyph; pop-in:
   scale ~0.6→1.0 with slight rotation settle over ≈5–6 frames @30 fps.
4. **Serif name** — tool name cream serif; blur-in from ~10 px blur + deblur
   over ≈6–8 frames, tiny rise.
5. **Descriptor** — one short sans line under the name ("cuts · joins ·
   exports", "hears every word — and times it"); fades in ≈0.5 s after name.
6. **Demo visual** — real screenshot/UI rebuild in a dark rounded card below
   (terminal, waveform, app window, code). Never stock imagery.
7. Optional **pill label** above the card (salmon, black text): `✳ Claude Pro`,
   `★ BONUS TOOL`, `captions ↔ voice · in sync`.
8. Voice delivers "Tool N, Name." *slowly* (≈1.0 words/s vs 2.6 elsewhere) —
   the card builds during that line; descriptor lands as the explanation starts.

## Reusable interstitial patterns

- **Statement:** mono kicker changes; serif statement centred, ONE word coral
  italic; words arrive blur-in one at a time (fly-in with motion blur for the
  key phrase, then hand-drawn coral ellipse stroke around it, ≈0.4 s).
- **Stamp:** serif phrase + rotated (−6°, est.) thin-outline red stamp text
  (`NOT ENOUGH`, `#9A574D`), stamp-in scale slam ≈4 frames (est.).
- **Eye/see:** minimal line icon (eye outline + coral iris disc) under the
  stamp; statement below with coral italic keyword.
- **Selection box:** serif word wrapped by a thin periwinkle/white
  bounding-box border with 4 square handles (editor metaphor) around the
  final word ("skill.").
- **Checklist:** dark rows with green check circles appearing one by one,
  synced to spoken list items; mono `TIP N` label; serif tip sentence with
  coral italic on the keyword ("Fix *one* thing at a time.").
- **X-card:** placeholder image card with a big coral-red X (two diagonal
  bars) scaling in — used to reject the old way ("No more photo zooms.").
- **End card:** antiseptic and static: logo top, serif question (last word
  coral italic), fake comment input pill, salmon CTA pill, micro credit line.
  No captions on the end card.

## Transition catalogue (only these)

- Blur-in/deblur for serif words; fly-in with directional motion blur for
  the single key phrase per beat.
- Icon pop (scale + settle), descriptor fade, pill-label fade/scale-in.
- Checklist ticks appearing row-by-row on the spoken items.
- Hand-drawn ellipse stroke around a phrase (SVG stroke, coral).
- Bloom flash at act breaks only: warm radial layer, luminance +115% for
  1 frame, exponential decay ≈10 frames (measured §measured-parameters).
- Everything else: hard switches synced to word starts (captions, mono lines).

Never: whip pans, camera zooms on photos, stock b-roll cuts, shake, glitch
RGB splits, or wipe transitions. The frame is a locked-off graphic stage;
motion lives inside the cards and the type.
