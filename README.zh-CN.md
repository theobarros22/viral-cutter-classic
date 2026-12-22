<div align="center">

<img src="docs/assets/branding/viral-cutter-logo.png" alt="Viral Cutter Classic — 官方标志" width="180" />

# Viral Cutter Classic

[🇧🇷 Português](README.md) · [🇺🇸 English](README.en.md) · **🇨🇳 简体中文**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Release: 2.3.2](https://img.shields.io/badge/release-v2.3.2-ff3b5c.svg)

</div>

![Viral Cutter Classic — 长视频与播客 本地一键切 9:16](docs/assets/showcase/zh/hero-zh.png)

---

**将长视频、播客与访谈完全在本地电脑上转化为适用于 Shorts、Reels 与 TikTok 的 9:16 竖屏短视频。**

市面上大多数切片工具都是付费云端 SaaS，需要将原始素材上传至第三方服务器。**Viral Cutter Classic** 坚持 100% 本地运行：素材永不离开你的电脑，Whisper 语音转录在本地硬件执行，并自动调用 **NVIDIA GPU (NVENC)** 硬件加速（同时提供安全的 CPU 自动回退）。

> 📚 延伸文档 (PT)：[LEIA-ME.md](LEIA-ME.md) · [开发者指南](PARA-DESENVOLVEDORES.md) · [Viralume Studio](studio/README.md) · [FFprobe 测试报告](test_report.md) · [演示资料包](docs/presentation/)

---

## 核心引擎如何重构你的视频

![Viral Cutter Classic — 核心引擎如何重构你的视频](docs/assets/showcase/zh/features-zh.png)

| 核心能力 | 技术实现 | 对应模块 |
|---|---|---|
| **本地导入与 YouTube 下载** | 支持本地长视频导入及已授权 YouTube 视频下载（`yt-dlp`）。 | `download_video.py` |
| **本地转录与高光识别** | 本地 Whisper / faster-whisper 语音转录，结合内容分析精准定位高光片段（可选接入 Claude API）。 | `analise.py` |
| **多人物识别与追踪** | 基于 MediaPipe 人脸检测与持续追踪，准确区分单人特写与同框双人对话场景。 | `rostos.py`, `tracking.py` |
| **安全 9:16 构图不变量** | **绝不裁切主体人物：** 优先在 FFmpeg `crop` 滤镜中执行 EMA 平滑人脸跟随，双人对话自动上下分屏，无安全裁切时回退安全全画幅。 | `enquadramento.py`, `reframe.py` |
| **断点续传检查点** | 持久化转录、分析、人物、切片与进度日志，任何意外中断后均可无缝恢复。 | `checkpoint.py`, `pipeline.py` |
| **字幕与 Premiere 工程** | 生成精准同步的 ASS/SRT 字幕，并导出 Adobe Premiere Pro 兼容工程文件。 | `legendas.py`, `exportar_premiere.py` |
| **NVENC 加速与 FFprobe 质检** | NVIDIA NVENC 硬件编码 + 安全 `libx264` 回退，每个导出 MP4 均强制通过 `ffprobe` 完整性校验。 | `ffmpeg_utils.py` |
| **内置 Viralume Studio** | 专属竖屏剪辑工作室，支持 B-roll 插画轨、`.cube` LUT、潮流排版预设、音效与 `-c copy` 无损快剪。 | `studio/` |

---

## 模块化架构与 7 阶段处理管线

![Viral Cutter Classic — 模块化架构与 7 阶段处理管线](docs/assets/showcase/zh/architecture-zh.png)

### 🗺️ 交互式系统架构图（Archify）

> 点击下方按钮在浏览器中在线探索每个核心模块（自由缩放、节点搜索、点击查看详情卡片、亮暗切换及 `.svg` / `.excalidraw` 导出）：
>
> [![体验交互式架构图](https://img.shields.io/badge/🗺️_体验交互式架构图-Archify_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

[![Viral Cutter Classic 交互式架构图 (Archify)](docs/interactive/story.svg)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

### 📊 工程质量与自动化测试动态遥测（affectUI）

> [![体验交互式遥测图](https://img.shields.io/badge/📊_体验交互式遥测图-affectUI_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/telemetry.html)

[![实测工程质量遥测 — 171 项测试与 17/17 FFprobe 全通过](docs/assets/showcase/viral-cutter-telemetry.gif)](https://theobarros22.github.io/viral-cutter-classic/interactive/telemetry.html)

**核心架构原则：** 前端界面（`interface.py`）不做任何业务逻辑决策。所有处理环节均封装在各自独立的 Python 模块中，由 `pipeline.py` 统一编排并由 `checkpoint.py` 写入状态：

1. **导入或下载**源视频（`download_video.py`）。
2. **检测参与者**并分离同框说话人（`rostos.py`）。
3. **指定核心关注人物**（`interface.py`）。
4. **本地转录与内容分析**（`analise.py`）。
5. **生成智能切片**，剔除静音并优化开场钩子（`cortes.py`）。
6. **执行安全 9:16 构图、字幕合成与 NVENC / Premiere 导出**（`enquadramento.py`, `legendas.py`, `ffmpeg_utils.py`, `exportar_premiere.py`）。
7. **通过 FFprobe 自动校验**并交付成片（`test_report.md`）。

---

## 经自动化测试验证的可靠工程

![Viral Cutter Classic — 经自动化测试验证的可靠工程](docs/assets/showcase/zh/tests-zh.png)

- **171 项 Pytest 自动化测试用例**分布在 **18 个测试套件**中，每次推送或提交 PR 至 `main` / `develop` 均在 Windows CI 自动运行。
- **17 / 17 项 FFprobe 验证场景全部通过**（0 严重故障 — 详见 [test_report.md](test_report.md)）：涵盖无音轨 B-roll、缺失必需音轨、空文件/损坏文件、超时容错、`libx264` 回退、特效失败时保留原片及单条失败不阻断整批任务。
- **几何安全保障：** 16:9 画面裁为 9:16 时仅占原宽度的 31.7%，引擎通过基于真实人脸帧重锚定的动态轨迹（`_ajustar_segmentos_pelos_frames`）确保主体人物永不出画。

---

## 环境要求、安装与测试

### 环境要求
- **Windows 10 及以上**（64 位）— 欢迎贡献 Linux/macOS 支持。
- **Python 3.11**。
- 已将 **FFmpeg 与 FFprobe** 加入 `PATH`。
- *可选：* NVIDIA 显卡（启用 NVENC 硬件加速）。
- *可选：* `ANTHROPIC_API_KEY`（启用 Claude 辅助高光挑选）。

### 安装与启动

```powershell
python -m venv venv311
.\venv311\Scripts\Activate.ps1
pip install -r requirements-lock.txt
python interface.py
```

### 运行完整测试套件

```powershell
.\venv311\Scripts\python.exe -m pytest tests -q
```

---

## 仓库目录结构

| 路径 | 职责说明 |
|---|---|
| `app_desktop.py`, `interface.py`, `gui_app.py` | 本地桌面启动器与 Gradio 交互界面。 |
| `pipeline.py`, `CoreEngine.py`, `checkpoint.py` | 7 阶段管线总控、核心引擎与断点状态管理。 |
| `analise.py`, `cortes.py`, `smart_cut.py` | 本地 Whisper 转录、内容分析与智能切分。 |
| `rostos.py`, `tracking.py`, `enquadramento.py`, `reframe.py` | MediaPipe 人脸识别、持续追踪与安全 9:16 构图。 |
| `legendas.py`, `musica.py`, `ffmpeg_utils.py`, `exportar_premiere.py` | ASS/SRT 字幕、音频、FFmpeg/NVENC 编码与 Premiere 导出。 |
| `studio/` | **Viralume Studio** — 支持 B-roll、`.cube` LUT、音效与无损快剪的竖屏编辑器。 |
| `tests/` | 18 个测试模块、171 项自动化测试（含 FFprobe 校验矩阵与安全构图测试）。 |
| `docs/` | 技术文档、检查点记录、演示资料与视觉展示素材（`docs/assets/`）。 |

---

## 贡献、作者与开源协议

- 欢迎通过 Issue 与面向 `develop` 分支的 Pull Request 参与贡献（修改构图逻辑需同步更新 `tests/test_enquadramento_seguro.py`）。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
- **当前版本：** `v2.3.2` · 姊妹项目：[fast-clipper](https://github.com/theobarros22/fast-clipper)
- **作者：** Theo Barros — [github.com/theobarros22](https://github.com/theobarros22) · [vollare.ia.br](https://vollare.ia.br)
- **开源协议：** **GNU Affero General Public License v3.0 (AGPL-3.0)**（[`LICENSE`](LICENSE)）。
