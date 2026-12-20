<div align="center">

<img src="docs/assets/branding/viral-cutter-logo.png" alt="Viral Cutter Classic — Logo Oficial" width="180" />

# Viral Cutter Classic

**🇧🇷 Português** · [🇺🇸 English](README.en.md) · [🇨🇳 简体中文](README.zh-CN.md)

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Release: 2.3.2](https://img.shields.io/badge/release-v2.3.2-ff3b5c.svg)

</div>

![Viral Cutter Classic — De Podcasts Longos a Clipes 9:16 Locais](docs/assets/showcase/pt/hero-pt.png)

---

**Viral Cutter Classic** transforma vídeos longos, podcasts e entrevistas em clipes verticais **9:16** prontos para Shorts, Reels e TikTok — **100% rodando no seu próprio computador**.

A maioria das ferramentas de corte viral é SaaS pago na nuvem que exige o upload dos seus vídeos brutos para servidores de terceiros. O **Viral Cutter Classic** roda localmente: seu vídeo nunca sai da sua máquina, a transcrição Whisper roda no seu hardware e a exportação aproveita sua **GPU NVIDIA (NVENC)** com fallback seguro em CPU.

> 📚 Documentação complementar: [LEIA-ME.md](LEIA-ME.md) · [Guia para Desenvolvedores](PARA-DESENVOLVEDORES.md) · [Viralume Studio](studio/README.md) · [Relatório de Testes FFprobe](test_report.md) · [Pacote de Apresentação](docs/presentation/)

---

## Como o motor transforma seu vídeo

![Viral Cutter Classic — Como o Motor Transforma Seu Vídeo](docs/assets/showcase/pt/features-pt.png)

| Capacidade | Detalhes técnicos | Módulo |
|---|---|---|
| **Ingestão Local & YouTube** | Importa vídeos locais e baixa vídeos autorizados do YouTube via `yt-dlp`. | `download_video.py` |
| **Transcrição & Análise IA** | Transcreve localmente com Whisper / faster-whisper e identifica os momentos mais fortes (com suporte opcional à API do Claude). | `analise.py` |
| **Detecção de Participantes** | Detecção facial MediaPipe + tracking contínuo separa quem fala sozinho e quem conversa no mesmo quadro. | `rostos.py`, `tracking.py` |
| **Invariante de Enquadramento Seguro** | **Nunca exporta uma pessoa cortada:** 1º crop dinâmico 9:16 seguindo o rosto (média exponencial EMA + limite de velocidade no filtro `crop` do FFmpeg), 2º tela dividida para 2 falantes, 3º quadro aberto seguro. | `enquadramento.py`, `reframe.py` |
| **Checkpoints & Retomada** | Persiste transcrição, análise, participantes, cortes, progresso e erros em disco para retomar após qualquer interrupção. | `checkpoint.py`, `pipeline.py` |
| **Legendas & Adobe Premiere** | Gera legendas ASS/SRT sincronizadas e exporta arquivos compatíveis com Adobe Premiere Pro. | `legendas.py`, `exportar_premiere.py` |
| **NVENC GPU + Validação FFprobe** | Codificação acelerada por hardware NVIDIA NVENC com fallback seguro em `libx264` e validação obrigatória de cada MP4 via `ffprobe`. | `ffmpeg_utils.py` |
| **Viralume Studio Embutido** | Editor vertical dedicado com inserts de B-roll, suporte a LUT `.cube`, presets editoriais, SFX e corte rápido sem recodificar (`-c copy`). | `studio/` |

---

## Arquitetura modular & fluxo em 7 etapas

![Viral Cutter Classic — Arquitetura Modular e Fluxo em 7 Etapas](docs/assets/showcase/pt/architecture-pt.png)

### 🗺️ Diagrama Interativo da Arquitetura (Archify)

> Explore cada módulo do motor ao vivo no navegador (zoom, busca, *Semantic Passport* clicável em cada nó, tema claro/escuro e exportação `.svg` / `.excalidraw`):
>
> [![Explorar Arquitetura Interativa](https://img.shields.io/badge/🗺️_Explorar_Arquitetura_Interativa-Archify_Live-FF3B5C?style=for-the-badge)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

[![Arquitetura Interativa do Viral Cutter Classic (Archify)](docs/interactive/architecture.svg)](https://theobarros22.github.io/viral-cutter-classic/interactive/architecture.html)

**Regra de ouro da arquitetura:** a interface (`interface.py`) não decide nada. Todo comportamento vive no módulo isolado da sua etapa, orquestrado por `pipeline.py` com estado persistente em `checkpoint.py`:

1. **Importar ou baixar** o vídeo de origem (`download_video.py`).
2. **Detectar participantes** e identificar rostos distintos (`rostos.py`).
3. **Escolher pessoas prioritárias** na interface (`interface.py`).
4. **Transcrever e analisar** o conteúdo com Whisper / IA (`analise.py`).
5. **Gerar os cortes** removendo silêncios e ajustando o gancho (`cortes.py`).
6. **Aplicar enquadramento seguro 9:16, legendas e exportação NVENC/Premiere** (`enquadramento.py`, `legendas.py`, `ffmpeg_utils.py`, `exportar_premiere.py`).
7. **Validar via FFprobe** e revisar os resultados (`test_report.md`).

---

## Engenharia validada por testes automatizados

![Viral Cutter Classic — Engenharia Validada por Testes Automatizados](docs/assets/showcase/pt/tests-pt.png)

- **171 casos de teste automatizados** distribuídos em **18 arquivos de teste** (`pytest`), executados em CI no Windows a cada push e Pull Request para `main` e `develop`.
- **17 / 17 cenários de validação FFprobe aprovados** (0 falhas críticas — veja [test_report.md](test_report.md)): cobre MP4 sem áudio, arquivo vazio/corrompido, timeout, fallback `libx264`, preservação do clipe original quando efeito viral falha e cancelamento antes do retry.
- **Invariante geométrica comprovada:** em 9:16 sobre fonte 16:9, apenas 31,7% da largura cabe no quadro — o rastreamento dinâmico reancorado nos rostos reais (`_ajustar_segmentos_pelos_frames`) garante que nenhum clipe saia com o participante principal cortado.

---

## Requisitos, instalação e execução

### Requisitos
- **Windows 10 ou superior** (64-bit) — contribuições para Linux/macOS são bem-vindas.
- **Python 3.11**.
- **FFmpeg e FFprobe** no `PATH`.
- *Opcional:* GPU NVIDIA para aceleração NVENC.
- *Opcional:* `ANTHROPIC_API_KEY` para seleção de momentos assistida pelo Claude.

### Instalação rápida

```powershell
python -m venv venv311
.\venv311\Scripts\Activate.ps1
pip install -r requirements-lock.txt
python interface.py
```

Ou use os atalhos prontos no Windows: `PREPARAR_AMBIENTE.bat` e `iniciar.bat`.

### Rodar a suíte completa de testes

```powershell
.\venv311\Scripts\python.exe -m pytest tests -q
```

> ⚠️ Use sempre `pytest` (veja [PARA-DESENVOLVEDORES.md](PARA-DESENVOLVEDORES.md)): rodar `unittest discover` ignora testes baseados em fixtures pytest.

---

## Organização do repositório

| Caminho | Papel |
|---|---|
| `app_desktop.py`, `interface.py`, `gui_app.py` | Aplicativo desktop local e interface Gradio. |
| `pipeline.py`, `CoreEngine.py`, `checkpoint.py` | Orquestração das 7 etapas, motor central e retomada por estado. |
| `analise.py`, `cortes.py`, `smart_cut.py` | Transcrição Whisper, análise de conteúdo e corte inteligente. |
| `rostos.py`, `tracking.py`, `enquadramento.py`, `reframe.py` | Detecção facial MediaPipe, rastreamento e enquadramento seguro 9:16. |
| `legendas.py`, `musica.py`, `ffmpeg_utils.py`, `exportar_premiere.py` | Legendas ASS/SRT, áudio, render FFmpeg/NVENC e exportação Premiere. |
| `studio/` | **Viralume Studio** — editor vertical com B-roll, LUT `.cube`, SFX e Quick Cut. |
| `tests/` | 18 suítes com 171 testes automatizados (incluindo matriz FFprobe e enquadramento seguro). |
| `docs/` | Documentação, checkpoints, apresentações e assets visuais (`docs/assets/`). |

---

## Como contribuir

1. Abra uma issue descrevendo o problema ou proposta.
2. Crie uma branch a partir de `develop`.
3. Mantenha a mudança pequena, documentada e testada (`tests/test_enquadramento_seguro.py` para alterações de enquadramento).
4. Execute `pytest tests -q`.
5. Abra um Pull Request para `develop`.

Nunca faça commit de vídeos privados, chaves de API, caminhos pessoais ou dados de clientes. Veja [CONTRIBUTING.md](CONTRIBUTING.md).

## Status, autor e licença

- **Versão atual:** `v2.3.2` em desenvolvimento ativo · Projeto irmão: [fast-clipper](https://github.com/theobarros22/fast-clipper)
- **Autor:** Theo Barros — [github.com/theobarros22](https://github.com/theobarros22) · [vollare.ia.br](https://vollare.ia.br)
- **Licença:** **GNU Affero General Public License v3.0 (AGPL-3.0)** ([`LICENSE`](LICENSE)).
