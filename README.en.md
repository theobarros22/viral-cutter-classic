<div align="center">

<img src="docs/assets/branding/viral-cutter-logo.png" alt="Viral Cutter Classic â€” Official Logo" width="180" />

# Viral Cutter Classic

[ðŸ‡§ðŸ‡· PortuguÃªs](README.md) Â· **ðŸ‡ºðŸ‡¸ English** Â· [ðŸ‡¨ðŸ‡³ ç®€ä½“ä¸­æ–‡](README.zh-CN.md)

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Release: 2.3.2](https://img.shields.io/badge/release-v2.3.2-ff3b5c.svg)

</div>

![Viral Cutter Classic â€” Long Videos to 9:16 Clips. Locally.](docs/assets/showcase/en/hero-en.jpg)

### ðŸŽ¬ Animated Project Tour

![Animated Tour â€” Viral Cutter Classic](docs/assets/showcase/viral-cutter-presentation.gif)

---

**Turn long videos, podcasts, and interviews into vertical 9:16 clips for Shorts, Reels, and TikTok â€” entirely on your own computer.**

Most clipping tools are paid, cloud-only SaaS products that force you to upload raw footage to third-party servers. **Viral Cutter Classic** runs locally: your video never leaves your machine, Whisper transcription runs on your own hardware, and export leverages your **NVIDIA GPU (NVENC)** with a safe CPU fallback.

> ðŸ“š Additional docs (PT): [LEIA-ME.md](LEIA-ME.md) Â· [Developer Guide](PARA-DESENVOLVEDORES.md) Â· [Viralume Studio](studio/README.md) Â· [FFprobe Test Report](test_report.md) Â· [Presentation Kit](docs/presentation/)

---

## How the engine transforms your video

![Viral Cutter Classic â€” How the Engine Transforms Your Video](docs/assets/showcase/en/features-en.png)

| Capability | Technical details | Module |
|---|---|---|
| **Local & YouTube Ingest** | Imports local footage and downloads authorized YouTube videos via `yt-dlp`. | `download_video.py` |
| **Local Transcription & AI** | Transcribes audio locally with Whisper / faster-whisper and detects top highlights (optional Claude API support). | `analise.py` |
| **Multi-Speaker Detection** | MediaPipe face detection + continuous tracking isolates solo speakers and detects two-person conversations. | `rostos.py`, `tracking.py` |
| **Safe 9:16 Framing Invariant** | **Never exports a cut-off subject:** 1st dynamic EMA face-tracking crop inside FFmpeg's `crop` filter, 2nd stacked dual split-screen, 3rd safe open-frame fallback. | `enquadramento.py`, `reframe.py` |
| **Crash-Safe Checkpoints** | Saves transcription, analysis, speakers, cuts, progress, and errors to disk so interrupted jobs resume seamlessly. | `checkpoint.py`, `pipeline.py` |
| **Captions & Premiere Pro** | Generates synced ASS/SRT captions and Adobe Premiere-compatible exports for editorial finishing. | `legendas.py`, `exportar_premiere.py` |
| **NVENC GPU + FFprobe Validation** | Hardware-accelerated NVIDIA NVENC encoding with safe `libx264` CPU fallback and mandatory `ffprobe` validation on every output MP4. | `ffmpeg_utils.py` |
| **Built-in Viralume Studio** | Dedicated vertical editor featuring B-roll inserts, `.cube` LUT support, editorial caption presets, SFX, and lossless Quick Cut (`-c copy`). | `studio/` |

---

## Modular architecture & 7-stage pipeline

![Viral Cutter Classic â€” Modular Architecture and 7-Stage Pipeline](docs/assets/showcase/en/architecture-en.png)

### ðŸ—ºï¸ Interactive Architecture Diagram (Archify)

> Explore every engine module live in your browser (zoom & pan, search, clickable *Semantic Passport* on every node, light/dark theme, and `.svg` / `.excalidraw` export):
>
> [![Explore Interactive Architecture](https://img.shields.io/badge/ðŸ—ºï¸_Explore_Interactive_Architecture-Archify_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

[![Viral Cutter Classic Interactive Architecture (Archify)](docs/interactive/story.svg)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

### 📊 Animated Engineering & QA Telemetry (affectUI)

> [![Open Interactive Telemetry](https://img.shields.io/badge/📊_Open_Interactive_Telemetry-affectUI_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/telemetry.html)

[![Verified Engineering Telemetry — 171 Tests & 17/17 FFprobe PASS](docs/assets/showcase/viral-cutter-telemetry.gif)](https://theobarros22.github.io/viral-cutter-classic/interactive/telemetry.html)

**Core architectural rule:** the UI (`interface.py`) makes zero business decisions. Every stage lives in its own isolated Python module orchestrated by `pipeline.py` with persistent state in `checkpoint.py`:

1. **Import or download** the source video (`download_video.py`).
2. **Detect participants** and separate distinct speakers (`rostos.py`).
3. **Select priority speakers** in the interface (`interface.py`).
4. **Transcribe and analyze** content locally with Whisper / AI (`analise.py`).
5. **Generate smart cuts** trimming silences and hooks (`cortes.py`).
6. **Apply safe 9:16 framing, captions, and NVENC/Premiere export** (`enquadramento.py`, `legendas.py`, `ffmpeg_utils.py`, `exportar_premiere.py`).
7. **Validate with FFprobe** and review outputs (`test_report.md`).

---

## Battle-tested engineering & verification

![Viral Cutter Classic â€” Battle-Tested Engineering and Verification](docs/assets/showcase/en/tests-en.png)

- **171 automated pytest cases** across **18 test suites**, executed automatically on Windows CI for every push and Pull Request to `main` and `develop`.
- **17 / 17 FFprobe validation scenarios PASS** (0 critical failures â€” see [test_report.md](test_report.md)): covers silent B-roll, missing required audio, empty/corrupt files, timeouts, `libx264` fallback, preserving originals if viral effects fail, and non-blocking batch isolation.
- **Proven geometric safety:** a 9:16 crop on a 16:9 frame covers only 31.7% of the width â€” dynamic face-reanchored tracking (`_ajustar_segmentos_pelos_frames`) ensures no clip is ever exported with the main speaker cut off.

---

## Requirements, install & run

### Requirements
- **Windows 10 or later** (64-bit) â€” Linux/macOS contributions welcome.
- **Python 3.11**.
- **FFmpeg and FFprobe** on `PATH`.
- *Optional:* NVIDIA GPU for NVENC acceleration.
- *Optional:* `ANTHROPIC_API_KEY` for Claude-assisted highlight selection.

### Install & run

```powershell
python -m venv venv311
.\venv311\Scripts\Activate.ps1
pip install -r requirements-lock.txt
python interface.py
```

### Run the full test suite

```powershell
.\venv311\Scripts\python.exe -m pytest tests -q
```

---

## Repository map

| Path | Role |
|---|---|
| `app_desktop.py`, `interface.py`, `gui_app.py` | Local desktop launcher and Gradio interface. |
| `pipeline.py`, `CoreEngine.py`, `checkpoint.py` | 7-stage orchestrator, core engine, and crash-safe state persistence. |
| `analise.py`, `cortes.py`, `smart_cut.py` | Local Whisper transcription, content analysis, and smart cutting. |
| `rostos.py`, `tracking.py`, `enquadramento.py`, `reframe.py` | MediaPipe face detection, tracking, and safe 9:16 framing engine. |
| `legendas.py`, `musica.py`, `ffmpeg_utils.py`, `exportar_premiere.py` | ASS/SRT captions, audio, FFmpeg/NVENC encoding, and Premiere export. |
| `studio/` | **Viralume Studio** â€” vertical editor with B-roll, `.cube` LUTs, SFX, and Quick Cut. |
| `tests/` | 18 test modules with 171 automated tests (including FFprobe matrix & safe framing). |
| `docs/` | Documentation, checkpoints, presentation deck, and visual showcase assets (`docs/assets/`). |

---

## Contributing, author & license

- Contributions welcome via issues and Pull Requests against `develop` (framing changes must update `tests/test_enquadramento_seguro.py`). See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Current release:** `v2.3.2` Â· Sibling project: [fast-clipper](https://github.com/theobarros22/fast-clipper)
- **Author:** Theo Barros â€” [github.com/theobarros22](https://github.com/theobarros22) Â· [vollare.ia.br](https://vollare.ia.br)
- **License:** **GNU Affero General Public License v3.0 (AGPL-3.0)** ([`LICENSE`](LICENSE)).
