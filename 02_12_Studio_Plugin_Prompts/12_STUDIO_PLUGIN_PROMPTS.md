# 12 Custom Plugin Prompts for Suno Studio 2.0

**Edition:** CKNC Studio DSP Blueprints (2026)  
**Target Feature:** Suno Studio 2.0 Text-Prompted Custom Audio Plugins (`v6.1` Low-Bleed Stem Ready)  
**Categories:** Mix Utilities (`1–4`), Time & Modulation FX (`5–8`), Experimental & Sound Design FX (`9–12`)

> **Suno v6.1 Stem Pairing Tip:** `v6.1` and `v6.1-wild` export cleaner stems with significantly less cross-bleed in Suno Studio (`Auto Split` / `Advanced Split`). Run **#4 Tonal De-Harsh & Mud Sculptor** across stacked stems to carve `200–400 Hz` low-mid buildup before applying **#1 Vocal Air** or **#3 Analog Console Tape Glue**.

---

## How to Write Effective Suno Studio 2.0 Plugin Prompts

When prompting Suno Studio's custom plugin generator, describe four elements clearly in 2–4 concise sentences:
1. **DSP Architecture:** What kind of processor it is (optical compressor, Mid/Side EQ, BBD chorus, granular slicer, EMT plate).
2. **Sonic Character:** Warm analog saturation, surgical digital transparency, gritty lo-fi tape, or metallic shimmer.
3. **Explicit Parameter Controls:** Name the knobs you want exposed (e.g., *Width, Air Shelf, Drive, Mix, Attack/Release*).
4. **Safety Guardrails:** Mention phase coherence, mono-compatible low end, or clean headroom so the plugin doesn't smear your mix.

---

## Category 1: Mix Utilities (1–4)

### 1. Vocal Air & Stereo Widener
- **Suno Studio Plugin Prompt:**
  > Create a mastering-grade Mid/Side vocal air exciter and stereo widener. Apply a silky 10 kHz harmonic air shelf and subtle upper-mid presence lift strictly to the vocal center while gently widening frequencies above 1.2 kHz using phase-coherent Haas micro-delay. Keep everything below 300 Hz strictly mono and add a soft de-esser ceiling at 6.5 kHz to prevent sibilance harshness. Include knobs for Air Boost, Presence, Stereo Width, De-Ess, and Output Trim.
- **Target Stems:** Lead Vocals, Backing Harmonies, Acoustic Guitar Doubles
- **Sweet-Spot Settings:** `Air Boost: 35% | Presence: 20% | Stereo Width: 40% | De-Ess: 50%`
- **Creative Tweak:** Push `Stereo Width` to `75%` on stacked chorus backing vocals while keeping the lead vocal at `15%` for instant depth contrast.

### 2. Punch Bus & Drum Transient Smasher
- **Suno Studio Plugin Prompt:**
  > Build an aggressive parallel drum bus compressor and transient shaper inspired by classic British FET limiting. Add a fast-attack snap enhancer to bring out kick beater and snare crack, followed by a warm parallel saturation compressor with a 100 Hz sidechain high-pass filter so sub-bass stays tight and un-squashed. Include knobs for Transient Punch, Crush Ratio, Analog Drive, Sidechain HPF, and Parallel Blend.
- **Target Stems:** Full Drum Bus, Kick & Snare Sub-Mix, Acoustic Stomp Percussion
- **Sweet-Spot Settings:** `Transient Punch: 45% | Crush Ratio: 4:1 | Analog Drive: 25% | Parallel Blend: 35%`
- **Creative Tweak:** Crank `Crush Ratio` to `10:1` and `Parallel Blend` to `60%` during heavy rock or metalcore breakdowns.

### 3. Analog Console & 2-Inch Tape Glue
- **Suno Studio Plugin Prompt:**
  > Design a warm vintage 2-inch analog tape machine and British console channel saturator for gluing Suno stems together. Model gentle odd-order transformer harmonics, subtle low-end head-bump resonance around 65 Hz, and natural smooth high-frequency roll-off above 16 kHz to tame brittle AI digital sheen. Include knobs for Tape Drive, Bias Warmth, Console Crosstalk, Head Bump, and Dry/Wet Mix.
- **Target Stems:** Master Bus, Full-Mix Warmth Pass, Acoustic & Live Band Stems
- **Sweet-Spot Settings:** `Tape Drive: 30% | Bias Warmth: 45% | Head Bump: 20% | Dry/Wet Mix: 80%`
- **Creative Tweak:** Use on harsh AI-generated synths at `55%` `Tape Drive` to immediately round off brittle upper harmonics.

### 4. Tonal De-Harsh & Mud Sculptor
- **Suno Studio Plugin Prompt:**
  > Create a surgical dynamic resonance suppressor and tonal balance EQ tuned for AI-generated audio stems. Dynamically tame boxy low-mid buildup between 220 Hz and 420 Hz and smooth piercing digital resonances between 2.8 kHz and 5.5 kHz only when they spike, leaving clean transients untouched. Include knobs for Mud Cut, Harshness Tame, Focus Tilt, Speed, and Dry/Wet Mix.
- **Target Stems:** Suno Vocals, Distorted Guitars, Full Mix Bus
- **Sweet-Spot Settings:** `Mud Cut: 35% | Harshness Tame: 45% | Focus Tilt: 0% | Dry/Wet Mix: 100%`
- **Creative Tweak:** Pair right before *Vocal Air & Stereo Widener* so only clean, de-harshed frequencies get lifted.

---

## Category 2: Time & Modulation FX (5–8)

### 5. Lush Vocal Doubler & Micro-Pitch Chorus
- **Suno Studio Plugin Prompt:**
  > Build a lush studio micro-pitch vocal doubler and analog BBD chorus designed to thicken thin center vocals without washing out lyric clarity. Detune left and right voices subtly by +/- 9 cents with slight randomized timing drift (12 to 24 ms) and a 250 Hz high-pass filter on the wet signal so low frequencies never phase. Include knobs for Detune Cents, Stereo Spread, Drift Rate, Tone Warmth, and Wet Mix.
- **Target Stems:** Pop/Synth-Pop Choruses, Alt-R&B Hooks, Backing Stacks
- **Sweet-Spot Settings:** `Detune Cents: 9 | Stereo Spread: 75% | Drift Rate: 25% | Wet Mix: 28%`
- **Creative Tweak:** Automate `Wet Mix` from `0%` in verses up to `45%` on the chorus downbeat for effortless hook lift.

### 6. Rhythmic Trance Gate & Sidechain Pump
- **Suno Studio Plugin Prompt:**
  > Create a tempo-synced 16-step rhythmic trance gate and ducking sidechain pump processor. Slice sustained synth pads or vocal chords into crisp rhythmic pulses synced to 1/8th or 1/16th notes with smooth click-free attack/release envelopes and optional alternating stereo pan bounces. Include knobs for Pattern Rate, Gate Depth, Envelope Smoothness, Stereo Bounce, and Wet Mix.
- **Target Stems:** Synth Pads, Choir Swells, Held Vocal Stems, EDM Builds
- **Sweet-Spot Settings:** `Pattern Rate: 1/16 | Gate Depth: 70% | Smoothness: 30% | Wet Mix: 65%`
- **Creative Tweak:** Place on a long held guitar chord or string pad in a trap/DnB bridge to turn static texture into kinetic rhythm.

### 7. Vintage EMT Plate & Slapback Chamber
- **Suno Studio Plugin Prompt:**
  > Design a classic 1960s steel plate reverb combined with an optional pre-reverb analog tape slapback delay. Produce dense, smooth, metallic-yet-warm decay tails with an adjustable pre-delay gap so dry vocals sit forward in the mix, plus a built-in 180 Hz to 7 kHz bandpass filter inside the reverb tank. Include knobs for Decay Time, Pre-Delay, Slapback Amount, Tank Damping, and Wet Mix.
- **Target Stems:** Indie Rock Vocals, Snare Drums, Clean Electric Guitar, Soul Ballads
- **Sweet-Spot Settings:** `Decay Time: 1.8s | Pre-Delay: 35ms | Slapback Amount: 20% | Wet Mix: 22%`
- **Creative Tweak:** Turn `Decay Time` down to `0.6s` and boost `Slapback Amount` to `50%` for classic 1950s rockabilly and surf vocal slap.

### 8. Dub Tape Echo & Ping-Pong Throw
- **Suno Studio Plugin Prompt:**
  > Create a gritty Space Echo-inspired multi-head analog tape delay with tempo-synced ping-pong stereo throws and spring-colored feedback saturation. Roll off highs and lows on each repeating echo so delays sink naturally behind the vocal, and add subtle tape flutter modulation on long feedback tails. Include knobs for Delay Sync, Feedback, Stereo Ping-Pong, Tape Dirt, and Wet Mix.
- **Target Stems:** Reggae/Dub Skanks, Grime Adlibs, Rap End-of-Line Throws, Synth Leads
- **Sweet-Spot Settings:** `Delay Sync: 1/4 Dotted | Feedback: 40% | Ping-Pong: 80% | Tape Dirt: 45% | Wet Mix: 25%`
- **Creative Tweak:** Automate `Wet Mix` only onto the last word of a rap bar to create clean producer delay throws without muddying verses.

---

## Category 3: Experimental & Sound Design FX (9–12)

### 9. Lo-Fi Cassette & Vinyl Warper
- **Suno Studio Plugin Prompt:**
  > Build an authentic worn cassette deck and dusty vinyl character processor. Combine subtle pitch wow-and-flutter instability, gentle 12-bit sample-rate crunch, warm midrange tape compression, and adjustable organic vinyl crackle and mechanical hiss generators with a warm steep low-pass tone filter. Include knobs for Wow & Flutter, Bit Grit, Tone Cutoff, Crackle Level, and Dry/Wet Mix.
- **Target Stems:** Chillhop Rhodes/Pianos, Song Intros, Acoustic Guitar Bridges, Memphis Phonk
- **Sweet-Spot Settings:** `Wow & Flutter: 30% | Bit Grit: 15% | Tone Cutoff: 6.5 kHz | Crackle Level: 20% | Dry/Wet: 100%`
- **Creative Tweak:** Run an intro 4-bar full mix through this plugin at `100%` Wet, then bypass it sharply on the chorus drop for instant cinematic impact.

### 10. Glitch Stutter & Granular Slicer
- **Suno Studio Plugin Prompt:**
  > Create a tempo-locked micro-stutter glitch buffer and granular pitch-reverse slicer for hyperpop, neurofunk, and trap transitions. Capture short rhythmic audio slices (1/16th to 1/64th note) and apply randomized reverse flips, octave-up shimmer grains, and stereo stutter sweeps without losing bar alignment. Include knobs for Slice Density, Reverse Chance, Pitch Grain, Scatter Width, and Wet Mix.
- **Target Stems:** Hyperpop Vocals, Drum Fills, EDM Risers, Transition Stems
- **Sweet-Spot Settings:** `Slice Density: 55% | Reverse Chance: 40% | Pitch Grain: +12 st | Wet Mix: 45%`
- **Creative Tweak:** Automate `Wet Mix` to `100%` only on beat 4 of every 8th bar to create pro glitch turnarounds automatically.

### 11. Shimmer Cathedral & Octave Bloom
- **Suno Studio Plugin Prompt:**
  > Design an infinite ambient cathedral reverb paired with a silky octave-up (+12 semitones) and fifth (+7 semitones) pitch-shifted feedback shimmer engine. Gently swell atmospheric tails like bowed glass while rolling off harsh sub frequencies below 200 Hz and filtering shimmering highs for a dreamy cinematic halo. Include knobs for Bloom Decay, Octave Shimmer, Swell Attack, Darken Filter, and Wet Mix.
- **Target Stems:** Ambient Guitars, Felt Piano, Female Vocal Adlibs, Sci-Fi Pads
- **Sweet-Spot Settings:** `Bloom Decay: 6.5s | Octave Shimmer: 35% | Swell Attack: 40% | Wet Mix: 35%`
- **Creative Tweak:** Feed a single dry acoustic guitar harmonic or whispered adlib at `75%` Wet to generate instant background cinematic pad layers.

### 12. Radio Megaphone & Tube Telephone Drive
- **Suno Studio Plugin Prompt:**
  > Build a gritty vintage megaphone, AM radio, and saturated tube telephone filter plugin. Apply steep 450 Hz high-pass and 3.2 kHz low-pass resonant bandpass shaping paired with asymmetric vacuum-tube overdrive, subtle speaker cone breakup, and tight optical peak leveling so filtered vocals cut aggressively through dense 808 mixes. Include knobs for Bandpass Focus, Tube Drive, Cone Grit, Compression, and Dry/Wet Mix.
- **Target Stems:** Rap Intro Adlibs, Metalcore Pre-Breakdown Vocals, Rock Verse Hooks
- **Sweet-Spot Settings:** `Bandpass Focus: 55% | Tube Drive: 60% | Cone Grit: 35% | Dry/Wet: 100%`
- **Creative Tweak:** Blend `Dry/Wet` at `25%` underneath a clean lead rap vocal to give it aggressive midrange radio bite without losing chest weight.
