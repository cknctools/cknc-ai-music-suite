# CKNC AI Music Brain (`03_CKNC_AI_Music_Brain`)

A producer-grade prompt engineering, lyric-writing, and audio/MIDI reverse-engineering brain built for **Suno v6.1**, **Suno v6.1-wild**, **Suno v6**, **Suno v6-wild**, **Suno v6-mini**, and **Suno Studio 2.0**.

Built around a modular 4-knowledge-file architecture plus a **32K Lite Gem (`GEMINI_FREE_GEM_LITE.txt`)** for $0 Free Gemini App users, using the **6-Layer Relational Brief** and strict vocal-formatting standards for every mainstream and experimental genre.

---

## Included Files

- **`../index.html`** — Unified public web app with 5 top-level tabs: Brain Studio (with live model selector + Dual-Engine Local Ollama & Client-Side Gemini API Runner), **Model Playbooks Hub (`v6.1` / `v6.1-wild` / `v6` / `v6-wild` / `v6-mini`)**, 100-Prompt Starter Sheet, 12 Studio Plugin Prompts, and 1-click Copy/Download Brain Pack files.
- **`SYSTEM_PROMPT_FULL.txt`** — Master 5-Mode Producer System Prompt (paste into ChatGPT Custom GPT / Project, Claude Project, or Gemini AI Plus/Pro Gem).
- **`GEMINI_FREE_GEM_LITE.txt`** — Compact single-file `< 14,000`-character specialist system prompt built specifically for the **$0 Free Gemini App** (32K context window + 10-min audio upload) so uploading 1–2 audio files never chokes context.
- **`knowledge_files/01_tag_mechanics.md`** — Relational parser rules, 6-Layer stacking order, contamination/poison words, Bridge Tag Technique, Exclude Box templates, and 5-model slider matrix.
- **`knowledge_files/02_lyric_engine.md`** — Anti-cliché lyric rules, banned AI trope blacklist, syllable prosody matching, and strict vocal delivery rules (melodic `~` sustains vs. rap/spoken-word zero-tilde rule + universal hyphen ban).
- **`knowledge_files/03_meta_tag_dictionary.md`** — Complete structural header dictionary, pipe-separated v6/v6.1 tags, optional multi-voice/duet stem tags, breath/pause cues, and Studio 2.0 stem prompt modifiers.
- **`knowledge_files/04_v6_1_model_playbooks.md`** — Deep-dive `v6.1` & `v6.1-wild` release manual: muffled-mix & long-track fixes, low-bleed stems, MIDI conditioning round-trips, `Variety` prompt-rewriter behavior, and the Wild-to-Lock workflow.
- **`Modelfile.cknc-music-brain`** — Ready-to-run local Ollama Modelfile (`gemma4:e4b`, 16K context).
- **`cknc_ai_music_brain_studio.html`** — Standalone offline Brain Studio HTML page (also integrated into the root `index.html`).

---

## Quick Setup by Platform

### 1. Google Gemini (Free $0 vs. AI Plus / Pro)
- **$0 Free Gemini App (32K Context, 10-Min Audio Upload):** Open Gemini -> **Gem Manager** -> **New Gem** and paste **`GEMINI_FREE_GEM_LITE.txt`** into **Instructions** (no extra file uploads needed).
- **Gemini AI Plus ($4.99) / AI Pro ($19.99, 1M+ Context):** Paste **`SYSTEM_PROMPT_FULL.txt`** into **Instructions** and upload all four `.md` files inside `knowledge_files/` under **Knowledge**.

### 2. ChatGPT (Custom GPT or Project)
1. Create a new **Project** or **Custom GPT**.
2. Paste `SYSTEM_PROMPT_FULL.txt` into **Instructions**.
3. Upload all four `.md` files inside `knowledge_files/` to **Project Files / Knowledge**.

### 3. Claude (Claude Projects)
1. Create a new **Claude Project**.
2. Paste `SYSTEM_PROMPT_FULL.txt` into **Project Instructions**.
3. Attach all four files from `knowledge_files/` to **Project Knowledge**.

### 4. Local Ollama (100% Free & Offline)
From inside `03_CKNC_AI_Music_Brain`:
```powershell
ollama create cknc-music-brain -f Modelfile.cknc-music-brain
ollama run cknc-music-brain
```

To use the browser UI (`index.html`) directly against your local Ollama instance (`http://127.0.0.1:11434`), start Ollama with CORS enabled:
- **Windows PowerShell:** `$env:OLLAMA_ORIGINS="*"; ollama serve`
- **macOS / Linux:** `OLLAMA_ORIGINS=* ollama serve`
