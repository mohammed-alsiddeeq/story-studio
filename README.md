<div align="center">

# 🎬 Story Studio

**An all-in-one AI short-video creation skill: topic selection → scriptwriting → voiceover → visuals → Jianying draft**

[![Skill Type](https://img.shields.io/badge/AI_Agent-Skill-blue?style=flat-square)](#)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg?style=flat-square)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/konlu/story-studio?style=flat-square)](https://github.com/konlu/story-studio)
[![Track](https://img.shields.io/badge/Track-History_%7C_Biography-orange?style=flat-square)](#)
[![Corpus](https://img.shields.io/badge/Built-in_corpus-370%2B_reference_scripts-success?style=flat-square)](#)
[![Visual](https://img.shields.io/badge/Built-in_styles-3_visual_systems_%2B_reference_library-purple?style=flat-square)](#)
[![Export](https://img.shields.io/badge/Output-Editable_Jianying_Pro_draft-ff69b4?style=flat-square)](#)

<p align="center">
  <b>Describe what you need in natural language and let an AI agent handle the complete short-video narration workflow.</b><br/>
  Generate a complete Jianying project from a single request, or run individual steps: writing only, hook optimization only, storyboard generation only, or draft assembly from existing assets.
</p>

[✨ Highlights](#-highlights) • [🛠️ Core Modules](#️-core-modules) • [🚀 Quick Start](#-quick-start) • [🎛️ Workflow Toggles](#️-workflow-toggles) • [💬 Prompt Examples](#-prompt-examples) • [📦 Dependencies and Privacy](#-dependencies-and-privacy) • [☕ Sponsor](#-sponsor) • [📬 Contact](#-contact)

</div>

---

## 📖 Overview

**Story Studio** is an end-to-end short-video creation skill package for AI agents that support skills, including Claude Code, Codex, and Cursor.

Producing history or biography short videos normally means repeatedly switching between topic research, source checking, hook writing, narration scripting, voiceover, timeline alignment, storyboard splitting, consistent AI image generation, and frame-by-frame pan-and-zoom keyframes in Jianying.

**Story Studio packages that industrialized pipeline into one skill:**

```mermaid
flowchart LR
    A[💡 Topic selection & gold hook] --> B[✍️ Final narration script]
    B --> C[🎙️ Doubao voice model / own voiceover]
    C --> D[⏱️ Coli local transcription & alignment]
    D --> E[🎨 Three visual styles & storyboards]
    E --> F[🎞️ Jianying Pro draft export]
```

- **No need to assemble several separate skills:** Writing, voiceover, speech recognition, visual storyboards, and Jianying project generation are integrated into one workflow.
- **Pause and resume anytime:** Ask it to write or revise only; or provide a finished script and an MP3 recording, and let the agent continue with subtitle timestamps, illustrations, and draft assembly.

---

## ✨ Highlights

- 🧠 **Two professional writing DNAs and a 370+ script reference library:** Avoid generic AI outlines. The package includes complete `historical-narrative` and `yuling-characterstory` systems covering topic strategy, three-second hooks, sentence rhythm, and factual verification.
- 🎨 **Three mature visual styles and reference libraries:** Supports historical realism, historical comic with a rich impasto style, and monochrome documentary narrative. Reference images help preserve materials, lighting, and visual continuity across shots.
- 🎙️ **Two voiceover paths and precise local timestamps:** Use the Doubao Voice Model V3 bidirectional streaming API for TTS, or place a prepared MP3 in the project folder for the agent to use directly. Coli, built on `sherpa-onnx`, generates accurate word-level SRT timestamps offline instead of estimating timings.
- 🎞️ **Fully editable Jianying Pro drafts:** `pyJianYingDraft` creates a Jianying project directly, places 9:16 images and audio on the timeline, and adds pan, zoom, and punch-zoom keyframes.
- ⚡ **Zero-friction environment setup:** The agent can configure Python, Node.js, FFmpeg, and speech-recognition dependencies in a portable user data directory on first use.

---

## 🛠️ Core Modules

### 1️⃣ Scriptwriting: Two Writing DNAs and 370+ Reference Scripts

Story Studio does more than ask a model to “write a story.” It includes two professional writing subsystems distilled from hundreds of high-performing scripts.

| Built-in style | Suitable track and characteristics | Built-in corpus and DNA tools |
| :--- | :--- | :--- |
| **📜 Historical Narrative**<br>`historical-narrative` | Explores one consequential historical question. Opens with a concrete anomaly or core question, advances through actions and institutions, and resolves the opening hook without vague conclusions. | **57** high-performing historical narration scripts and structural breakdowns; 9 gold-hook mechanisms; topic, source-verification, word-count, and plagiarism-check tools |
| **👩 Character Story**<br>`yuling-characterstory` | Real historical figures and legendary women, in single or multi-part series. Uses: hook → peak statistic → unexpected turn → hardship scene → memorable closing line. | **300+** distilled scripts; DNA for Republican-era celebrities, heroines, pioneers, and legendary mothers; A/B/C/D/E hook templates, topic DNA, emotional arcs, and quotation templates |

**What can the writing module improve?**
- **Strong topic selection:** Provide a dynasty or person, and the agent can use the reference library to generate dramatic topic cards and angles.
- **Gold-hook optimization:** Generate three to five openings using mechanisms such as cumulative numbers, fate freeze-frame, anomaly, pre-positioned ending, or a defining historical moment.
- **Fact-first verification:** Build a fact table and timeline, distinguish official history from controversy and dramatic tradition, and avoid fabricated numbers, quotations, or suffering.
- **Precise length and revision:** Expand, shorten, continue, or adjust breathing and pacing around a target word count, with a default tolerance of ±5%.

---

### 2️⃣ Storyboards and Illustrations: Three Visual Styles and Historical References

The illustration module converts text into visuals aligned with narration. It supports:
- outputting storyboard prompts for another image tool;
- refining an existing storyboard;
- calling image-generation tools directly.

#### 🎨 Three Distinct Visual Styles

| Style (`style_id`) | Visual characteristics | Built-in references |
| :--- | :--- | :--- |
| **🖌️ Historical Comic**<br>`historical-comic` | Strong narrative tension and sculptural massing, visible impasto brushwork, ochre and umber tones, bold light-and-dark contrast, and cinematic framing | 6 body-image benchmarks (`HC01`–`HC06`); optional 3:4 portrait and 4:3 landscape covers with gold-foil title lettering |
| **📷 Monochrome Documentary**<br>`monochrome-narrative` | Restrained, weighty modern-biography aesthetic, pure grayscale, film grain, detailed age lines, and period lighting | 6 monochrome photo benchmarks (`MN01`–`MN06`); clean text-free body images; optional black-and-white portrait cover with gold and red calligraphy |
| **🏞️ Historical Realism**<br>`historical-realism` | Natural, understated traditional-history-explanatory style, believable proportions and lighting, soft realism, and restrained warm/cool colors | Period research examples and detail-density references; 3:4 and 4:3 title covers in the same style |

**Why do the generated images remain visually coherent?**
1. **Audio-first storyboards:** Never divide the script mechanically. Use the real voiceover SRT timestamps and a roughly eight-second-per-shot rhythm. The first frame matches the first spoken sentence.
2. **Period and age verification:** Identify each shot’s dynasty, region, and character age, then specify clothing, hairstyles, architecture, objects, and currency. For modern real people, match period-appropriate historical photographs.
3. **Reference-image anchoring:** Read the built-in style references during generation, verify the first image’s brushwork and palette, and then generate the remaining shots.
4. **Dynamic opening (optional):** Generate a first frame, last frame, and image-to-video motion prompt for the opening six seconds.

---

### 3️⃣ Voiceover and Subtitle Alignment: Doubao TTS or Your Own Audio

Voiceover bridges the gap between the script and the visual rhythm. Story Studio provides two workflows.

#### Path A: Doubao Voice Model
- Uses the Volcengine Doubao Voice V3 bidirectional streaming WebSocket protocol and supports `seed-tts-2.0` and voice-cloning model `seed-icl-2.0`.
- **Secure configuration:** Obtain an API key, speaker ID, and resource ID from the [Doubao Voice Console](https://console.volcengine.com/speech/new). Credentials can use environment variables or system-secure storage: DPAPI on Windows and `0600` permission files on macOS/Linux.
- **Avoid duplicate charges:** Confirm the voice and speed before synthesis, validate the result with `ffprobe/ffmpeg`, and store text and audio hashes so identical text and voice settings are not synthesized again.

#### Path B: Prepare an MP3 Yourself
- Use a Jianying cloned voice, another TTS tool, or a human recording. Place the final `.mp3` file in the project folder and tell the agent:

  *“The voiceover is already in the folder. Continue directly with the storyboard and Jianying draft using this audio.”*

- The agent reads the local file, skips cloud synthesis, and proceeds directly to subtitle alignment.

#### ⏱️ Coli Offline Speech Recognition and Script Verification
- Regardless of which voiceover path is used, the agent calls local Coli, based on `sherpa-onnx`, to generate timestamped `.srt` subtitles.
- Names, places, and proper nouns are checked against the final script. The result provides millisecond-level timing for subsequent storyboards.

---

### 4️⃣ Jianying Pro Draft Export: Pan, Zoom, and Timeline Assembly

When all assets are ready, Story Studio generates a local project recognized by **Jianying Pro**.

- **Semantic alignment:** Run `check_handoff.py` and inspect every shot before export so that each image appears while the corresponding person or event is being described.
- **Cinematic motion:**
  - Add smooth slow-in/slow-out pan-and-zoom movement to every shot. The default traversal uses roughly 12% magnification over 16–20 seconds, adapted to shot length and composition.
  - Add cut punch movement with `1.28x` zoom-out and `1.50x` zoom-in keyframes to create visual impact without flashes or black frames.
- **Asset safety:** Copy images and audio into the Jianying draft folder. The default size is 1080×1920 (9:16) at 30 fps. The full voiceover is placed on the timeline, and subtitles are off by default.
- **Local FFmpeg rendering:** If you do not need additional editing in Jianying, the agent can render `final.mp4` locally using the built-in subpixel affine-transform script.

---

## 🚀 Quick Start

### Step 1: Install the Skill

Choose one of three installation methods.

#### Method A: Let the Agent Install It
If your agent, such as Codex, Claude Code, or Cursor, has terminal access, send this message:

```text
Clone and install this GitHub repository into your skills directory, then check all dependencies:
https://github.com/konlu/story-studio
```

The agent will detect its skills directory, for example `~/.codex/skills/story-studio`, and complete the setup.

#### Method B: Clone from the Terminal

**Windows (PowerShell):**
```powershell
git clone https://github.com/konlu/story-studio.git "$HOME\.codex\skills\story-studio"
```

**macOS / Linux:**
```bash
git clone https://github.com/konlu/story-studio.git ~/.codex/skills/story-studio
```

For Claude Code or another agent, replace `.codex` with `.claude` or `.agents` as appropriate.

#### Method C: Install from a ZIP Release
For a downloaded GitHub Release archive:
- **Windows:** Double-click `install.bat` in the extracted folder.
- **macOS / Linux:** Run `./install.sh` from the folder in a terminal.

The installer detects supported agent skill directories and deploys the package.

### Step 2: Initialize the Environment
After installation, send:

```text
Use $story-studio to check and automatically configure all runtime environments.
```

If you only need scripts, multimedia components are not installed. When voiceover, transcription, or Jianying draft export is required, `bootstrap.ps1` or `bootstrap.sh` configures Python 3.11 through `uv`, Node.js LTS, Coli, FFmpeg, and `pyJianYingDraft` under the user data directory.

### Step 3: Start Creating
Describe your project in everyday language.

---

## 🎛️ Workflow Toggles

Story Studio uses three main switches: writing (`write`), illustration (`illustrate`), and Jianying draft (`draft`). Voiceover and transcription run only when needed.

| Scenario | Write | Illustrate | Draft | Behavior |
| :--- | :---: | :---: | :---: | :--- |
| Topic selection, scriptwriting, or hook editing | ✅ On | ❌ Off | ❌ Off | Text-only creation; no paid image or voice services |
| Finished script, storyboard, and illustrations | ❌ Off | ✅ On | ❌ Off | Output prompts only or call image-generation tools directly |
| Existing voiceover and images | ❌ Off | ❌ Off | ✅ On | Align audio with Coli, add motion, and create the Jianying draft |
| Complete project from start to finish | ✅ On | ✅ On | ✅ On | Topic → script → voiceover → transcription → images → Jianying draft |

---

## 💬 Prompt Examples

### Example 1: Complete workflow
```text
Use $story-studio to create a historical short video about Zhang Juzheng's "One Whip Reform".
1. Writing: Use the historical-narrative style, approximately 1,800 words. Give me three openings with distinct angles before we continue.
2. Voiceover: After approval, use my configured Doubao voice to generate narration.mp3.
3. Illustrations: Use Coli to align timestamps, split the script into 20 shots in historical-comic style, and generate 9:16 images plus 3:4 and 4:3 covers.
4. Draft: Generate a 1080x1920 Jianying Pro draft with slow pan and zoom, without subtitles by default.
```

### Example 2: Character biography
```text
Use $story-studio to write only a character-story narration script about Lin Qiaozhi.
Use the character-story style, approximately 1,600 words.
Verify the key dates and real numbers in her life. Use a cumulative-number or anomaly hook, and return only the script and a fact-check table.
```

### Example 3: Existing voiceover
```text
Use $story-studio to continue the project in the current folder.
The final script, script.md, and my recorded voice, voice.mp3, are already here.
Read the voiceover, use local Coli to generate aligned subtitles and 18 storyboards in monochrome-narrative style, then export the Jianying draft.
```

### Example 4: Storyboards only
```text
Use $story-studio with writing off, illustration on, and draft off.
Read the final script and MP3 in this folder, align the audio and text, and split the video into 22 shots in historical-realism style.
Output only STORYBOARD.md with timestamps and complete Chinese image prompts. Do not call an image-generation tool.
```

### Example 5: Revise one shot
```text
Use $story-studio to continue this project.
Keep the script, voiceover, and existing images unchanged. Redo only shots 8 and 15, changing shot 8 to the character’s older age.
Export a new Jianying draft with editable subtitles and preserve the old draft.
```

---

## 📂 Project Structure and Deliverables

### Repository layout
```text
story-studio/
├── SKILL.md                        # Core agent instructions and routing
├── README.md                       # Project documentation
├── install.bat / .ps1 / .sh        # Cross-platform installers
├── scripts/                        # Environment setup, Doubao TTS, and handoff checks
│   ├── bootstrap.ps1 / .sh         # Dependency launcher
│   ├── doubao_tts.py               # Doubao Voice V3 client
│   ├── voice_settings.py           # Voice configuration and credential management
│   └── check_handoff.py            # Audio-image semantic and timeline validation
├── references/                     # Fact-checking, Doubao setup, and extended-track guides
└── modules/
    ├── history-writing/            # Historical-narrative DNA and reference scripts
    ├── characterstory-writing/     # Character-story DNA and corpus
    ├── history-image/              # Visual styles and reference images
    └── render-history-video/       # Timeline, motion, and draft export
```

### Deliverables

| Stage | Files and outputs |
| :--- | :--- |
| **Writing** | Final narration, title options, fact-check table, timeline, and source notes |
| **Voiceover and transcription** | `narration.mp3`, voice parameters and hash records, and Coli `.srt` files |
| **Storyboards and images** | `STORYBOARD.md` and `STORYBOARD.json`, source anchors and image prompts, numbered images, 3:4 and 4:3 covers, and optional opening frames |
| **Jianying draft** | Editable project in the Jianying draft folder, `plan.json`, `semantic_alignment.json`, and optional `final.mp4` |

---

## 📦 Dependencies and Privacy

### 1. Automatically Managed Runtime
Launchers configure dependencies outside the skill directory, under:
- Windows: `%LOCALAPPDATA%\story-studio`
- macOS/Linux: `~/.local/share/story-studio`

Managed components include:
- **Python 3.11** in an isolated `uv` environment with `websockets==15.0.1`, `pyJianYingDraft==0.3.1`, Pillow, NumPy, and pymediainfo
- **Node.js 20+ LTS and Coli** for offline speech-to-subtitle conversion
- **FFmpeg and ffprobe** for audio validation and optional local rendering
- **Jianying Pro** draft-directory detection and Windows WinGet installation assistance

### 2. Security and Privacy
- **No personal-data residue:** Examples and corpus indexes are desensitized and hashed.
- **Secure credentials:** The Doubao API key is read only from `DOUBAO_TTS_API_KEY` or system-secure credential storage. It is never written to conversation logs, project JSON, or a Git repository.
- **Transparent costs:** The skill is free and open source. Doubao TTS or AI image services may charge for usage. Agents request confirmation before synthesis or batch image generation and do not silently retry paid operations.

---

## 🙏 Acknowledgements

Story Studio is made possible by these open-source projects:

- **[GuanYixuan / pyJianYingDraft](https://github.com/GuanYixuan/pyJianYingDraft)** (Apache-2.0): Jianying draft structures, tracks, keyframes, and project generation
- **[MarsWave / Coli](https://github.com/marswaveai/coli)** and **[k2-fsa / sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)**: Local speech recognition and inference
- **[OpenAI / imagegen](https://github.com/openai/skills/tree/main/skills/.system/imagegen)**: Image-generation workflow reference
- **[Astral / uv](https://github.com/astral-sh/uv)**, **[Node.js](https://nodejs.org/)**, **[FFmpeg](https://ffmpeg.org/)**, **[python-websockets](https://github.com/python-websockets/websockets)**, **[Pillow](https://python-pillow.github.io/)**, and **[NumPy](https://numpy.org/)**: Runtime and media-processing foundations
- **[Volcengine / Doubao Voice](https://docs.volcengine.com/docs/DoubaoVoice/bidirectional-streaming-text-to-speech-websocket?lang=zh)**: Natural Chinese voice synthesis

---

## ☕ Sponsor

<span id="sponsor"></span>

If Story Studio helps your short-video production, social-media operations, or AI-agent workflow, you are welcome to sponsor it.

> **Note: All sponsorship donations from this project are donated to mountain-area children and seriously ill patients to support education and medical assistance. Thank you to every supporter.**

<div align="center">

| WeChat Sponsorship | Alipay Sponsorship |
| :---: | :---: |
| <img src="assets/sponsor/wechat-pay.png" width="220" alt="WeChat sponsorship QR code"/><br/><sub>Scan to sponsor with WeChat</sub> | <img src="assets/sponsor/alipay.png" width="220" alt="Alipay sponsorship QR code"/><br/><sub>Scan to sponsor with Alipay</sub> |

</div>

---

## 📬 Contact

- **WeChat:** `muyu1888` — please add `Story Studio` or `short-video creation` to the request
- **Email:** `lukonn@163.com`
- **Bug reports and feature requests:** [GitHub Issues](https://github.com/konlu/story-studio/issues)

---

## 📄 Open-Source License and Disclaimer

- **Code and skill specification:** Licensed under [CC BY-NC-SA 4.0](LICENSE). Use is limited to personal learning, communication, and non-commercial creation. Commercial resale, paid repackaging, commercial course distribution, or paid commercial tooling is prohibited.
- **Content and corpus:** The reference corpus is for learning narrative structure, hooks, and writing techniques only. It is not evidence of verified historical facts. AI-generated reference images and covers are not historical photographs.
- **Third-party ecosystem:** External dependencies such as `pyJianYingDraft`, `Coli`, and `websockets` retain their own licenses. This repository does not include or redistribute their source code.
