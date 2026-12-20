<div align="center">

<img src="docs/assets/branding/viral-cutter-logo.png" alt="Viral Cutter Classic â€” å®˜æ–¹æ ‡å¿—" width="180" />

# Viral Cutter Classic

[ðŸ‡§ðŸ‡· PortuguÃªs](README.md) Â· [ðŸ‡ºðŸ‡¸ English](README.en.md) Â· **ðŸ‡¨ðŸ‡³ ç®€ä½“ä¸­æ–‡**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Release: 2.3.2](https://img.shields.io/badge/release-v2.3.2-ff3b5c.svg)

</div>

![Viral Cutter Classic â€” é•¿è§†é¢‘ä¸Žæ’­å®¢ æœ¬åœ°ä¸€é”®åˆ‡ 9:16](docs/assets/showcase/zh/hero-zh.png)

### ðŸŽ¬ é¡¹ç›®åŠ¨æ€æ¼”ç¤º

![åŠ¨æ€æ¼”ç¤º â€” Viral Cutter Classic](docs/assets/showcase/viral-cutter-presentation.gif)

---

**å°†é•¿è§†é¢‘ã€æ’­å®¢ä¸Žè®¿è°ˆå®Œå…¨åœ¨æœ¬åœ°ç”µè„‘ä¸Šè½¬åŒ–ä¸ºé€‚ç”¨äºŽ Shortsã€Reels ä¸Ž TikTok çš„ 9:16 ç«–å±çŸ­è§†é¢‘ã€‚**

å¸‚é¢ä¸Šå¤§å¤šæ•°åˆ‡ç‰‡å·¥å…·éƒ½æ˜¯ä»˜è´¹äº‘ç«¯ SaaSï¼Œéœ€è¦å°†åŽŸå§‹ç´ æä¸Šä¼ è‡³ç¬¬ä¸‰æ–¹æœåŠ¡å™¨ã€‚**Viral Cutter Classic** åšæŒ 100% æœ¬åœ°è¿è¡Œï¼šç´ ææ°¸ä¸ç¦»å¼€ä½ çš„ç”µè„‘ï¼ŒWhisper è¯­éŸ³è½¬å½•åœ¨æœ¬åœ°ç¡¬ä»¶æ‰§è¡Œï¼Œå¹¶è‡ªåŠ¨è°ƒç”¨ **NVIDIA GPU (NVENC)** ç¡¬ä»¶åŠ é€Ÿï¼ˆåŒæ—¶æä¾›å®‰å…¨çš„ CPU è‡ªåŠ¨å›žé€€ï¼‰ã€‚

> ðŸ“š å»¶ä¼¸æ–‡æ¡£ (PT)ï¼š[LEIA-ME.md](LEIA-ME.md) Â· [å¼€å‘è€…æŒ‡å—](PARA-DESENVOLVEDORES.md) Â· [Viralume Studio](studio/README.md) Â· [FFprobe æµ‹è¯•æŠ¥å‘Š](test_report.md) Â· [æ¼”ç¤ºèµ„æ–™åŒ…](docs/presentation/)

---

## æ ¸å¿ƒå¼•æ“Žå¦‚ä½•é‡æž„ä½ çš„è§†é¢‘

![Viral Cutter Classic â€” æ ¸å¿ƒå¼•æ“Žå¦‚ä½•é‡æž„ä½ çš„è§†é¢‘](docs/assets/showcase/zh/features-zh.png)

| æ ¸å¿ƒèƒ½åŠ› | æŠ€æœ¯å®žçŽ° | å¯¹åº”æ¨¡å— |
|---|---|---|
| **æœ¬åœ°å¯¼å…¥ä¸Ž YouTube ä¸‹è½½** | æ”¯æŒæœ¬åœ°é•¿è§†é¢‘å¯¼å…¥åŠå·²æŽˆæƒ YouTube è§†é¢‘ä¸‹è½½ï¼ˆ`yt-dlp`ï¼‰ã€‚ | `download_video.py` |
| **æœ¬åœ°è½¬å½•ä¸Žé«˜å…‰è¯†åˆ«** | æœ¬åœ° Whisper / faster-whisper è¯­éŸ³è½¬å½•ï¼Œç»“åˆå†…å®¹åˆ†æžç²¾å‡†å®šä½é«˜å…‰ç‰‡æ®µï¼ˆå¯é€‰æŽ¥å…¥ Claude APIï¼‰ã€‚ | `analise.py` |
| **å¤šäººç‰©è¯†åˆ«ä¸Žè¿½è¸ª** | åŸºäºŽ MediaPipe äººè„¸æ£€æµ‹ä¸ŽæŒç»­è¿½è¸ªï¼Œå‡†ç¡®åŒºåˆ†å•äººç‰¹å†™ä¸ŽåŒæ¡†åŒäººå¯¹è¯åœºæ™¯ã€‚ | `rostos.py`, `tracking.py` |
| **å®‰å…¨ 9:16 æž„å›¾ä¸å˜é‡** | **ç»ä¸è£åˆ‡ä¸»ä½“äººç‰©ï¼š** ä¼˜å…ˆåœ¨ FFmpeg `crop` æ»¤é•œä¸­æ‰§è¡Œ EMA å¹³æ»‘äººè„¸è·Ÿéšï¼ŒåŒäººå¯¹è¯è‡ªåŠ¨ä¸Šä¸‹åˆ†å±ï¼Œæ— å®‰å…¨è£åˆ‡æ—¶å›žé€€å®‰å…¨å…¨ç”»å¹…ã€‚ | `enquadramento.py`, `reframe.py` |
| **æ–­ç‚¹ç»­ä¼ æ£€æŸ¥ç‚¹** | æŒä¹…åŒ–è½¬å½•ã€åˆ†æžã€äººç‰©ã€åˆ‡ç‰‡ä¸Žè¿›åº¦æ—¥å¿—ï¼Œä»»ä½•æ„å¤–ä¸­æ–­åŽå‡å¯æ— ç¼æ¢å¤ã€‚ | `checkpoint.py`, `pipeline.py` |
| **å­—å¹•ä¸Ž Premiere å·¥ç¨‹** | ç”Ÿæˆç²¾å‡†åŒæ­¥çš„ ASS/SRT å­—å¹•ï¼Œå¹¶å¯¼å‡º Adobe Premiere Pro å…¼å®¹å·¥ç¨‹æ–‡ä»¶ã€‚ | `legendas.py`, `exportar_premiere.py` |
| **NVENC åŠ é€Ÿä¸Ž FFprobe è´¨æ£€** | NVIDIA NVENC ç¡¬ä»¶ç¼–ç  + å®‰å…¨ `libx264` å›žé€€ï¼Œæ¯ä¸ªå¯¼å‡º MP4 å‡å¼ºåˆ¶é€šè¿‡ `ffprobe` å®Œæ•´æ€§æ ¡éªŒã€‚ | `ffmpeg_utils.py` |
| **å†…ç½® Viralume Studio** | ä¸“å±žç«–å±å‰ªè¾‘å·¥ä½œå®¤ï¼Œæ”¯æŒ B-roll æ’ç”»è½¨ã€`.cube` LUTã€æ½®æµæŽ’ç‰ˆé¢„è®¾ã€éŸ³æ•ˆä¸Ž `-c copy` æ— æŸå¿«å‰ªã€‚ | `studio/` |

---

## æ¨¡å—åŒ–æž¶æž„ä¸Ž 7 é˜¶æ®µå¤„ç†ç®¡çº¿

![Viral Cutter Classic â€” æ¨¡å—åŒ–æž¶æž„ä¸Ž 7 é˜¶æ®µå¤„ç†ç®¡çº¿](docs/assets/showcase/zh/architecture-zh.png)

### ðŸ—ºï¸ äº¤äº’å¼ç³»ç»Ÿæž¶æž„å›¾ï¼ˆArchifyï¼‰

> ç‚¹å‡»ä¸‹æ–¹æŒ‰é’®åœ¨æµè§ˆå™¨ä¸­åœ¨çº¿æŽ¢ç´¢æ¯ä¸ªæ ¸å¿ƒæ¨¡å—ï¼ˆè‡ªç”±ç¼©æ”¾ã€èŠ‚ç‚¹æœç´¢ã€ç‚¹å‡»æŸ¥çœ‹è¯¦æƒ…å¡ç‰‡ã€äº®æš—åˆ‡æ¢åŠ `.svg` / `.excalidraw` å¯¼å‡ºï¼‰ï¼š
>
> [![ä½“éªŒäº¤äº’å¼æž¶æž„å›¾](https://img.shields.io/badge/ðŸ—ºï¸_ä½“éªŒäº¤äº’å¼æž¶æž„å›¾-Archify_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

[![Viral Cutter Classic äº¤äº’å¼æž¶æž„å›¾ (Archify)](docs/interactive/story.svg)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

**æ ¸å¿ƒæž¶æž„åŽŸåˆ™ï¼š** å‰ç«¯ç•Œé¢ï¼ˆ`interface.py`ï¼‰ä¸åšä»»ä½•ä¸šåŠ¡é€»è¾‘å†³ç­–ã€‚æ‰€æœ‰å¤„ç†çŽ¯èŠ‚å‡å°è£…åœ¨å„è‡ªç‹¬ç«‹çš„ Python æ¨¡å—ä¸­ï¼Œç”± `pipeline.py` ç»Ÿä¸€ç¼–æŽ’å¹¶ç”± `checkpoint.py` å†™å…¥çŠ¶æ€ï¼š

1. **å¯¼å…¥æˆ–ä¸‹è½½**æºè§†é¢‘ï¼ˆ`download_video.py`ï¼‰ã€‚
2. **æ£€æµ‹å‚ä¸Žè€…**å¹¶åˆ†ç¦»åŒæ¡†è¯´è¯äººï¼ˆ`rostos.py`ï¼‰ã€‚
3. **æŒ‡å®šæ ¸å¿ƒå…³æ³¨äººç‰©**ï¼ˆ`interface.py`ï¼‰ã€‚
4. **æœ¬åœ°è½¬å½•ä¸Žå†…å®¹åˆ†æž**ï¼ˆ`analise.py`ï¼‰ã€‚
5. **ç”Ÿæˆæ™ºèƒ½åˆ‡ç‰‡**ï¼Œå‰”é™¤é™éŸ³å¹¶ä¼˜åŒ–å¼€åœºé’©å­ï¼ˆ`cortes.py`ï¼‰ã€‚
6. **æ‰§è¡Œå®‰å…¨ 9:16 æž„å›¾ã€å­—å¹•åˆæˆä¸Ž NVENC / Premiere å¯¼å‡º**ï¼ˆ`enquadramento.py`, `legendas.py`, `ffmpeg_utils.py`, `exportar_premiere.py`ï¼‰ã€‚
7. **é€šè¿‡ FFprobe è‡ªåŠ¨æ ¡éªŒ**å¹¶äº¤ä»˜æˆç‰‡ï¼ˆ`test_report.md`ï¼‰ã€‚

---

## ç»è‡ªåŠ¨åŒ–æµ‹è¯•éªŒè¯çš„å¯é å·¥ç¨‹

![Viral Cutter Classic â€” ç»è‡ªåŠ¨åŒ–æµ‹è¯•éªŒè¯çš„å¯é å·¥ç¨‹](docs/assets/showcase/zh/tests-zh.png)

- **171 é¡¹ Pytest è‡ªåŠ¨åŒ–æµ‹è¯•ç”¨ä¾‹**åˆ†å¸ƒåœ¨ **18 ä¸ªæµ‹è¯•å¥—ä»¶**ä¸­ï¼Œæ¯æ¬¡æŽ¨é€æˆ–æäº¤ PR è‡³ `main` / `develop` å‡åœ¨ Windows CI è‡ªåŠ¨è¿è¡Œã€‚
- **17 / 17 é¡¹ FFprobe éªŒè¯åœºæ™¯å…¨éƒ¨é€šè¿‡**ï¼ˆ0 ä¸¥é‡æ•…éšœ â€” è¯¦è§ [test_report.md](test_report.md)ï¼‰ï¼šæ¶µç›–æ— éŸ³è½¨ B-rollã€ç¼ºå¤±å¿…éœ€éŸ³è½¨ã€ç©ºæ–‡ä»¶/æŸåæ–‡ä»¶ã€è¶…æ—¶å®¹é”™ã€`libx264` å›žé€€ã€ç‰¹æ•ˆå¤±è´¥æ—¶ä¿ç•™åŽŸç‰‡åŠå•æ¡å¤±è´¥ä¸é˜»æ–­æ•´æ‰¹ä»»åŠ¡ã€‚
- **å‡ ä½•å®‰å…¨ä¿éšœï¼š** 16:9 ç”»é¢è£ä¸º 9:16 æ—¶ä»…å åŽŸå®½åº¦çš„ 31.7%ï¼Œå¼•æ“Žé€šè¿‡åŸºäºŽçœŸå®žäººè„¸å¸§é‡é”šå®šçš„åŠ¨æ€è½¨è¿¹ï¼ˆ`_ajustar_segmentos_pelos_frames`ï¼‰ç¡®ä¿ä¸»ä½“äººç‰©æ°¸ä¸å‡ºç”»ã€‚

---

## çŽ¯å¢ƒè¦æ±‚ã€å®‰è£…ä¸Žæµ‹è¯•

### çŽ¯å¢ƒè¦æ±‚
- **Windows 10 åŠä»¥ä¸Š**ï¼ˆ64 ä½ï¼‰â€” æ¬¢è¿Žè´¡çŒ® Linux/macOS æ”¯æŒã€‚
- **Python 3.11**ã€‚
- å·²å°† **FFmpeg ä¸Ž FFprobe** åŠ å…¥ `PATH`ã€‚
- *å¯é€‰ï¼š* NVIDIA æ˜¾å¡ï¼ˆå¯ç”¨ NVENC ç¡¬ä»¶åŠ é€Ÿï¼‰ã€‚
- *å¯é€‰ï¼š* `ANTHROPIC_API_KEY`ï¼ˆå¯ç”¨ Claude è¾…åŠ©é«˜å…‰æŒ‘é€‰ï¼‰ã€‚

### å®‰è£…ä¸Žå¯åŠ¨

```powershell
python -m venv venv311
.\venv311\Scripts\Activate.ps1
pip install -r requirements-lock.txt
python interface.py
```

### è¿è¡Œå®Œæ•´æµ‹è¯•å¥—ä»¶

```powershell
.\venv311\Scripts\python.exe -m pytest tests -q
```

---

## ä»“åº“ç›®å½•ç»“æž„

| è·¯å¾„ | èŒè´£è¯´æ˜Ž |
|---|---|
| `app_desktop.py`, `interface.py`, `gui_app.py` | æœ¬åœ°æ¡Œé¢å¯åŠ¨å™¨ä¸Ž Gradio äº¤äº’ç•Œé¢ã€‚ |
| `pipeline.py`, `CoreEngine.py`, `checkpoint.py` | 7 é˜¶æ®µç®¡çº¿æ€»æŽ§ã€æ ¸å¿ƒå¼•æ“Žä¸Žæ–­ç‚¹çŠ¶æ€ç®¡ç†ã€‚ |
| `analise.py`, `cortes.py`, `smart_cut.py` | æœ¬åœ° Whisper è½¬å½•ã€å†…å®¹åˆ†æžä¸Žæ™ºèƒ½åˆ‡åˆ†ã€‚ |
| `rostos.py`, `tracking.py`, `enquadramento.py`, `reframe.py` | MediaPipe äººè„¸è¯†åˆ«ã€æŒç»­è¿½è¸ªä¸Žå®‰å…¨ 9:16 æž„å›¾ã€‚ |
| `legendas.py`, `musica.py`, `ffmpeg_utils.py`, `exportar_premiere.py` | ASS/SRT å­—å¹•ã€éŸ³é¢‘ã€FFmpeg/NVENC ç¼–ç ä¸Ž Premiere å¯¼å‡ºã€‚ |
| `studio/` | **Viralume Studio** â€” æ”¯æŒ B-rollã€`.cube` LUTã€éŸ³æ•ˆä¸Žæ— æŸå¿«å‰ªçš„ç«–å±ç¼–è¾‘å™¨ã€‚ |
| `tests/` | 18 ä¸ªæµ‹è¯•æ¨¡å—ã€171 é¡¹è‡ªåŠ¨åŒ–æµ‹è¯•ï¼ˆå« FFprobe æ ¡éªŒçŸ©é˜µä¸Žå®‰å…¨æž„å›¾æµ‹è¯•ï¼‰ã€‚ |
| `docs/` | æŠ€æœ¯æ–‡æ¡£ã€æ£€æŸ¥ç‚¹è®°å½•ã€æ¼”ç¤ºèµ„æ–™ä¸Žè§†è§‰å±•ç¤ºç´ æï¼ˆ`docs/assets/`ï¼‰ã€‚ |

---

## è´¡çŒ®ã€ä½œè€…ä¸Žå¼€æºåè®®

- æ¬¢è¿Žé€šè¿‡ Issue ä¸Žé¢å‘ `develop` åˆ†æ”¯çš„ Pull Request å‚ä¸Žè´¡çŒ®ï¼ˆä¿®æ”¹æž„å›¾é€»è¾‘éœ€åŒæ­¥æ›´æ–° `tests/test_enquadramento_seguro.py`ï¼‰ã€‚è¯¦è§ [CONTRIBUTING.md](CONTRIBUTING.md)ã€‚
- **å½“å‰ç‰ˆæœ¬ï¼š** `v2.3.2` Â· å§Šå¦¹é¡¹ç›®ï¼š[fast-clipper](https://github.com/theobarros22/fast-clipper)
- **ä½œè€…ï¼š** Theo Barros â€” [github.com/theobarros22](https://github.com/theobarros22) Â· [vollare.ia.br](https://vollare.ia.br)
- **å¼€æºåè®®ï¼š** **GNU Affero General Public License v3.0 (AGPL-3.0)**ï¼ˆ[`LICENSE`](LICENSE)ï¼‰ã€‚
