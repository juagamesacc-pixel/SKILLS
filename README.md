# SKILLS

Reusable agent skills, organized by framework and video category.

## Structure

```
SKILLS/
└── Hyperframes/
    └── Faceless-AI-Explainer/
        └── Skill/
            ├── SKILL.md                          # usmanwithai-pro-edits
            └── references/
                ├── measured-parameters.md        # palette, zones, type, captions (measured)
                ├── edit-grammar.md               # beat sheet + scene patterns
                ├── voice-and-audio.md            # voice profile + TTS/loudness spec
                └── hyperframes-build.md          # composition blueprint + QA
```

## Skills

### Hyperframes / Faceless-AI-Explainer / Skill — `usmanwithai-pro-edits`

Vertical faceless AI-tool explainer style reverse-engineered frame-by-frame
from the reference *"UsmanWithAi – Claude Not Giving Pro-Level Edits？ Give
It These 5 Tools"* (480×854, 30 fps, 115.32 s, 3459 frames): dark warm
backdrop with centre glow and dust, cream serif headlines with coral italic
accents, outline tool-number cards with real UI demo cards, mono kickers,
word-by-word karaoke captions with a salmon pill on the spoken word, and a
clean −16 LUFS TTS voice with no music or SFX.

All parameters (palette hex, layout zones, ink heights, caption timing and
pill animation, pacing, pitch/loudness) were measured on the reference with
HyperFrames `measure` (probe/cuts/events/look/audio/beats), PySceneDetect,
OpenCV pill segmentation, RapidOCR, and Parakeet/Whisper word timings.

**Install:** copy the `Skill/` folder contents into your agent's skills
directory as `usmanwithai-pro-edits/` (e.g. `.agents/skills/usmanwithai-pro-edits/`
in this workspace), then invoke it for any faceless vertical explainer in
this style.

**Push status:** published at https://github.com/juagamesacc-pixel/SKILLS (public).
