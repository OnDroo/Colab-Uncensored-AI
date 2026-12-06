# Colab Uncensored AI (`Qwen4-35B-A3B-Uncensored`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/OnDroo/Colab-Uncensored-AI/blob/main/qwen4_colab_ollama.ipynb)

Runs **`Qwen4-35B-A3B-Uncensored:Q8_0`** (256K context, Flash Attention, Q8 KV cache) on a Google Colab GPU (**G4 / RTX PRO 6000 96GB** recommended) and exposes it privately via an API-key-protected **Cloudflare Named Tunnel** for **Claude Code** or any OpenAI/Anthropic-compatible client.

## One-time setup
1. **Cloudflare Named Tunnel:** Route a Public Hostname (e.g. `ollama.yourdomain.com`) with **Type:** `HTTP` and **URL:** `127.0.0.1:11435`.
2. **Colab Secrets (🔑 left sidebar):** Add these two secrets and toggle **Notebook access** ON:
   - `cloudflare-tunnel` — your Cloudflare Tunnel token (`eyJ...`)
   - `PROXY_TOKEN` — your own random API key (e.g. `python3 -c 'import secrets; print("sk-colab-" + secrets.token_urlsafe(32))'`)

## How to start it next time
1. Open the notebook in Colab:
   - Click the **Open In Colab** badge above (or go to [colab.research.google.com](https://colab.research.google.com) → **GitHub** tab → enable **Include private repos** → select `OnDroo/Colab-Uncensored-AI` → `qwen4_colab_ollama.ipynb`).
2. Verify **Runtime → Change runtime type → G4 GPU** (or **A100**).
3. Press **`Ctrl+F9`** (**Runtime → Run all**) — Cells 1–4 will detect the GPU, start Ollama, pull the 59.4 GB `Q8_0` model (~3–5 min), connect your authenticated Cloudflare Tunnel, and start the **Keep-alive & Auto-Idle Shutdown** loop (keeps Colab Pro+ running even if you close the tab, and automatically calls `runtime.unassign()` after **30 minutes** of no API requests — configurable via `IDLE_SHUTDOWN_MINUTES`).
4. Connect from your terminal with **Claude Code**:
   ```bash
   ANTHROPIC_BASE_URL="https://<your-domain>" \
   ANTHROPIC_AUTH_TOKEN="<your-PROXY_TOKEN>" \
   ANTHROPIC_API_KEY="" \
   claude --model "hf.co/OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF:Q8_0" --permission-mode acceptEdits
   ```
5. When finished, either let **Cell 4** auto-shut down after 30 minutes of inactivity, or stop Cell 4 and run **Cell 5** (`runtime.unassign()`) / **Runtime → Disconnect and delete runtime** immediately.
