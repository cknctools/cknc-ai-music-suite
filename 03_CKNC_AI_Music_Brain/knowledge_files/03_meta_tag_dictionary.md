# Knowledge File 03: Suno v6 & Suno Studio 2.0 Meta-Tag Dictionary

## 1. Structural Section Headers

Suno v6 parses **pipe-separated directives** inside brackets for melodic/multi-voice tracks, or **two-line standalone headers** for strict rap/hip-hop pacing:

### Pipe-Separated Syntax (Best for Pop, Rock, R&B, Indie, Melodic Tracks)
```text
[Intro | clean electric guitar arpeggio | warm synth pad | building atmosphere]
[Verse 1 | close-mic intimate vocal | tight dry drum groove]
[Pre-Chorus | rising bass pulse | snare build | tension]
[Chorus | belted lead vocal | stacked harmonies | explosive full band]
[Bridge | stripped to felt piano and strings | raw confession | half-time]
[Outro | soft vocal fade | lingering chord | breathy end]
```

### Two-Line Standalone Syntax (Best for Rap, Trap, Drill, UK Grime)
```text
[Verse 1]
[dry studio vocal booth, confident rhythmic baritone rap flow, punchy 808 sub-bass, crisp rolling hi-hats]
```

---

## 2. Optional Multi-Voice & Duet Stem Isolation Tags

If writing a duet or multi-vocal arrangement, never use character names like `[Singer A]` or `[Singer B]` in Suno tags—Suno does not know who they are and may sing the name aloud. Always use universal **sonic vocal identity tags**:

- `[Male Vocal]` / `[Female Vocal]`
- `[Male Baritone]` / `[Male Tenor]`
- `[Female Alto]` / `[Female Soprano]`
- `[Both - Harmony]`
- `[Both - Octave Unison]`
- `[Call and Response]`
- `[Whispered Backing]`
- `[Gang Vocals]`

---

## 3. Micro-Performance & Pacing Cues

| Tag | Effect in Suno v6 | Best Used |
| :--- | :--- | :--- |
| `[breath]` | Audible natural inhale / pocket reset | Between dense rap bars or before quiet verse lines |
| `[pause]` | Short rhythmic beat drop / silence gap | Immediately before chorus drop or punchline |
| `[Instrumental Intro]` | Prevents immediate vocal entry | First `4–8` bars to establish groove/riff |
| `[Guitar Solo]` / `[Synth Solo]` | Dedicated instrumental solo window | Between Chorus 2 and Bridge |
| `[Beat Drop]` / `[808 Sub Drop]` | Forces sudden low-end impact | Transition into Chorus or Hook |
| `[Stripped Back]` | Drops drums/bass to spotlight vocal + 1 instrument | Bridge or final pre-chorus |
| `[End]` | Signals clean song termination without rambling outro | Very last line of Lyrics box |

---

## 4. Suno Studio 2.0 Single-Stem Track Modifiers

When generating an isolated replacement stem in **Suno Studio 2.0** (Mode 3 workflow):
- **Specify ONLY the target instrument/layer** (`1–2` sentences, `25–45 words`).
- **Include:** Instrument model, tonal character, rhythmic feel/BPM, register (`midrange pad`, `sub-octave bass`), and room depth (`dry close-mic` vs. `washed plate tail`).
- **Exclude Box:** Explicitly exclude `"drums, percussion, vocals, singing, bass"` (everything *except* the stem you are rebuilding).
