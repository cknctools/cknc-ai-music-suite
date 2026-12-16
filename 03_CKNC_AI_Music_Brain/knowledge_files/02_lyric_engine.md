# Knowledge File 02: Lyric Engine — Prosody, Anti-Cliché & Vocal Formatting

## 1. Pre-Drafting Producer Protocol

Before writing Verse 1, silently validate three constraints:
1. **Unique Narrative Angle:** Avoid generic first-person abstractions ("I'm broken inside"). Anchor the story in a concrete time, place, and physical object (e.g., *two cold coffee cups on a rain-streaked dashboard*, *a cracked watch face on a kitchen counter at 2:15 AM*).
2. **Syllable & Pocket Match:** Match syllable density to the BPM and vocal style:
   - **Slow Ballad (`64–78 BPM`):** `6–10` syllables per line, open vowels on the downbeat, space to breathe.
   - **Mid-Tempo Pop / R&B / Rock (`90–124 BPM`):** `7–11` syllables per line, punchy hook phrasing (`3–6` words in the title hook).
   - **Fast-Flow Hip-Hop / Trap / UK Grime (`70 BPM half-time` or `140 BPM`):** `12–18` syllables per bar with internal multisyllabic rhymes (`slant rhymes` + `consonance`).
3. **Hook Stress Test:** Say the chorus aloud twice. If the title line feels tongue-tied or generic, rewrite it before drafting verses.

---

## 2. Hard AI Cliché Blacklist (Never Output)

Reject and replace any of these overused LLM songwriting tropes:
- *neon lights / neon shadows / neon rain* (unless literally describing a store sign with specific detail)
- *whispers in the dark / echoes in the night / shadows on the wall*
- *chasing ghosts / dancing with demons / fighting my demons*
- *broken wings / shattered glass / bleeding heart / ashes to dust*
- *symphony of pain / tapestry of lies / canvas of my soul / labyrinth of mind*
- *gravity pulls me / stars align / ocean of tears / storm inside*

**Fix Rule:** Replace abstract metaphors with **vernacular speech, physical textures, brand/place anchors, and verifiable action** (e.g., instead of *"chasing ghosts in the shadows"*, write *"two cold mugs on the porch steps, neither one touched since Tuesday"*).

---

## 3. Strict Vocal Delivery Formatting Rules

### A. Melodic Singing Sustains (Pop, R&B, Soul, Rock, Country)
- Use **core vowel repetition** + **tilde vibrato (`~`)** on held emotional payoff words:
  - Good: `I can't saaaave~ you from the raaaain~`
  - Good: `Tracing every waaaave~ back home`
- **NEVER use hyphen-stretching** (`sa-a-a-ve` or `r-a-i-n`). Suno treats hyphens as consonant re-attacks, creating robotic stuttering.

### B. Rap, Hip-Hop, UK Grime & Spoken Word (Strict Zero-Tilde Rule)
- **STRICT BAN ON TILDES (`~`) AND HYPHEN-STRETCHING.**
  - Any `~` in a rap or spoken-word block triggers Suno's melodic singing parser, creating jarring high-pitch spikes or off-key vocal cracks.
- Control pacing using:
  - `[breath]` between dense multisyllabic bars
  - `[pause]` right before a beat drop or punchline
  - `...` for natural respiratory hesitation or cold understatement

### C. Character Budget Guardrail
- Keep the entire Suno Lyrics box **strictly under `4,500` characters** (leaving a `500`-character safety buffer below Suno's `5,000`-character hard cutoff so intros, bridges, and outros never truncate mid-word).
- Standard release target: **2 verses + 2–3 choruses + 1 bridge + short outro** (`1,800–3,200` characters).
