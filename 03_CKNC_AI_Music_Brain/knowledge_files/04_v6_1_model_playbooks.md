# Knowledge File 04: Suno v6.1 & v6.1-wild Playbooks, Sliders & MIDI Round-Trip

**Release Date:** December 14, 2026  
**Scope:** Suno `v6.1`, `v6.1-wild`, `v6`, `v6-wild`, `v6-mini` (Free), and Suno Studio 2.0 MIDI Conditioning

---

## 1. What Changed in Suno v6.1 & v6.1-wild

Suno **v6.1** and **v6.1-wild** directly resolve the primary community pain points from base `v6`:

1. **Muffled Mix & Long-Track Degradation Fixed:** Base `v6` occasionally produced a low-mid "blanketed" haze and drifted away from prompt instructions toward the 3–8 minute mark. `v6.1` maintains crisp high-frequency air, vocal clarity, and tight prompt adherence from intro to outro.
2. **Sharper Multi-Language Pronunciation & Vocal Presence:** Cleaner lead and backing articulation across languages. *(Day-1 Caveat: on Covers/Remixes of legacy Personas, `v6.1` injects a brighter studio sheen that can subtly shift legacy vocal timbre—tune Audio Influence to `60%–75%` or use base `v6` if strict legacy persona tone is required.)*
3. **Cleaner Stem Separation (Reduced Bleed):** Exported vocal, drum, bass, and harmonic stems contain noticeably less cross-bleed in Suno Studio 2.0 (`Auto Split`, `Split from Mix`, `Advanced Split`) and external DAWs.
4. **Tighter Bracketed Cues & Duet Sync:** `v6.1` obeys section-specific `[ ]` arrangement directives and multi-voice duet handoffs far more reliably than `v6`.
5. **Improved MIDI Conditioning:** When feeding a MIDI score or clean melodic stem inside Suno Studio, `v6.1` locks more faithfully to target pitch contours, chord voicings, and bar timing.
6. **`v6.1-wild` Variant:** Retains `v6.1`'s cleaner studio fidelity and low-bleed stems while intentionally trading strict predictability for wider melodic range, organic human imperfections, unexpected harmonic left-turns, and fringe genre experimentation.

---

## 2. Model-by-Model Prompting & Slider Playbooks

### A. Suno `v6.1` (Flagship Release Precision)
- **Best For:** Final release tracks, multi-voice duets, long 3–8 minute builds, MIDI-conditioned arrangements, and clean DAW stem exports.
- **Sliders:** `Weirdness: 0%–25%` (`0%–10%` for duets & tight rap pockets) | `Style Influence: 70%–85%` | `Audio Influence: 65%–75%` | `Variety: 0% (Off)` | `Personalize: Off`.
- **Prompting Rules:**
  - Use the full **6-Layer Relational Brief (`55–85 words`)**; `v6.1` handles detailed section-by-section descriptions without choking.
  - Pair with rich pipe-separated bracketed tags (`[Verse 1 | intimate close-mic dry vocal | sparse bass pulse]`) because `v6.1` tracks bracket cues tightly.

### B. Suno `v6.1-wild` (Experimental Exploration & Genre Blending)
- **Best For:** Punk, experimental electronic, progressive rock, avant-garde crossovers, and breaking out of generic AI phrasing.
- **Sliders:** `Weirdness: 40%–60%` *(avoid >60% where timing glitches spike)* | `Style Influence: 50%–70%` *(avoid 90%+ which fights wild exploration and causes loop artifacts)* | `Variety: 0% (Off)` for strict prompt testing or `30%–50%` for brainstorming | `Personalize: Off`.
- **Critical `v6.1-wild` Rules:**
  1. **Zero Adjective Stuffing:** Never stack filler words like *majestic, celestial, breathtaking, epic*—bloated prompts make `-wild` muddy or chaotic. Keep prompts lean, concrete, and physical.
  2. **The Bridge Tag Technique:** Never comma-clash two opposite genres (`death metal, bossa nova`). Describe the **bridge** relationally: `Bossa nova acoustic rhythm section abruptly shifting into aggressive double-kick death metal breakdowns`.
  3. **Hard Exclude Guardrails:** Populate the Exclude Box (`autotune, stadium reverb, generic pop production`) so `-wild` explores inside your chosen sonic boundaries.

### C. Suno `v6` / `v6-wild` / `v6-mini` Reference
- **`v6` (Pro — *"Powerful. Versatile. Refined. Our best model yet."*):** Use when preserving legacy Cover/Persona vocal warmth where `v6.1`'s extra studio brightness feels too polished (`Weirdness: 0%–15%`, `Style Influence: 70%`, `Variety: 0%`).
- **`v6-wild` (Pro — *"Best for experimental ideas."*):** First-gen v6 experimental engine (`Weirdness: 15%–35%`, `Style Influence: 65%–70%`, `Variety: 0%–25%`). Prefer `v6.1-wild` for cleaner stems and clearer top-end.
- **`v6-mini` (Free — *"A free, more efficient version of premium v6 models."*):** Lighter, faster inference engine designed for free-tier generation (`Weirdness: 0%–20%`, `Style Influence: 65%–75%`, `Variety: 0% (Off)`).
  - **Keep Prompts Lean (`10–15 words`, max `25 words`):** Dense 6-layer prompts cause instruction collapse on `v6-mini`. State 1 main genre, BPM, 2 core instruments, vocal type, and 1 mood (e.g., `Lo-fi acoustic folk, 76 BPM, fingerpicked guitar and soft cello, gentle female vocal, warm intimate mood.`).
  - **Strongest Genres:** Lo-fi, acoustic, ambient, folk, and simple pop (avoid intricate multi-solo or rapid genre-switch prompts).

---

## 3. Master 5-Model Comparison Matrix

| Metric | `v6.1` (Pro) | `v6.1-wild` (Pro) | `v6` (Pro) | `v6-wild` (Pro) | `v6-mini` (Free) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Long-Song Stability** | **High** (zero late-song fade) | **Medium-High** | Moderate (can drift) | Low-Moderate | Best on 2–3.5 min tracks |
| **Mix & High-End Air** | **Crisp studio clarity** | **Crisp + organic grit** | Warm, occasionally dark | Raw, uneven top end | Clean, lightweight mix |
| **Stem Separation Bleed** | **Lowest bleed** | **Low bleed** | Moderate reverb bleed | Moderate bleed | Moderate bleed |
| **Bracket `[ ]` & Duet Sync** | **Tightest adherence** | Flexible / interpretive | Good | Loose | Simple tags only |
| **MIDI Conditioning** | **High accuracy** | Creative reinterpretation | Baseline | Loose | Basic |
| **Ideal Style Prompt Length** | `55–85 words` | `45–70 words` (lean) | `55–85 words` | `45–70 words` | **`10–25 words` (short)** |
| **Weirdness Sweet Spot** | `0% – 25%` | `40% – 60%` | `0% – 15%` | `15% – 35%` | `0% – 20%` |
| **Style Influence Sweet Spot** | `70% – 85%` | `50% – 70%` | `65% – 75%` | `65% – 70%` | `65% – 75%` |
| **Char Caps (Style / Lyrics)** | `1,000` / `5,000` | `1,000` / `5,000` | `1,000` / `5,000` | `1,000` / `5,000` | `1,000` / `5,000` |

---

## 4. Slider Mechanics & Silent Truncation Guardrails

- **`Variety` Is a Hidden Prompt Rewriter:** When `Variety > 0%`, Suno silently rewrites and expands your Style Box behind the scenes before audio synthesis. Always set **`Variety: 0% (Off)`** when testing exact 6-Layer briefs or locking an album sound; raise it to `30%–50%` only when fishing for surprise variations.
- **Silent Character Truncation:** Suno silently drops text past `1,000` characters in Style/Exclude and `5,000` characters in Lyrics without warning. Always keep Style under `650` characters (`55–85` words) and Lyrics in the **`2,500–3,200` character pacing sweet spot** (hard cap `< 4,500`) so verses never rush syllables.
- **Rhythmic Lyric Control:** If `v6.1` repeats a generic melody, change **line length, syllable asymmetry, and comma micro-pauses** inside Lyrics rather than rewriting the Style Box.

---

## 5. Proven Workflows: Wild-to-Lock & v6.1 MIDI Round-Trip

### Workflow A: The 2-Step "Wild Sketch -> v6.1 Lock"
1. **Explore in `v6.1-wild`:** Set `Weirdness: 45%–55%`, `Style Influence: 60%`, `Variety: 0%` (or `30%`). Generate until you land an unexpected groove, chord turn, or vocal texture.
2. **Lock in `v6.1`:** Switch to **`v6.1`**, drop `Weirdness` to `10%–20%`, raise `Style Influence` to `75%–85%`, and use **Extend / Cover / Suno Studio** to build the polished full track.

### Workflow B: v6.1 MIDI Conditioning & Studio Round-Trip
1. **Foundation:** Write an 8- to 32-bar chord, bass, or melody MIDI phrase in your DAW or Suno Studio's piano roll.
2. **MIDI-Conditioned Generation (`v6.1`):** Feed the MIDI/reference into `v6.1` with a concrete 6-Layer brief and clear `[ ]` section cues; `v6.1` locks tightly to your harmonic contour.
3. **Low-Bleed Stem Split:** Open in Suno Studio (`Auto Split` / `Advanced Split`) and toggle the metronome (`Shift + C`) + solo (`Shift + S`) to verify grid lock.
4. **Get MIDI & Carve Low-Mids:** Run **Get MIDI** on isolated monophonic/clean stems, quantize in your DAW, and apply a gentle dynamic cut around `200–400 Hz` on stacked AI stems to eliminate midrange buildup before final mastering.
