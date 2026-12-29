<div align="center">

<img src="docs/assets/branding/viral-cutter-logo.png" alt="Viral Cutter Classic â€” Logo Oficial" width="180" />

# Viral Cutter Classic

**ðŸ‡§ðŸ‡· PortuguÃªs** Â· [ðŸ‡ºðŸ‡¸ English](README.en.md) Â· [ðŸ‡¨ðŸ‡³ ç®€ä½“ä¸­æ–‡](README.zh-CN.md)

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Release: 2.3.2](https://img.shields.io/badge/release-v2.3.2-ff3b5c.svg)

</div>

> **Maintained by Thione Barros since Oct 2026.** 117 commits, release v2.3.2, docs in Portuguese, English and Chinese. Issues get a reply in about a week. Contributions welcome — see CONTRIBUTING.md.

![Viral Cutter Classic â€” De Podcasts Longos a Clipes 9:16 Locais](docs/assets/showcase/pt/hero-pt.png)

### ðŸŽ¬ ApresentaÃ§Ã£o Animada do Projeto

![ApresentaÃ§Ã£o Animada â€” Viral Cutter Classic](docs/assets/showcase/viral-cutter-presentation.gif)

---

**Viral Cutter Classic** transforma vÃ­deos longos, podcasts e entrevistas em clipes verticais **9:16** prontos para Shorts, Reels e TikTok â€” **100% rodando no seu prÃ³prio computador**.

A maioria das ferramentas de corte viral Ã© SaaS pago na nuvem que exige o upload dos seus vÃ­deos brutos para servidores de terceiros. O **Viral Cutter Classic** roda localmente: seu vÃ­deo nunca sai da sua mÃ¡quina, a transcriÃ§Ã£o Whisper roda no seu hardware e a exportaÃ§Ã£o aproveita sua **GPU NVIDIA (NVENC)** com fallback seguro em CPU.

> ðŸ“š DocumentaÃ§Ã£o complementar: [LEIA-ME.md](LEIA-ME.md) Â· [Guia para Desenvolvedores](PARA-DESENVOLVEDORES.md) Â· [Viralume Studio](studio/README.md) Â· [RelatÃ³rio de Testes FFprobe](test_report.md) Â· [Pacote de ApresentaÃ§Ã£o](docs/presentation/)

---

## Como o motor transforma seu vÃ­deo

![Viral Cutter Classic â€” Como o Motor Transforma Seu VÃ­deo](docs/assets/showcase/pt/features-pt.png)

| Capacidade | Detalhes tÃ©cnicos | MÃ³dulo |
|---|---|---|
| **IngestÃ£o Local & YouTube** | Importa vÃ­deos locais e baixa vÃ­deos autorizados do YouTube via `yt-dlp`. | `download_video.py` |
| **TranscriÃ§Ã£o & AnÃ¡lise IA** | Transcreve localmente com Whisper / faster-whisper e identifica os momentos mais fortes (com suporte opcional Ã  API do Claude). | `analise.py` |
| **DetecÃ§Ã£o de Participantes** | DetecÃ§Ã£o facial MediaPipe + tracking contÃ­nuo separa quem fala sozinho e quem conversa no mesmo quadro. | `rostos.py`, `tracking.py` |
| **Invariante de Enquadramento Seguro** | **Nunca exporta uma pessoa cortada:** 1Âº crop dinÃ¢mico 9:16 seguindo o rosto (mÃ©dia exponencial EMA + limite de velocidade no filtro `crop` do FFmpeg), 2Âº tela dividida para 2 falantes, 3Âº quadro aberto seguro. | `enquadramento.py`, `reframe.py` |
| **Checkpoints & Retomada** | Persiste transcriÃ§Ã£o, anÃ¡lise, participantes, cortes, progresso e erros em disco para retomar apÃ³s qualquer interrupÃ§Ã£o. | `checkpoint.py`, `pipeline.py` |
| **Legendas & Adobe Premiere** | Gera legendas ASS/SRT sincronizadas e exporta arquivos compatÃ­veis com Adobe Premiere Pro. | `legendas.py`, `exportar_premiere.py` |
| **NVENC GPU + ValidaÃ§Ã£o FFprobe** | CodificaÃ§Ã£o acelerada por hardware NVIDIA NVENC com fallback seguro em `libx264` e validaÃ§Ã£o obrigatÃ³ria de cada MP4 via `ffprobe`. | `ffmpeg_utils.py` |
| **Viralume Studio Embutido** | Editor vertical dedicado com inserts de B-roll, suporte a LUT `.cube`, presets editoriais, SFX e corte rÃ¡pido sem recodificar (`-c copy`). | `studio/` |

---

## Arquitetura modular & fluxo em 7 etapas

![Viral Cutter Classic â€” Arquitetura Modular e Fluxo em 7 Etapas](docs/assets/showcase/pt/architecture-pt.png)

### ðŸ—ºï¸ Diagrama Interativo da Arquitetura (Archify)

> Explore cada mÃ³dulo do motor ao vivo no navegador (zoom, busca, *Semantic Passport* clicÃ¡vel em cada nÃ³, tema claro/escuro e exportaÃ§Ã£o `.svg` / `.excalidraw`):
>
> [![Explorar Arquitetura Interativa](https://img.shields.io/badge/ðŸ—ºï¸_Explorar_Arquitetura_Interativa-Archify_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

[![Arquitetura Interativa do Viral Cutter Classic (Archify)](docs/interactive/story.svg)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

### 📊 Telemetria Animada de Engenharia & Testes (affectUI)

> [![Abrir Telemetria Interativa](https://img.shields.io/badge/📊_Abrir_Telemetria_Interativa-affectUI_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/telemetry.html)

[![Telemetria Verificada — 171 Testes & 17/17 FFprobe PASS](docs/assets/showcase/viral-cutter-telemetry.gif)](https://theobarros22.github.io/viral-cutter-classic/interactive/telemetry.html)

**Regra de ouro da arquitetura:** a interface (`interface.py`) nÃ£o decide nada. Todo comportamento vive no mÃ³dulo isolado da sua etapa, orquestrado por `pipeline.py` com estado persistente em `checkpoint.py`:

1. **Importar ou baixar** o vÃ­deo de origem (`download_video.py`).
2. **Detectar participantes** e identificar rostos distintos (`rostos.py`).
3. **Escolher pessoas prioritÃ¡rias** na interface (`interface.py`).
4. **Transcrever e analisar** o conteÃºdo com Whisper / IA (`analise.py`).
5. **Gerar os cortes** removendo silÃªncios e ajustando o gancho (`cortes.py`).
6. **Aplicar enquadramento seguro 9:16, legendas e exportaÃ§Ã£o NVENC/Premiere** (`enquadramento.py`, `legendas.py`, `ffmpeg_utils.py`, `exportar_premiere.py`).
7. **Validar via FFprobe** e revisar os resultados (`test_report.md`).

---

## Engenharia validada por testes automatizados

![Viral Cutter Classic â€” Engenharia Validada por Testes Automatizados](docs/assets/showcase/pt/tests-pt.png)

- **171 casos de teste automatizados** distribuÃ­dos em **18 arquivos de teste** (`pytest`), executados em CI no Windows a cada push e Pull Request para `main` e `develop`.
- **17 / 17 cenÃ¡rios de validaÃ§Ã£o FFprobe aprovados** (0 falhas crÃ­ticas â€” veja [test_report.md](test_report.md)): cobre MP4 sem Ã¡udio, arquivo vazio/corrompido, timeout, fallback `libx264`, preservaÃ§Ã£o do clipe original quando efeito viral falha e cancelamento antes do retry.
- **Invariante geomÃ©trica comprovada:** em 9:16 sobre fonte 16:9, apenas 31,7% da largura cabe no quadro â€” o rastreamento dinÃ¢mico reancorado nos rostos reais (`_ajustar_segmentos_pelos_frames`) garante que nenhum clipe saia com o participante principal cortado.

---

## Requisitos, instalaÃ§Ã£o e execuÃ§Ã£o

### Requisitos
- **Windows 10 ou superior** (64-bit) â€” contribuiÃ§Ãµes para Linux/macOS sÃ£o bem-vindas.
- **Python 3.11**.
- **FFmpeg e FFprobe** no `PATH`.
- *Opcional:* GPU NVIDIA para aceleraÃ§Ã£o NVENC.
- *Opcional:* `ANTHROPIC_API_KEY` para seleÃ§Ã£o de momentos assistida pelo Claude.

### InstalaÃ§Ã£o rÃ¡pida

```powershell
python -m venv venv311
.\venv311\Scripts\Activate.ps1
pip install -r requirements-lock.txt
python interface.py
```

Ou use os atalhos prontos no Windows: `PREPARAR_AMBIENTE.bat` e `iniciar.bat`.

### Rodar a suÃ­te completa de testes

```powershell
.\venv311\Scripts\python.exe -m pytest tests -q
```

> âš ï¸ Use sempre `pytest` (veja [PARA-DESENVOLVEDORES.md](PARA-DESENVOLVEDORES.md)): rodar `unittest discover` ignora testes baseados em fixtures pytest.

---

## OrganizaÃ§Ã£o do repositÃ³rio

| Caminho | Papel |
|---|---|
| `app_desktop.py`, `interface.py`, `gui_app.py` | Aplicativo desktop local e interface Gradio. |
| `pipeline.py`, `CoreEngine.py`, `checkpoint.py` | OrquestraÃ§Ã£o das 7 etapas, motor central e retomada por estado. |
| `analise.py`, `cortes.py`, `smart_cut.py` | TranscriÃ§Ã£o Whisper, anÃ¡lise de conteÃºdo e corte inteligente. |
| `rostos.py`, `tracking.py`, `enquadramento.py`, `reframe.py` | DetecÃ§Ã£o facial MediaPipe, rastreamento e enquadramento seguro 9:16. |
| `legendas.py`, `musica.py`, `ffmpeg_utils.py`, `exportar_premiere.py` | Legendas ASS/SRT, Ã¡udio, render FFmpeg/NVENC e exportaÃ§Ã£o Premiere. |
| `studio/` | **Viralume Studio** â€” editor vertical com B-roll, LUT `.cube`, SFX e Quick Cut. |
| `tests/` | 18 suÃ­tes com 171 testes automatizados (incluindo matriz FFprobe e enquadramento seguro). |
| `docs/` | DocumentaÃ§Ã£o, checkpoints, apresentaÃ§Ãµes e assets visuais (`docs/assets/`). |

---

## Como contribuir

1. Abra uma issue descrevendo o problema ou proposta.
2. Crie uma branch a partir de `develop`.
3. Mantenha a mudanÃ§a pequena, documentada e testada (`tests/test_enquadramento_seguro.py` para alteraÃ§Ãµes de enquadramento).
4. Execute `pytest tests -q`.
5. Abra um Pull Request para `develop`.

Nunca faÃ§a commit de vÃ­deos privados, chaves de API, caminhos pessoais ou dados de clientes. Veja [CONTRIBUTING.md](CONTRIBUTING.md).

## Status, autor e licenÃ§a

- **VersÃ£o atual:** `v2.3.2` em desenvolvimento ativo Â· Projeto irmÃ£o: [fast-clipper](https://github.com/theobarros22/fast-clipper)
- **Autor:** Theo Barros â€” [github.com/theobarros22](https://github.com/theobarros22) Â· [vollare.ia.br](https://vollare.ia.br)
- **LicenÃ§a:** **GNU Affero General Public License v3.0 (AGPL-3.0)** ([`LICENSE`](LICENSE)).
