# Unsloth Studio on Kaggle

Run [Unsloth Studio](https://unsloth.ai) on Kaggle's free GPUs and open it in your browser through a Cloudflare Quick Tunnel — with a compact **API Access** button injected directly into the left sidebar **below "unsloth"** that opens a popup panel so you can copy your **Base URL**, **Model Name**, and **API Key** in one click.

## Requirements

- A Kaggle notebook with the accelerator set to **GPU T4 x2**
- **Internet** enabled in the notebook settings

## How It Works

```text
Your Browser / OpenAI Client
            │
            ▼
Cloudflare Quick Tunnel (https://xxxxx.trycloudflare.com)
            │
            ▼
Lightweight Python Proxy (127.0.0.1:8900)
   ├── Serves Unsloth Studio UI + injects "API Access" button & popup below "unsloth"
   ├── Exposes /__unsloth_kaggle_info__ (auto-detects active/downloaded model)
   └── Forwards /v1/* API calls & WebSockets transparently
            │
            ▼
Unsloth Studio (127.0.0.1:8899)
```

No minified Unsloth frontend files are patched on disk, so this stays compatible across Unsloth updates.

## Usage

Open `unsloth_studio_kaggle.ipynb` and run the cells in order:

1. **Install** — installs Unsloth (once per session).
2. **Start Studio** — launches Unsloth Studio on `127.0.0.1:8899` and waits until it responds.
3. **Start API Sidebar Proxy** — starts the lightweight proxy on `127.0.0.1:8900`, finds or generates your `sk-unsloth-...` API key, and injects the **API Access** button below **"unsloth"** in the left sidebar (click it to open the popup panel).
4. **Start Cloudflare Quick Tunnel** — exposes port `8900` via `https://*.trycloudflare.com` and prints the Public URL, OpenAI-compatible Base URL (`/v1`), Model name, and API Key.
5. **First-login password** — prints the bootstrap password for the Studio login page.
6. **Refresh API Details** *(optional)* — re-run after downloading/loading a model in Studio to print the latest model name and credentials.
7. **Test OpenAI-Compatible API** *(optional)* — verifies `POST /v1/chat/completions` locally and through the public Cloudflare tunnel (auto-skips if no model is loaded yet).
8. **Keep Alive (for `Save Version → Save & Run All`)** — keeps the notebook running in the background without Kaggle's 40-minute interactive idle popup. Check the version's **Logs** tab for your URL, Base URL, Model name, and API key, and stop/cancel the version when done.

## Security Notes

- Keep the Kaggle session running — closing it stops Unsloth Studio, the proxy, and the tunnel URL.
- Anyone with the temporary Cloudflare URL and API key can access your endpoint while the session is alive. Do **not** publish the URL or API key publicly.
- If Unsloth Studio's own API auth requires a key created inside **Settings → API**, click **Edit key** inside the **API Access** popup (or set `API_KEY` in Cell 3/6) to save that key.
- If `unsloth` is not found, the install did not finish; rerun Cell 1.
- If a model runs out of memory, pick a smaller quant or lower the context length in Studio.
