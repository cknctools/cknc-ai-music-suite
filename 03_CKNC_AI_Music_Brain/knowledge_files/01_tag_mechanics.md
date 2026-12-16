# Knowledge File 01: Suno v6 / v6.1 Tag Mechanics, Relational Briefs & Exclude Rules

## 1. How Suno v6 & v6.1 Parse Prompts

Suno v6 and v6.1 use a **relational semantic audio-language parser**. Instead of weighing isolated buzzwords equally, they read syntactic relationships between tempo, instrumentation, room acoustics, vocal mechanics, and dynamic transitions.

- **Legacy Tag Soup (Weak in v6 / v6.1):** `synth pop, 118 bpm, synths, female voice, dance, bright, clean`
- **v6.1 Relational Brief (Strong):** `Modern shimmering synth-pop anthem, infectious 118 BPM four-on-the-floor punchy kick and crisp gated snare, lush analog Juno-60 chords paired with sparkling arpeggiated synth bass and muted funk guitar, crystalline female mezzo-soprano delivering intimate close-mic verses that soar into stacked chorus harmonies with silky vibrato, wide polished stereo mix, restrained pulsing verse exploding into a euphoric dancefloor chorus.`

---

## 2. The 6-Layer Stacking Order

Always order the **Style Box** in this exact sequence (`55–85 words`, ~`380–650 characters`, hard cap `1,000 characters`—Suno truncates past `1,000` silently):

1. **Identity & Sub-Genre** *(Anchor first — sets 60% of sonic bias)*
2. **Rhythm, BPM & Drum Pocket** *(Explicit BPM + kick/snare/hat feel)*
3. **Lead Instruments & Physical Foley** *(Specific instruments + organic texture)*
4. **Vocal Delivery & Kinesthetic Mechanics** *(Register, mic proximity, breath, rasp/belted/staccato rapid-fire)*
5. **Production Space & Mix** *(Dry booth vs. live room vs. cathedral; tape warmth vs. clinical digital clarity)*
6. **Dynamic Arc** *(How verse energy transforms into chorus/bridge/outro)*

---

## 3. Contamination, Poison Words & `v6.1-wild` Rules

Never include words that contradict your brief, bloat the prompt, or trigger Suno's generic "pop gloss" defaults:

| Avoid in Positive Style Box | Why It Contaminates | Use Instead / Put in Exclude Box |
| :--- | :--- | :--- |
| `"no drums"`, `"without vocals"`, `"no autotune"` | Positive parser hears `drums` / `vocals` / `autotune` and injects them | Exclude Box: `drums, percussion` / `vocals, singing` / `autotune` |
| `"fast frantic drums"` + `"70 BPM slow ballad"` | Conflicting tempo tokens cause half-time/double-time glitches | Keep drum feel aligned with BPM, or use `"double-time rapid-fire rap flow"` over `"72 BPM half-time trap beat"` |
| `"majestic, celestial, breathtaking, epic"` (Adjective Bloat) | Especially in `v6.1-wild`, stacked filler adjectives muddy the mix | Use concrete physical hardware, room size, and playing mechanics |
| `"death metal, bossa nova"` (Comma Genre Clash) | Causes `v6.1-wild` to sound like two unrelated songs colliding | **Bridge Tag Technique:** `Bossa nova acoustic rhythm abruptly shifting into double-kick death metal breakdowns` |
| `"emotional"` (standalone) | Triggers cheesy ballad vibrato & soaring pop strings | Specify physical mechanics: `cracked whisper`, `throat grit`, `belted chest voice` |

---

## 4. Exclude Box Blueprints by Genre Family

### Hip-Hop / Trap / UK Grime
`singing, falsetto, vocal screech, vocal spike, screaming, melodic pop chorus, generic radio gloss, auto-tune vibrato, emotional ballad, country twang, heavy metal guitars`

### Pop / Synth-Pop / R&B
`screaming metal, harsh muddiness, lo-fi crackle, country banjo, abrasive noise, deathcore growls`

### Rock / Metalcore / Punk
`EDM drops, trap hi-hats, robotic autotune, smooth lounge jazz, generic pop synths, banjo`

### Acoustic / Indie Folk / Country
`synthesizer pop, EDM drops, heavy electric guitars, autotune glaze, club 808s, vocal screech, robotic vocoder`

### Pure Instrumentals (Lo-Fi, EDM, Ambient, Film Score)
`vocals, singing, spoken word, rap, humming, choir, vocal chops, adlibs, lyrics`

---

## 5. Suno v6.1 / v6.1-wild / v6 / v6-mini Slider & Toggle Matrix

| Setting | `v6.1` (Pro) | `v6.1-wild` (Pro) | `v6` (Pro) | `v6-wild` (Pro) | `v6-mini` (Free) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Weirdness** | `0% – 25%` | `40% – 60%` | `0% – 15%` | `15% – 35%` | `0% – 20%` | Keep `0%–10%` for duets/rap; >`60%` in `-wild` risks timing drift |
| **Style Influence** | `70% – 85%` | `50% – 70%` | `65% – 75%` | `65% – 70%` | `65% – 75%` | >`90%` on `-wild` fights exploration and causes loop glitches |
| **Audio Influence** | `65% – 75%` | `40% – 60%` | `70%` | `60% – 70%` | `65%` | Lower (`<50%`) for loose genre-flip covers; higher to lock melodies |
| **Variety** | **`0% (Off)`** | **`0%` (strict) / `30–50%` (explore)** | **`0% (Off)`** | **`0% – 25%`** | **`0% (Off)`** | `Variety > 0%` silently rewrites your Style Box behind the scenes |
| **Personalize** | **`Off`** | **`Off`** | **`Off`** | **`Off`** | **`Off`** | Prevents account-history bias; keep `v6-mini` Style Box lean (`10–25 words`) |
