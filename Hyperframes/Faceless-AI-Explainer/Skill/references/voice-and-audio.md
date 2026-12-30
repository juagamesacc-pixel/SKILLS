# Voice & audio — measured profile and production spec

## Measured (reference audio, 48 kHz stereo Opus → decoded)

| Parameter | Measured |
|---|---|
| Content | Voice only. No music (beats: 0, BPM null), no SFX bed (HF audio read: 0 effects; DSP scan found 4 micro-bursts ≥−30 dB outside word windows in 115 s — artifacts, not design) |
| Integrated loudness | **−16.09 LUFS** |
| True peak | **−0.68 dBTP** |
| Loudness range (LRA) | **1.8 LU** — extremely consistent, heavily compressed/limited |
| Gating threshold | −26.42 dBFS |
| Active RMS median (20 ms frames > −28 dB) | −18.6 dBFS |
| Silence floor (p5) | −59.7 dBFS — clean studio/TTS floor, no room tone swell |
| Speech activity | Word windows (Parakeet) cover 0.32–114.71 s almost continuously; only 2 inter-word gaps >0.25 s; HF read: 41 lines, 0 pauses |
| Median pitch | **202–205 Hz** (autocorrelation median 202.5; HF read median 205) |
| Pitch range p10–p90 | 167–271 Hz (expressive, rising/falling sentence ends noted by HF read) |
| Rate | 303 words / 114.7 s spoken = **2.6 words/s ≈158 wpm** gross |
| Rate by line type | Tool-name lines ≈1.0–1.1 w/s ("Tool 1, FFMPEG." 25.4–27.5 s) — deliberate slowdown for card builds; explanations 2.3–3.8 w/s |
| Voice identity (inferred) | Female-leaning TTS at ~205 Hz median. The video itself teaches Kokoro (mis-transcribed "Kakaro" at 51.2 s); a Kokoro `af_*` voice is the matching production route (est. — pitch certifies the class, not the exact voice ID) |

Sentence-end contours: HF read marks most explanatory lines "falling end",
questions/hooks "rising end" — classic TTS prosody, keep the punctuation
that produces it (commas = short breaths, periods = falls).

## Production spec for new videos (strict)

1. **Generate** with HyperFrames TTS (Kokoro local model):
   `hyperframes tts "<line>" --voice af_heart` (default female voice).
   Generate per-line files so tool-name lines can be slowed independently.
2. **Verify pitch:** autocorrelation median F0 of the mixed voiceover must
   land **190–220 Hz**. Try `af_nova`/`af_sky` if `af_heart` is out of band;
   re-voice, don't pitch-shift a wrong voice by >±10%.
3. **Verify rate:** 2.5–2.7 words/s overall; tool-name lines 0.9–1.2 w/s
   (insert a beat of silence after "Tool N," if your TTS rushes it).
4. **Loudness:** normalize to **−16 LUFS integrated, true peak ≤ −1.0 dBTP**
   (reference is −16.1/−0.68; ship with 0.3 dB headroom), LRA will land
   ~2 LU naturally on continuous TTS — do not add music to "fill" dynamics.
5. **Silence:** no room tone, no hiss bed. Gate is unnecessary for Kokoro
   output; just don't add anything under the voice.
6. **No music. No SFX.** Any whoosh/pop <20 dB under a transition is a
   deviation. If a platform variant needs a music bed, that's a different
   style — don't call it this skill.
7. **Word timings:** `hyperframes transcribe --engine parakeet` on the final
   mix gives the word starts that drive captions and card builds. Sanity
   check: 303-word reference transcribed clean at 2.6 w/s; if your
   transcript shows ♪/� tokens or repeated lines over silence, re-voice.

## Script cadence that produces this delivery

- Sentences of 4–9 words, one idea each; line breaks at every sentence.
- Tool introductions as isolated lines: "Tool 1, FFmpeg." then the demo line.
- Numbers/lists spoken as their own clauses ("Install FFmpeg, Node.js,
  HyperFrames, Three.js, and Whisper." = one breath, ticks appear per item).
- Hook line states the negative ("Claude not giving you pro-level edits.")
  then the reframe ("The problem isn't Claude, it's your setup.") — mirrored
  in the mono kicker + serif statement visuals.
