# 🍯 Honeycomb OS (AutoAI)

**Local AI Orchestration Platform**

Honeycomb OS is a cross-platform terminal platform designed for local Ollama models. It provides a clean, high-speed single-model chat experience (DIRECT) by default, and an advanced multi-role development workflow (DEV) that enables AI to plan, implement, and perform adversarial reviews.
<!-- 圖片置中 -->
<p align="center">
  <img src="./picture/Honeycomblogo.png" width="600" alt="Banner">
  <img src="./picture/BANNER02_Beta1.0_screenshot_%202026-12-08%200133271.png" width="600" alt="Banner">
</p>

---

# 🚧  Development Log

**Status: Beta 1.0.2 (Pre-release):**

Local-first Ollama connection, interactive terminal, model discovery, DIRECT/DEV/PLAN modes, and `/agent` autonomous orchestration are implemented. Beta 1.0.2 adds P0 evidence-driven self-repair, P1 structured project memory and team routing, P2 authorized live-data checks, an OpenAI-compatible adapter (LocModel settings, default-disabled), `AIRuntime` resource scheduling with a default-disabled parallel probe, and cross-platform launchers (`start.py`, `.bat`, `.sh`, `.command`). Currently hardening: repeated unattended delivery stability, test coverage for new P0–P2 paths, and full end-to-end verification across all platforms and GPU backends.

**⚠️ Current Beta Limitations**

- Not a production or guaranteed unattended-delivery release; platform exit code `0` does not by itself prove delivery completion.
- Remote AI, cloud providers, LocModel, and parallel execution are disabled by default; `--local-only` restricts AI providers rather than authorized web queries, and live LocModel / multi-model parallel probes are not yet field-verified.
- Live search results are unverified external evidence (no auto-booking/purchase), and live weather/flight checks still need end-to-end real-network validation.
- `AIRuntime` provides admission control and RAM budgets rather than VRAM allocation or OOM guarantees; `keep_alive` alone does not guarantee full model unload, and Ollama auto-updates/restarts can interrupt connections.
- Human-in-the-loop interruption, `--acceptance-script` execution (non-sandboxed; run only trusted scripts), and Git rollback in dirty working trees or `--no-git` still require caution.
- Full end-to-end coverage for every OS and GPU/offload backend is incomplete; `core.web_entry` is omitted in this build, and no `LICENSE` file is declared yet.

**Status: Beta 1.0:**

The core Ollama connection, interactive terminal, model discovery, DIRECT mode, and DEV orchestration flow are implemented. Currently hardening: resource lifecycle control, complete human-in-the-loop interruption, and full end-to-end test coverage across all platforms.

**⚠️ Current Beta Limitations**

* The request semaphore serializes calls within one Orchestrator instance; it is not a system-wide lock across all Ollama clients.
* Full model unload verification is not guaranteed by `keep_alive` alone.
* Human-in-the-loop pause/stop input is still being hardened for all terminal environments.
* Git rollback must be used carefully in a dirty working tree and is disabled with `--no-git`.
* Cloud fallback is optional and remains disabled unless configured with an API key.
* Full end-to-end coverage for every platform and GPU backend is not yet complete.

---

## ⬇️ Download

* github releases
  
https://github.com/Err0x404/Honeycomb_OS_AutoAI/releases

---

## 🌟 What it provides

* **Real Ollama Communication**: Uses `/api/tags` to discover models and `/api/chat` for real inference.
* **DIRECT Mode**: High-speed single-model conversation without complex routing delays.
* **DEV Mode**: Complete handoff workflow: Brain/Planner → Executor → Reviewer.
* **Real Model Roster Validation**: Rejects invented model names; all selections must exist in the local Ollama roster.
* **JSON Decision Protocol**: The Brain assigns Executors and Reviewers via strict JSON formatting.
* **Adversarial Review**: The Reviewer provides feedback and triggers a bounded rewrite loop upon failure.
* **Single-Request Serialization**: Uses `Semaphore` to reduce local memory contention and OOM risks.
* **Highly Configurable**: Customizable Timeout, Retry, Stop sequences, and model `keep_alive` settings.
* **Cross-Platform Hardware Detection**: Supports Windows, Linux, and macOS.
* **Multilingual UI**: Defaults to English, with selectable multilingual messages.
* **UTF-8 & Pathlib**: Comprehensive cross-platform path handling and terminal encoding safeguards.
* **Cloud Fallback (Optional)**: Reserved OpenAI fallback mechanism (disabled by default, requires explicit environment variable configuration).

---

## 🏗️ Architecture

```text
User
  │
  ▼
main.py  ── Interactive Terminal, Startup Lobby, Commands
  │
  ├── DIRECT ──► Selected Ollama Model ──► Direct Response
  │
  └── DEV ──► Brain/Planner
                │ JSON Decision
                ▼
             Executor
                │ Code / Diff
                ▼
             Reviewer
                │ PASS or FAIL Feedback
                └── Bounded Rewrite Loop

```

*Honeycomb OS manages the interface, routing, role handoff, state, and safeguards. Ollama performs the actual model loading and inference.*

---

## ⚙️ Requirements

* Python 3.10 or newer.
* Ollama installed and running locally.
* At least one chat-capable Ollama model.
* Windows, macOS, or Linux.
* Runtime dependencies are listed in `requirements.txt`. Development dependencies are listed in `requirements-dev.txt`.

---

## 🚀 Installation & Startup

### Windows PowerShell

```powershell
ollama serve
Set-Location .\Beta1.0
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
py -3 -m pip install -r requirements.txt

```

### macOS / Linux

```bash
ollama serve
cd Beta1.0
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

```

Verify local Ollama roster at: `[http://127.0.0.1:11434/api/tags](http://127.0.0.1:11434/api/tags)`

If no models are installed, pull one before starting:

```bash
ollama pull qwen3.5:4b

```

### Start the platform

```bash
python main.py

```

*(Windows users can also use `.\Honeycomb_OS.bat`)*

The startup lobby will:

1. Check local hardware information.
2. Query Ollama for the real model roster.
3. Let you select a language.
4. Let you choose AUTO or a specific Brain model.
5. Open the interactive prompt.

---

## 🕹️ Modes

### DIRECT Mode (Default)

Sends the user message directly to the selected Ollama model and returns the response without Brain routing, Executor, or Reviewer stages.

```text
[DIRECT - AUTO - en-US] Honeycomb >>>

```

### DEV Mode

Switch to the multi-role workflow:

```text
/mode dev

```

The Brain selects or confirms the Executor and Reviewer, then the workflow runs sequentially:

`Brain → Executor → Reviewer → (if required) bounded rewrite`

---

## 🛠️ Useful Commands

* `/help` - Show command help
* `/models` - View current role configuration
* `/mode direct` / `/mode dev` / `/mode chat` / `/mode plan` - Switch modes
* `/set brain <model-name>` - Set Brain model
* `/set code <model-name>` - Set Executor model
* `/set reviewer <model-name>` - Set Reviewer model
* `/lang <language-code>` - Change language
* `exit` / `quit` - Exit the platform

---

## ⚙️ Model Configuration

Edit `model_settings.json` to set default role models. The Beta configuration uses:

```json
{
  "planner": "qwen3.5:4b",
  "code": "deepseek-coder:1.3b",
  "reviewer": "deepseek-coder:6.7b"
}

```

*All manually selected models must exist in the local Ollama roster returned by `/api/tags`.*

Default Ollama request parameters include:

```json
{
  "num_predict": 2048,
  "stop": ["###", "User:", "Instruction:"],
  "keep_alive": "30m"
}

```

*(Note: `gpu_layers: -1` asks Ollama to attempt full GPU offload. Actual acceleration depends on Ollama support, drivers, backend, available VRAM, and the installed model.)*

---

## 🐞 Debugging & Testing

Show low-level request and response diagnostics:

```bash
python main.py --debug

```

Useful checks: `ollama list`, `ollama ps`

Run the test suite:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q

```


---

## 🔒 Security and privacy

Honeycomb OS is local-first. Do not commit API keys, `.env` files, session history (`session.json`), generated artifacts, logs, or private model data. Configure cloud credentials only through environment variables such as `OPENAI_API_KEY`.

---

## 📜 License & Attribution

This project is released under a permissive open-source spirit, allowing the following:

1. **Commercial Use & Closed-Source Integration**: You may integrate this code into commercial products or closed-source projects.
2. **Modification & Redistribution**: You may freely modify and redistribute the code.
3. **Private Use**: You may freely deploy and use it internally.

**⚠️ Mandatory Condition (Attribution)**:

For any commercial use, modification, distribution, or private use, you **MUST explicitly state the original source** in any copies or derivative works.

* **Example Format**: `This project is based in part or in whole on the open-source [Honeycomb OS](https://github.com/Err0x404/Honeycomb_OS_AutoAI) project.`

**Disclaimer**:

This software is provided "as is", without warranty of any kind, express or implied (including but not limited to the warranties of merchantability, fitness for a particular purpose). The original author is not liable for any direct or indirect damages arising from the use of this software, and no patent license is granted.

---

## 🔗 Original Repository

[https://github.com/Err0x404/Honeycomb_OS_AutoAI](https://github.com/Err0x404/Honeycomb_OS_AutoAI)

---

## 📸 Screenshots & Demos

Mathematical Calculations in Different Languages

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
