# Suno v6 / v6.1 Prompt Formula & Production Guide (GMIV + 6-Layer Relational Brief)

**Edition:** CKNC Studio Standard (2026)  
**Target Engines:** Suno `v6.1`, `v6.1-wild`, `v6`, `v6-wild`, `v6-mini`, & Suno Studio 2.0

---

## 1. Why Suno v6 Changed the Rules

Legacy Suno versions rewarded comma-separated tag soup (`sad, acoustic, male vocal, 80bpm, reverb`). **Suno v6 uses a relational semantic audio-language parser.** Disconnected buzzwords collide and produce muddy, generic mixes or unpredictable genre switches.

To lock consistent, release-grade audio in v6, start with the **GMIV Anchor** to decide your core identity, then expand it into a cohesive **6-Layer Relational Brief** (`55–85 words` in the Style Box).

---

## 2. Step 1 — The GMIV Core Anchor

Before writing a prompt, define four non-negotiable pillars:

| Pillar | Question to Answer | Strong Example |
| :--- | :--- | :--- |
| **G — Genre** | Primary genre + specific sub-genre/era? | `Modern shimmering synth-pop, sleek dark-pop crossover` |
| **M — Mood & Pulse** | Exact BPM + groove feel + emotional anchor? | `Infectious 118 BPM four-on-the-floor punchy kick, bittersweet nocturnal drive` |
| **I — Instruments** | 2–4 concrete instruments + physical foley? | `Analog Juno-60 chords, sparkling arpeggiated bassline, muted funk guitar, gated snare` |
| **V — Vocals** | Register, timbre, mic proximity, delivery mechanics? | `Crystalline close-mic female mezzo-soprano soaring into stacked chorus harmonies` |

---

## 3. Step 2 — The 6-Layer Relational Brief Architecture

Combine your GMIV pillars into **one continuous narrative sentence or tightly linked clause sequence** across all six layers:

1. **Layer 1 — Identity & Sub-Genre:** Anchor the musical world immediately (`Modern progressive metalcore`, `Modern dark melodic trap`, `Modern shimmering synth-pop`).
2. **Layer 2 — Rhythm & Pulse:** State exact BPM (`64–174 BPM`), kick/808 behavior, and snare/hi-hat texture.
3. **Layer 3 — Lead Instruments & Foley:** Name specific hardware/acoustic models and real-world acoustic textures (`tape-saturated Juno-60 pads`, `down-tuned eight-string chugging riffs`, `subtle rain-on-window foley`).
4. **Layer 4 — Vocal Delivery & Kinesthetic Mechanics:** Describe *how* the voice hits the mic (`dry close-mic throat fry`, `breathy falsetto stacked in tight thirds`, `relentless rapid-fire staccato bursts`, `audible breath intakes`).
5. **Layer 5 — Production Space & Mix:** Specify room size, analog/digital sheen, and stereo width (`dry unproduced analog booth`, `cavernous cathedral plate reverb`, `wide stereo tape saturation`).
6. **Layer 6 — Dynamic Arc:** Tell Suno how energy moves (`restrained fingerpicked verses exploding into a crushing chorus drop, resolving into a whispered outro`).

### Golden Rules for the Style Box
- **Target Saturation:** `55–85 words` (roughly `380–650 characters`, safely under Suno's `1,000`-character limit; Suno silently drops text past `1,000` characters).
- **Zero Negations in Style Box:** Never write `"no drums"`, `"zero vocals"`, or `"without autotune"` in the positive Style Box—Suno often hears the noun (`drums`, `autotune`, `vocals`) and *adds* it. Describe positive instrumentation instead and put every negative constraint in the **Exclude Box**.
- **No Conflicting Tempo Cues:** Don't pair `68 BPM` with `"frantic speedcore beat"`—keep rhythm descriptors aligned with your BPM.
- **No Adjective Stuffing (`v6.1-wild` Rule):** Avoid stacked filler adjectives (*majestic, celestial, breathtaking, epic*). Use the **Bridge Tag Technique** for genre crossovers (`Bossa nova acoustic rhythm abruptly shifting into double-kick death metal breakdowns`).

---

## 4. Step 3 — Studio Slider Matrix (`v6.1` vs. `v6.1-wild` vs. `v6`)

| Slider / Toggle | `v6.1` (Pro) | `v6.1-wild` (Pro) | `v6` (Pro) | `v6-wild` (Pro) | `v6-mini` (Free) | Why It Matters |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Weirdness** | `0% – 25%` (`0%–10%` duets/rap) | `40% – 60%` | `0% – 15%` | `15% – 35%` | `0% – 20%` | Above `60%` in `-wild` introduces timing glitches |
| **Style Influence** | `70% – 85%` | `50% – 70%` | `65% – 75%` | `65% – 70%` | `65% – 75%` | >`90%` on `-wild` fights exploration and causes loops |
| **Audio Influence** | `65% – 75%` | `40% – 60%` | `70%` | `60% – 70%` | `65%` | Lower (`<50%`) for loose genre flips; higher to lock melodies |
| **Variety** | **`0% (Off)`** | **`0%` (strict) / `30–50%` (explore)** | **`0% (Off)`** | **`0% – 25%`** | **`0% (Off)`** | `Variety > 0%` silently rewrites your Style Box behind the scenes |
| **Personalize** | **`Off`** | **`Off`** | **`Off`** | **`Off`** | **`Off`** | Keeps generation faithful to your brief rather than account history |

### Quick `v6.1` vs. `v6.1-wild` vs. `v6-mini` Workflow
- **Use `v6.1`** for final releases, 3–8 minute tracks without late-song muffled dropoff, tight bracketed `[ ]` arrangement cues, multi-voice duets, MIDI conditioning, and low-bleed Suno Studio stem splits.
- **Use `v6.1-wild`** to break creative ruts, explore punk/experimental crossovers, and sketch unexpected grooves—then switch to **`v6.1`** (`Weirdness 10–20%`, `Style Influence 75–85%`) via Extend/Studio to lock the finished track.
- **Use `v6-mini` (Free)** for lightweight lo-fi, acoustic, ambient, or simple pop sketches, keeping the Style Box lean (**`10–25 words`**) so the smaller inference engine doesn't suffer instruction collapse.

---

## 5. Step 4 — Exclude Box & Vocal Formatting Rules

### Exclude Box Rules
Always populate **Exclude Styles** to strip unwanted sheen, stray instruments, or vocal artifacts:
- **For Hip-Hop / Trap / UK Grime:** `singing, falsetto, vocal screech, melodic pop chorus, auto-tune vibrato, generic radio gloss, backing choir, heavy metal guitars`
- **For Organic Folk / Country / Acoustic:** `synthesizer pop, EDM drops, heavy electric guitars, autotune glaze, club 808s, modern radio gloss, vocal screech`
- **For Clean Instrumentals:** `vocals, singing, spoken word, rap, choir, humming, adlibs, vocal chops`

### Vocal Delivery Formatting inside Lyrics
1. **Melodic Singing Sustains (Pop, R&B, Rock, Country):**
   - Stretch sustained notes using **repeated core vowels + tilde vibrato (`~`)**: `saaaave~`, `waaaave~`, `riiiise~`.
   - **NEVER use hyphen-stretching** (`sa-a-a-ve` or `h-o-l-d`). Suno re-triggers consonants on hyphens, causing severe digital stuttering.
2. **Rap, Hip-Hop, UK Grime & Spoken Word:**
   - **STRICT BAN ON TILDES (`~`) AND HYPHEN-STRETCHING.** Tildes trigger Suno's melodic vibrato parser and cause unnatural high-pitch spikes in rap verses.
   - Use `[breath]`, `[pause]`, and ellipses (`...`) to control phrasing and pocket.
3. **Pipe-Separated Header Tags & Optional Multi-Voice Stems:**
   - Format structural headers cleanly: `[Chorus | belted | soaring cry tone | driving full-band rhythm]`
   - For optional multi-voice duets, never use character names (`[Singer A]`); use sonic stem tags (`[Male Baritone]`, `[Female Alto]`, `[Both - Harmony]`).
   - Keep total lyrics **under `4,500` characters** (leaving headroom below Suno's `5,000`-character hard limit).
