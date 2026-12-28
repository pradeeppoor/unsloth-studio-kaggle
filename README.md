# Unsloth Studio on Kaggle (Real API Access Panel)

Run [Unsloth Studio](https://unsloth.ai) (including **Qwen4 35B A3B**) on Kaggle's free GPUs through a Cloudflare Quick Tunnel, with a minimal **`● API Access ›`** button injected on the left sidebar **directly below "unsloth"** that opens a popup showing only **real** values from Unsloth Studio:

- **Base URL:** `https://xxxxx.trycloudflare.com/v1`
- **Model Name:** live from Unsloth's real `/v1/models` response (falling back to `HF_HOME` cache if not yet loaded)
- **API / Token Key:** passively captured from Unsloth Studio's real JSON responses (**zero fake key generation**) — ready to copy directly into **OpenCode** on your local desktop.

## Requirements

- A Kaggle notebook with the accelerator set to **GPU T4 x2**
- **Internet** enabled in the notebook settings

## How It Works

```text
Browser (Unsloth Studio Chat) / Local OpenCode Agent
                        │
                        ▼
Cloudflare Quick Tunnel (https://xxxxx.trycloudflare.com)
                        │
                        ▼
Lightweight Python Proxy (127.0.0.1:8900)
   ├── Injects minimal "● API Access ›" button & popup below "unsloth"
   ├── Passively captures real sk-unsloth-* token key from small JSON responses
   ├── Reads live model name from GET /v1/models (fallback: HF_HOME cache)
   └── Forwards /v1/* API calls, SSE streams & WebSockets transparently
                        │
                        ▼
Unsloth Studio (127.0.0.1:8899)
```

## Usage

Import `unsloth_studio_kaggle.ipynb` into Kaggle and run the cells in order:

1. **Install** — installs Unsloth Studio (once per session).
2. **Start Studio** — launches Unsloth Studio on `127.0.0.1:8899` and waits until ready.
3. **Start API Sidebar Proxy** — starts the proxy on `127.0.0.1:8900` and injects the **`● API Access ›`** popup below **"unsloth"**.
4. **Start Cloudflare Quick Tunnel** — exposes port `8900` via `https://*.trycloudflare.com` and prints your public URL, Base URL (`/v1`), Model name, and real API/Token key status.
5. **First-login password** — prints the bootstrap password for the Studio login page.
6. **Refresh API Details** *(optional)* — re-run anytime after pulling/loading **Qwen4 35B A3B**.
7. **Test OpenAI-Compatible API** *(optional)* — tests `POST /v1/chat/completions` locally and through the tunnel (skips cleanly if no model or real key yet; catches `401` gracefully).
8. **Keep Alive** — keeps the session alive during Kaggle **Save Version → Save & Run All (Commit)** without the 40-minute interactive idle popup.

## Connecting OpenCode

1. Download and load **Qwen4 35B A3B** in Unsloth Studio.
2. Open **Settings → API** inside Studio so the proxy captures your real token key automatically.
3. Click **`● API Access ›`** below **"unsloth"** in the left sidebar.
4. Copy **Base URL**, **Model Name**, and **API / Token Key** into OpenCode's custom provider form.
5. Keep OpenCode's context limit aligned with the Context Length loaded in Unsloth Studio to avoid `Compacted` / message-too-long errors.

## Security Notes

- Anyone with your temporary Cloudflare URL and real token key can access your endpoint while the Kaggle session is running. Never publish them.
- Closing the Kaggle session stops Unsloth Studio, the proxy, and the tunnel URL.
