# 🍯 Honeycomb OS (AutoAI)

**Local-first AI Orchestration & Terminal Development Platform**

Honeycomb OS is a cross-platform terminal platform centered on local Ollama models, providing low-latency single-model chat (DIRECT) as well as multi-role development workflows (DEV) and `/agent` autonomous orchestration for planning, implementation, and adversarial review.

> **Usage Notice**: This is a development preview (**Pre-release**) and **does not guarantee reliable unattended delivery**. Even the author currently recommends using it only in isolated test workspaces with manual review—do not attach it directly to primary repositories or production environments.

<!-- 圖片置中 -->
<p align="center">
  <img src="./picture/Honeycomblogo.png" width="600" alt="Banner">
  <img src="./picture/BANNER02_Beta1.0_screenshot_%202026-12-08%200133271.png" width="600" alt="Banner">
</p>

---

# 🚧 Development Log

**Status: Beta 1.0.2 (Pre-release)**

Local Ollama connectivity, interactive terminal, model discovery, DIRECT/DEV/PLAN modes, and `/agent` autonomous orchestration are implemented. Beta 1.0.2 adds P0 evidence-driven self-repair, P1 structured project memory and team routing, P2 authorized live-data checks, an OpenAI-compatible adapter (including LocModel settings, disabled by default), `AIRuntime` resource scheduling with a default-disabled parallel probe, and cross-platform launchers (`start.py`, `.bat`, `.sh`, `.command`). Currently hardening: repeated unattended delivery stability, test coverage for new P0–P2 paths, and full end-to-end verification across platforms and GPU backends.

**⚠️ Current Beta Limitations**

- Not a production-ready release or guaranteed unattended-delivery system; exit code `0` alone does not prove delivery completion.
- Remote AI, cloud providers, LocModel, and parallel execution are disabled by default; `--local-only` restricts AI providers rather than authorized web queries, and live LocModel / multi-model parallel probes are not yet field-verified.
- Live search results are unverified external evidence (no auto-booking or purchasing), and real-network weather/flight checks still need end-to-end validation.
- `AIRuntime` provides admission control and RAM budgets rather than VRAM allocation or OOM guarantees; `keep_alive` alone does not guarantee full model unload, and Ollama auto-updates or restarts can interrupt connections.
- Human-in-the-loop interruption, `--acceptance-script` execution (non-sandboxed; run only trusted scripts), and Git rollback in dirty working trees or `--no-git` still require caution.
- Full end-to-end coverage for every OS and GPU/offload backend is incomplete; `core.web_entry` is omitted in this build, and no `LICENSE` file is declared yet.

- **History**: Previous release is [Beta 1.0](https://github.com/Err0x404/Honeycomb_OS_AutoAI/releases/tag/Beta_1.0) (legacy limitations and notes are kept on that release page rather than duplicated here).

---

## ⬇️ Download

- GitHub Releases: <https://github.com/Err0x404/Honeycomb_OS_AutoAI/releases>
- For full release notes and checksum verification, see `GITHUB_RELEASE.md` and `README.md` inside the release package (verify SHA-256 before extracting).

---

## 🌟 What It Provides

- **Real Ollama Communication**: Discovers local models via `/api/tags` and runs inference via `/api/chat`.
- **Modes & `/agent`**: Supports `direct`/`chat`, `dev`/`plan`, and `/agent` autonomous workflows with `<PROJECT_NAME>_Memory.md`.
- **P0 Self-Repair**: Structured failure evidence, duplicate-failure and no-op edit detection, `best_snapshot`, and regression rollbacks.
- **P1 Project Memory & Routing**: Goal / Current State / Remaining Work / Next Steps structure, cross-workspace model rankings, and pre-delivery checks.
- **P2 Extensions & Safe Defaults**: Authorized live lookups with freshness checks, OpenAI-compatible/LocModel adapter, `AIRuntime` scheduling, and default-disabled parallel probe; remote AI and parallel execution are off by default.
- **Cross-Platform & Encoding Guards**: Windows, macOS, and Linux launchers plus UTF-8 and `pathlib` handling.

---

## 🏗️ Architecture

```text
User
  │
  ▼
start.py ──► main.py (Interactive Terminal, Startup Lobby, Commands)
  │
  ├── DIRECT ──► Selected Ollama Model ──► Direct Response
  │
  ├── DEV/PLAN ► Brain/Planner ──► Executor ──► Reviewer (Bounded Rewrite Loop)
  │
  └── /agent ──► Project Memory & Routing ──► Build/Test/Repair ──► Delivery Check & Final Review

```

*Honeycomb OS manages the interface, routing, handoffs, state, and safeguards; Ollama handles actual model loading and inference.*

---

## ⚙️ Requirements

* Python 3.9 or later (verified with Python 3.11 on this build).
* Ollama installed and running locally with at least one available model.
* Windows, macOS, or Linux; runtime dependencies are listed in `requirements.txt`, and dev dependencies in `requirements-dev.txt`.

---

## 🚀 Installation & Startup

### Windows PowerShell

```powershell
ollama serve
Set-Location .\Beta1.0.2
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

```

### macOS / Linux

```bash
ollama serve
cd Beta1.0.2
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

```

Verify local roster: `http://127.0.0.1:11434/api/tags`

If no models are installed yet, pull one first (for example: `ollama pull qwen3-14b-ctx16k:latest`).

### Start the Platform

```bash
python -u start.py

```

(Windows users can also double-click `Honeycomb_OS.bat`; macOS/Linux users can use `./Honeycomb_OS.sh` or `Honeycomb_OS.command`.)

First launch checks hardware and Ollama status, selects UI language, handles `.trash`, selects model and workspace, configures file permissions, and opens the interactive prompt.

---

## 🕹️ Modes & Useful Commands

* `/help`: Show command list
* `/models`: View or select local models
* `/model <name|auto>`: Switch active model
* `/mode <direct|dev|plan|chat>`: Switch execution mode
* `/multiline`: Enter multi-line task (end with `/end`)
* `/lang`: Switch UI language
* `/compile <file>`: Compile a specified Python file
* `/agent <task>`: Launch unattended development workflow
* `/cancel`: Cancel pending confirmation
* `exit` / `quit`: Exit the platform

---

## ⚙️ Model & Parameter Configuration

Edit `model_settings.json` to match your installed models (watch `active_provider`, `key_env`, and default-disabled remote/parallel flags):

```json
{
  "active_provider": "ollama",
  "planner": "qwen3-14b-ctx16k:latest",
  "code": "qwen3-14b-ctx16k:latest",
  "reviewer": "deepseek-coder:6.7b"
}

```

Common inference parameters include `num_predict`, stop sequences, and `keep_alive`; actual GPU offload depends on Ollama backend, drivers, VRAM, and the model.

---

## 🐞 Debugging & Testing

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m tools.parallel_probe

```

---
## 🔒 Security and Privacy

Honeycomb OS is local-first. Do not commit API keys, `.env` files, session history (`session.json`), generated artifacts, logs, or private model data. Configure cloud credentials only through environment variables such as `OPENAI_API_KEY`.

## 📜 License & Attribution

This project is released under a permissive open-source spirit, allowing the following:

1. **Commercial Use & Closed-Source Integration**: You may integrate this code into commercial products or closed-source projects.
2. **Modification & Redistribution**: You may freely modify and redistribute the code.
3. **Private Use**: You may freely deploy and use it internally.

> ⚠️ **Mandatory Condition (Attribution)**  
> For any commercial use, modification, distribution, or private use, you **MUST** explicitly state the original source in any copies or derivative works.
> - Example Format: `This project is based in part or in whole on the open-source [Honeycomb OS](https://github.com/Err0x404/Honeycomb_OS_AutoAI) project.`

### Disclaimer

This software is provided `"as is"`, without warranty of any kind, express or implied (including but not limited to the warranties of merchantability, fitness for a particular purpose). The original author is not liable for any direct or indirect damages arising from the use of this software, and no patent license is granted.

## 🔗 Original Repository

- [https://github.com/Err0x404/Honeycomb_OS_AutoAI](https://github.com/Err0x404/Honeycomb_OS_AutoAI)
---

## 🔗 Original Repository

---

## 📸 Screenshots & Demos

*Early-stage screenshots for UI reference; check Beta 1.0.2 docs for current behavior:*

Mathematical calculations in different languages

## English-language formula for calculating Pi
<!-- 圖片置中 -->
<p align="center">
  <img src="./picture/EN_screenshot_2026-12-08%20003900.png" width="600" alt="Banner">
</p>

## Japanese-Language Multiplication Table
<!-- 圖片置中 -->
<p align="center">
  <img src="./picture/JP_screenshot_%202026-12-08%20010024.png" width="600" alt="Banner">
</p>

## Korean Language Game Program Design

<p align="center">
  <img src="./picture/KOR_Beta1.0_screenshot_%202026-12-08%20012456.png" width="600" alt="Banner">
</p>
---
